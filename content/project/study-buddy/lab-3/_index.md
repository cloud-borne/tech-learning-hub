---
title: "Lab 3: Knowledge base over our website"
linktitle: "Lab 3: Knowledge base over our website"
tags:
  - AI
  - AWS
date: "2026-12-22T00:00:00Z"
weight: 4
toc: false
draft: false
build:
  list: never
---

## 🧭 Where we are

Study Buddy v1 answers with citations from a local index. We now move to a managed knowledge base built from the live website. Every later lab uses it.

---

## 📋 Before you start

- [ ] Lab 2 finished, including the baseline numbers
- [ ] AWS permissions from step 3.1, and the budget alert from Lab 0
- [ ] Time to run the teardown at the end

---

## 🏗️ Lab 3: A knowledge base over our website

**Goal:** crawl our cheatsheets from [tech-learning-hub.com](https://www.tech-learning-hub.com/), load them into S3, and build a Bedrock Knowledge Base backed by **OpenSearch Serverless**, all from TypeScript, with a one-command teardown.

**Time:** about 2 hours. **Cost:** about $0.24 per hour while the collection exists, plus a few cents of model calls.

```mermaid
graph LR
    W["Our website<br/>sitemap.xml"] --> C["crawl.ts<br/>clean, drop flashcards"]
    C --> S["S3 bucket<br/>pages + metadata"]
    S -- "Sync" --> K["Knowledge Base<br/>chunk, embed"]
    K --> V[("OpenSearch<br/>Serverless")]
```

{{% callout note %}}
**Why not the built-in Web Crawler?** Since September 30, 2026, AWS no longer allows **new** Web Crawler connectors on *customer-managed* knowledge bases (those where we pick the vector store). AWS recommends **Bedrock Managed Knowledge Base** for crawling, which stores the vectors itself, so we would not use OpenSearch at all. Writing a small crawler keeps OpenSearch, and also lets us **remove the flashcards** before they reach the index, which a generic crawler would not do.
{{% /callout %}}

###### What maps to what

| Lab 2 (by hand) | Lab 3 (managed) |
|---|---|
| `corpus/*.md` | Pages in S3 |
| `clean()` | `crawl.ts` |
| `create-index.ts` | Vector index in the collection |
| `chunk.ts` | Chunking strategy on the data source |
| `ingest.ts` | **Sync** (`StartIngestionJob`) |
| `data/index-*.json` | OpenSearch Serverless |

###### 3.1 Install and configure

```bash
npm i @aws-sdk/client-bedrock-agent @aws-sdk/client-bedrock-agent-runtime @aws-sdk/client-s3 @aws-sdk/client-iam @aws-sdk/client-sts @aws-sdk/client-opensearchserverless @aws-sdk/credential-provider-node @opensearch-project/opensearch cheerio turndown
npm i -D @types/turndown
```

Add these to `scripts` in `package.json`:

```json
"crawl": "tsx src/crawl.ts",
"kb:setup": "tsx src/infra/setup.ts",
"kb:sync": "tsx src/infra/sync.ts",
"kb:teardown": "tsx src/infra/teardown.ts"
```

Add one folder to `.gitignore`, and create `src/infra/`:

```text
site-corpus/
data/aws.json
```

The identity we run the labs with now needs more than model calls. For a personal lab account, add this policy and **remove it after the labs**. It is deliberately broad:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["bedrock:*", "aoss:*", "s3:*"], "Resource": "*" },
    {
      "Effect": "Allow",
      "Action": ["iam:CreateRole", "iam:GetRole", "iam:PutRolePolicy", "iam:DeleteRolePolicy", "iam:DeleteRole", "iam:PassRole"],
      "Resource": "arn:aws:iam::*:role/*"
    },
    { "Effect": "Allow", "Action": "iam:CreateServiceLinkedRole", "Resource": "*" }
  ]
}
```

{{% callout warning %}}
**Do not use the account root user.** Bedrock does not allow the root user to create a knowledge base.
{{% /callout %}}

###### 3.2 Crawl our own site

**Predict first:** how many pages will the two URL patterns below match? What on a web page would hurt retrieval if we kept it?

`src/crawl.ts`:

```ts
import { mkdirSync, readFileSync, rmSync, writeFileSync, existsSync } from "node:fs";
import * as cheerio from "cheerio";
import TurndownService from "turndown";

const SITE = "https://www.tech-learning-hub.com";
const INCLUDE = [/\/cheatsheets\/generativeai\//, /\/cheatsheets\/aws\/generativeai/];
const EXCLUDE = [/rag-labs/]; // the lab pages quote the test questions
const OUT = "site-corpus";

async function get(url: string): Promise<string> {
  const res = await fetch(url, { headers: { "user-agent": "study-buddy-crawler" } });
  if (!res.ok) throw new Error(`${res.status} for ${url}`);
  return res.text();
}

/** Read sitemap.xml, following a sitemap index if there is one. */
async function sitemap(url: string): Promise<string[]> {
  const $ = cheerio.load(await get(url), { xmlMode: true });
  const locs = $("loc").map((_, e) => $(e).text().trim()).get();
  if ($("sitemapindex").length === 0) return locs;
  return (await Promise.all(locs.map(sitemap))).flat();
}

const turndown = new TurndownService({ headingStyle: "atx", codeBlockStyle: "fenced" });

const urls = (await sitemap(`${SITE}/sitemap.xml`)).filter(
  (u) => INCLUDE.some((re) => re.test(u)) && !EXCLUDE.some((re) => re.test(u))
);

rmSync(OUT, { recursive: true, force: true });
mkdirSync(`${OUT}/pages`, { recursive: true });
mkdirSync("data", { recursive: true });
const urlMap: Record<string, string> = {};
let all = "";

for (const url of urls) {
  const $ = cheerio.load(await get(url));
  const title = $("h1").first().text().trim() || url;
  let body = $(".article-content, .article-style").first();
  if (body.length === 0) body = $("article, main").first();

  body.find("script, style, nav, svg, img, .mermaid, .article-toc, .docs-page-nav").remove();
  body
    .find("details")
    .filter((_, d) => $(d).children("summary").text().trim().endsWith("?"))
    .remove(); // flashcards are the test set

  const md = turndown.turndown(body.html() ?? "").replace(/\n{3,}/g, "\n\n").trim();
  if (md.length < 500) {
    console.log("skipped (almost empty):", url);
    continue;
  }

  const file = new URL(url).pathname.replace(/^\/|\/$/g, "").replaceAll("/", "--") + ".md";
  writeFileSync(`${OUT}/pages/${file}`, `# ${title}\n\n${md}\n`);
  writeFileSync(
    `${OUT}/pages/${file}.metadata.json`,
    JSON.stringify({ metadataAttributes: { source_url: url, page: title } })
  );
  urlMap[file] = url;
  all += md;
  console.log(`${String(md.length).padStart(7)} chars  ${url}`);
  await new Promise((r) => setTimeout(r, 300)); // be polite
}

writeFileSync("data/url-map.json", JSON.stringify(urlMap, null, 2));
console.log(`\n${Object.keys(urlMap).length} pages written`);

// Leakage check: no flashcard question may appear in what we are about to index.
if (existsSync("data/golden.json")) {
  const norm = (s: string) => s.toLowerCase().replace(/[^a-z0-9]+/g, "");
  const golden: { question: string }[] = JSON.parse(readFileSync("data/golden.json", "utf8"));
  const hay = norm(all);
  const leaked = golden.filter((g) => hay.includes(norm(g.question)));
  console.log(`Leaked test questions: ${leaked.length}`);
  leaked.forEach((g) => console.log("  -", g.question));
}
```

```bash
npm run crawl
```

**Inspect before indexing.** Open three files in `site-corpus/pages/`. Check that:

- [ ] The text is the article only, with no menus or footer
- [ ] Code blocks and tables are readable
- [ ] `Leaked test questions: 0`

{{< accordion "If it goes wrong" >}}
| Symptom | Likely cause | Fix |
|---|---|---|
| `404` for `sitemap.xml` | Sitemap disabled in Hugo | Enable it, or replace `sitemap(...)` with a hand-written URL array |
| Every page is "almost empty" | The theme uses a different CSS class | Right-click the article in the browser, **Inspect**, and change the selector |
| Questions reported as leaked | Flashcards are rendered without `<details>` | Inspect one and add its selector to the removal step |
{{< /accordion >}}

###### 3.3 Create the infrastructure

`src/lib/aws.ts` holds the shared names and remembers the IDs we create:

```ts
import "dotenv/config";
import { existsSync, mkdirSync, readFileSync, writeFileSync } from "node:fs";

export const region = process.env.AWS_REGION ?? "us-east-1";
export const NAME = "study-buddy";
export const INDEX = "study-buddy-index";
export const FIELDS = {
  vector: "bedrock-knowledge-base-default-vector",
  text: "AMAZON_BEDROCK_TEXT_CHUNK",
  metadata: "AMAZON_BEDROCK_METADATA",
};

export interface AwsState {
  bucket?: string;
  roleArn?: string;
  collectionId?: string;
  knowledgeBaseId?: string;
  dataSourceId?: string;
}

export const loadState = (): AwsState =>
  existsSync("data/aws.json") ? JSON.parse(readFileSync("data/aws.json", "utf8")) : {};

export function saveState(s: AwsState): void {
  mkdirSync("data", { recursive: true });
  writeFileSync("data/aws.json", JSON.stringify(s, null, 2));
}

export const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));
```

`src/infra/setup.ts`. It creates, in order: bucket, IAM role, three OpenSearch policies, collection, vector index, knowledge base, data source. It is safe to run again after a failure.

```ts
import { STSClient, GetCallerIdentityCommand } from "@aws-sdk/client-sts";
import { S3Client, CreateBucketCommand } from "@aws-sdk/client-s3";
import { IAMClient, CreateRoleCommand, GetRoleCommand, PutRolePolicyCommand } from "@aws-sdk/client-iam";
import {
  OpenSearchServerlessClient,
  CreateSecurityPolicyCommand,
  CreateAccessPolicyCommand,
  CreateCollectionCommand,
  BatchGetCollectionCommand,
} from "@aws-sdk/client-opensearchserverless";
import {
  BedrockAgentClient,
  CreateKnowledgeBaseCommand,
  CreateDataSourceCommand,
} from "@aws-sdk/client-bedrock-agent";
import { defaultProvider } from "@aws-sdk/credential-provider-node";
import { Client } from "@opensearch-project/opensearch";
import { AwsSigv4Signer } from "@opensearch-project/opensearch/aws";
import { FIELDS, INDEX, NAME, loadState, region, saveState, sleep } from "../lib/aws.js";

const s3 = new S3Client({ region });
const iam = new IAMClient({ region });
const aoss = new OpenSearchServerlessClient({ region });
const agent = new BedrockAgentClient({ region });
const state = loadState();

/** Run a create call and accept "it already exists", so the script can be re-run. */
async function ensure(label: string, fn: () => Promise<unknown>) {
  try {
    await fn();
    console.log("created:", label);
  } catch (e: any) {
    if (!/Conflict|AlreadyExists|AlreadyOwned/.test(e.name)) throw e;
    console.log("exists: ", label);
  }
}

/** New IAM and access policies take a while to apply, so retry. */
async function retry<T>(label: string, fn: () => Promise<T>, tries = 12): Promise<T> {
  for (let i = 1; ; i++) {
    try {
      return await fn();
    } catch (e: any) {
      if (i >= tries) throw e;
      console.log(`${label}: not ready (${e.name}), retrying...`);
      await sleep(15_000);
    }
  }
}

const me = await new STSClient({ region }).send(new GetCallerIdentityCommand({}));
const account = me.Account!;
let caller = me.Arn!;
// SSO and assumed roles: OpenSearch wants the IAM role ARN, not the session ARN.
const assumed = caller.match(/assumed-role\/([^/]+)\//);
if (assumed) caller = (await iam.send(new GetRoleCommand({ RoleName: assumed[1] }))).Role!.Arn!;

// 1. Bucket
state.bucket = `${NAME}-kb-${account}-${region}`;
await ensure(`bucket ${state.bucket}`, () =>
  s3.send(
    new CreateBucketCommand({
      Bucket: state.bucket,
      ...(region !== "us-east-1" && { CreateBucketConfiguration: { LocationConstraint: region as any } }),
    })
  )
);

// 2. Role that the knowledge base assumes
const roleName = "StudyBuddyKbRole";
await ensure(`role ${roleName}`, () =>
  iam.send(
    new CreateRoleCommand({
      RoleName: roleName,
      AssumeRolePolicyDocument: JSON.stringify({
        Version: "2012-10-17",
        Statement: [
          {
            Effect: "Allow",
            Principal: { Service: "bedrock.amazonaws.com" },
            Action: "sts:AssumeRole",
            Condition: { StringEquals: { "aws:SourceAccount": account } },
          },
        ],
      }),
    })
  )
);
state.roleArn = (await iam.send(new GetRoleCommand({ RoleName: roleName }))).Role!.Arn!;
const embeddingArn = `arn:aws:bedrock:${region}::foundation-model/amazon.titan-embed-text-v2:0`;
await iam.send(
  new PutRolePolicyCommand({
    RoleName: roleName,
    PolicyName: "kb-access",
    PolicyDocument: JSON.stringify({
      Version: "2012-10-17",
      Statement: [
        { Effect: "Allow", Action: "bedrock:InvokeModel", Resource: embeddingArn },
        {
          Effect: "Allow",
          Action: ["s3:GetObject", "s3:ListBucket"],
          Resource: [`arn:aws:s3:::${state.bucket}`, `arn:aws:s3:::${state.bucket}/*`],
        },
        { Effect: "Allow", Action: "aoss:APIAccessAll", Resource: `arn:aws:aoss:${region}:${account}:collection/*` },
      ],
    }),
  })
);
saveState(state);

// 3. OpenSearch Serverless: encryption, network and data access policies
const collectionRule = { ResourceType: "collection", Resource: [`collection/${NAME}`] };
await ensure("encryption policy", () =>
  aoss.send(
    new CreateSecurityPolicyCommand({
      name: NAME,
      type: "encryption",
      policy: JSON.stringify({ Rules: [collectionRule], AWSOwnedKey: true }),
    })
  )
);
await ensure("network policy (public endpoint, still needs IAM)", () =>
  aoss.send(
    new CreateSecurityPolicyCommand({
      name: NAME,
      type: "network",
      policy: JSON.stringify([{ Rules: [collectionRule], AllowFromPublic: true }]),
    })
  )
);
await ensure("data access policy", () =>
  aoss.send(
    new CreateAccessPolicyCommand({
      name: NAME,
      type: "data",
      policy: JSON.stringify([
        {
          Principal: [state.roleArn, caller],
          Rules: [
            { ...collectionRule, Permission: ["aoss:CreateCollectionItems", "aoss:DescribeCollectionItems", "aoss:UpdateCollectionItems"] },
            {
              ResourceType: "index",
              Resource: [`index/${NAME}/*`],
              Permission: ["aoss:CreateIndex", "aoss:DescribeIndex", "aoss:UpdateIndex", "aoss:ReadDocument", "aoss:WriteDocument"],
            },
          ],
        },
      ]),
    })
  )
);

// 4. Collection (billing starts here)
await ensure(`collection ${NAME}`, () =>
  aoss.send(new CreateCollectionCommand({ name: NAME, type: "VECTORSEARCH", standbyReplicas: "DISABLED" }))
);
let collection;
do {
  await sleep(15_000);
  collection = (await aoss.send(new BatchGetCollectionCommand({ names: [NAME] }))).collectionDetails?.[0];
  console.log("collection status:", collection?.status);
  if (collection?.status === "FAILED") throw new Error("Collection creation failed");
} while (collection?.status !== "ACTIVE");
state.collectionId = collection.id!;
saveState(state);

// 5. Vector index: the dimension must match the embedding model
const search = new Client({
  ...AwsSigv4Signer({ region, service: "aoss", getCredentials: () => defaultProvider()() }),
  node: collection.collectionEndpoint!,
});
await retry("index", async () => {
  if ((await search.indices.exists({ index: INDEX })).body) return;
  await search.indices.create({
    index: INDEX,
    body: {
      settings: { "index.knn": true },
      mappings: {
        properties: {
          [FIELDS.vector]: {
            type: "knn_vector",
            dimension: 1024,
            method: { name: "hnsw", engine: "faiss", space_type: "l2" },
          },
          [FIELDS.text]: { type: "text" }, // indexed text is what makes HYBRID search possible
          [FIELDS.metadata]: { type: "text", index: false },
        },
      },
    },
  });
});
await sleep(60_000); // let the index become visible to Bedrock

// 6. Knowledge base
if (!state.knowledgeBaseId) {
  const kb = await retry("knowledge base", () =>
    agent.send(
      new CreateKnowledgeBaseCommand({
        name: NAME,
        roleArn: state.roleArn,
        knowledgeBaseConfiguration: {
          type: "VECTOR",
          vectorKnowledgeBaseConfiguration: {
            embeddingModelArn: embeddingArn,
            embeddingModelConfiguration: { bedrockEmbeddingModelConfiguration: { dimensions: 1024 } },
          },
        },
        storageConfiguration: {
          type: "OPENSEARCH_SERVERLESS",
          opensearchServerlessConfiguration: {
            collectionArn: collection!.arn!,
            vectorIndexName: INDEX,
            fieldMapping: { vectorField: FIELDS.vector, textField: FIELDS.text, metadataField: FIELDS.metadata },
          },
        },
      })
    )
  );
  state.knowledgeBaseId = kb.knowledgeBase!.knowledgeBaseId!;
  saveState(state);
}

// 7. Data source
if (!state.dataSourceId) {
  const ds = await agent.send(
    new CreateDataSourceCommand({
      knowledgeBaseId: state.knowledgeBaseId,
      name: "site-pages",
      dataDeletionPolicy: "DELETE",
      dataSourceConfiguration: {
        type: "S3",
        s3Configuration: { bucketArn: `arn:aws:s3:::${state.bucket}`, inclusionPrefixes: ["pages/"] },
      },
      vectorIngestionConfiguration: {
        chunkingConfiguration: {
          chunkingStrategy: "FIXED_SIZE",
          fixedSizeChunkingConfiguration: { maxTokens: 300, overlapPercentage: 20 },
        },
      },
    })
  );
  state.dataSourceId = ds.dataSource!.dataSourceId!;
  saveState(state);
}

console.log("\nReady:", state);
```

###### 3.4 Upload and Sync

`src/infra/sync.ts` makes the bucket match `site-corpus/`, then runs an ingestion job:

```ts
import { readdirSync, readFileSync } from "node:fs";
import { S3Client, PutObjectCommand, ListObjectsV2Command, DeleteObjectCommand } from "@aws-sdk/client-s3";
import { BedrockAgentClient, StartIngestionJobCommand, GetIngestionJobCommand } from "@aws-sdk/client-bedrock-agent";
import { loadState, region, sleep } from "../lib/aws.js";

const s3 = new S3Client({ region });
const agent = new BedrockAgentClient({ region });
const { bucket, knowledgeBaseId, dataSourceId } = loadState();
if (!bucket || !knowledgeBaseId || !dataSourceId) throw new Error("Run npm run kb:setup first");

const files = readdirSync("site-corpus/pages");
for (const f of files) {
  await s3.send(new PutObjectCommand({ Bucket: bucket, Key: `pages/${f}`, Body: readFileSync(`site-corpus/pages/${f}`) }));
}

// Pages that left the site must leave the bucket too (fewer than 1,000 objects here)
const listed = await s3.send(new ListObjectsV2Command({ Bucket: bucket, Prefix: "pages/" }));
for (const o of listed.Contents ?? []) {
  if (!files.includes(o.Key!.slice("pages/".length))) {
    await s3.send(new DeleteObjectCommand({ Bucket: bucket, Key: o.Key! }));
  }
}

const start = await agent.send(new StartIngestionJobCommand({ knowledgeBaseId, dataSourceId }));
const ingestionJobId = start.ingestionJob!.ingestionJobId!;
let job = start.ingestionJob!;
while (!["COMPLETE", "FAILED", "STOPPED"].includes(job.status!)) {
  await sleep(10_000);
  job = (await agent.send(new GetIngestionJobCommand({ knowledgeBaseId, dataSourceId, ingestionJobId }))).ingestionJob!;
  console.log(job.status);
}
console.log(job.statistics, job.failureReasons ?? "");
```

```bash
npm run kb:setup     # about 5 to 10 minutes
npm run kb:sync
```

Read the statistics. **Documents scanned** should equal the page count from the crawl, and **failed** should be 0.

###### 3.5 Teardown (run at the end of every sitting)

`src/infra/teardown.ts` deletes in reverse order. The data source goes first, while the vector store still exists:

```ts
import { S3Client, ListObjectsV2Command, DeleteObjectCommand, DeleteBucketCommand } from "@aws-sdk/client-s3";
import { IAMClient, DeleteRolePolicyCommand, DeleteRoleCommand } from "@aws-sdk/client-iam";
import {
  OpenSearchServerlessClient,
  DeleteCollectionCommand,
  DeleteAccessPolicyCommand,
  DeleteSecurityPolicyCommand,
  ListCollectionsCommand,
} from "@aws-sdk/client-opensearchserverless";
import {
  BedrockAgentClient,
  DeleteDataSourceCommand,
  GetDataSourceCommand,
  DeleteKnowledgeBaseCommand,
  GetKnowledgeBaseCommand,
  ListKnowledgeBasesCommand,
} from "@aws-sdk/client-bedrock-agent";
import { NAME, loadState, region, saveState, sleep } from "../lib/aws.js";

const s3 = new S3Client({ region });
const iam = new IAMClient({ region });
const aoss = new OpenSearchServerlessClient({ region });
const agent = new BedrockAgentClient({ region });
const { bucket, knowledgeBaseId, dataSourceId, collectionId } = loadState();
let failures = 0;

async function step(label: string, fn: () => Promise<unknown>) {
  try {
    await fn();
    console.log("deleted:", label);
  } catch (e: any) {
    if (/NotFound|NoSuch/.test(e.name)) return console.log("gone:   ", label);
    failures++;
    console.log("FAILED: ", label, e.name, e.message);
  }
}

/** Deletion is asynchronous: poll until the lookup says "not found". */
async function waitGone(get: () => Promise<unknown>) {
  for (let i = 0; i < 60; i++) {
    try {
      await get();
    } catch (e: any) {
      if (e.name === "ResourceNotFoundException") return;
      throw e;
    }
    await sleep(5_000);
  }
  throw new Error("Still there after 5 minutes");
}

if (knowledgeBaseId && dataSourceId) {
  await step("data source", async () => {
    await agent.send(new DeleteDataSourceCommand({ knowledgeBaseId, dataSourceId }));
    await waitGone(() => agent.send(new GetDataSourceCommand({ knowledgeBaseId, dataSourceId })));
  });
}
if (knowledgeBaseId) {
  await step("knowledge base", async () => {
    await agent.send(new DeleteKnowledgeBaseCommand({ knowledgeBaseId }));
    await waitGone(() => agent.send(new GetKnowledgeBaseCommand({ knowledgeBaseId })));
  });
}
if (collectionId) await step("collection (billing stops)", () => aoss.send(new DeleteCollectionCommand({ id: collectionId })));
await step("data access policy", () => aoss.send(new DeleteAccessPolicyCommand({ name: NAME, type: "data" })));
await step("network policy", () => aoss.send(new DeleteSecurityPolicyCommand({ name: NAME, type: "network" })));
await step("encryption policy", () => aoss.send(new DeleteSecurityPolicyCommand({ name: NAME, type: "encryption" })));
if (bucket) {
  await step("bucket", async () => {
    const listed = await s3.send(new ListObjectsV2Command({ Bucket: bucket }));
    for (const o of listed.Contents ?? []) await s3.send(new DeleteObjectCommand({ Bucket: bucket, Key: o.Key! }));
    await s3.send(new DeleteBucketCommand({ Bucket: bucket }));
  });
}
await step("role policy", () => iam.send(new DeleteRolePolicyCommand({ RoleName: "StudyBuddyKbRole", PolicyName: "kb-access" })));
await step("role", () => iam.send(new DeleteRoleCommand({ RoleName: "StudyBuddyKbRole" })));

// Verify: trust the account, not the script
await sleep(30_000);
const left = await aoss.send(new ListCollectionsCommand({}));
const kbs = await agent.send(new ListKnowledgeBasesCommand({}));
console.log("\nCollections left:", left.collectionSummaries?.map((c) => `${c.name} ${c.status}`) ?? []);
console.log("Knowledge bases left:", kbs.knowledgeBaseSummaries?.map((k) => k.name) ?? []);
if (failures === 0) saveState({});
else console.log(`${failures} step(s) failed. data/aws.json was kept: fix the cause and run again.`);
```

```bash
npm run kb:teardown
```

{{% callout warning %}}
**Check by hand too.** Open the OpenSearch Serverless console, **Collections**, in our Region. It must be empty. Next day, look at Cost Explorer grouped by service.
{{% /callout %}}

**Next sitting:** `npm run kb:setup && npm run kb:sync` rebuilds everything. In Windows PowerShell 5.1, run the two commands one at a time. The knowledge base gets a **new ID**, which our code reads from `data/aws.json`.

{{% callout note %}}
**NextGen collections** can scale compute to zero when idle. We use a classic dev/test collection anyway, because a June 2026 report found that Bedrock `Retrieve` failed against NextGen with a signature error. If that has been fixed when you do this lab, NextGen is worth trying.
{{% /callout %}}

###### Break it on purpose

| Break | What it teaches |
|---|---|
| Create the index with `dimension: 512` (delete the knowledge base and index first) | The dimension rule, enforced by a managed service. Where does the error appear? |
| Remove the caller from the data access policy | OpenSearch needs **both** IAM permission and a data access policy |
| Sync twice without changing anything | Incremental sync: how many documents were modified? |

###### ✅ Lab 3 checkpoint

- [ ] Crawl reports 0 leaked questions, and Sync reports 0 failed documents
- [ ] We can say which policy controls encryption, network and data access
- [ ] `npm run kb:teardown` ran cleanly, the console is empty, and we rebuilt once

---

## ➡️ Next

We have a knowledge base we can rebuild and delete with one command each. Next we ask it questions with a single API call.

**Stopping here for today?** Run `npm run kb:teardown`. The collection bills by the hour while it exists.

⬅️ Previous: [Lab 2: RAG from scratch]({{< ref "/project/study-buddy/lab-2/_index.md" >}})

➡️ Next: [Lab 4: RetrieveAndGenerate]({{< ref "/project/study-buddy/lab-4/_index.md" >}})
