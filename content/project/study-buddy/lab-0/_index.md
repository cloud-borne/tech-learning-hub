---
title: "Lab 0: Setup, our notes and a test set"
linktitle: "Lab 0: Setup, our notes and a test set"
tags:
  - AI
  - AWS
date: "2026-12-22T00:00:00Z"
weight: 1
toc: false
draft: false
build:
  list: never
---

## 🔍 Overview

**Goal:** a working TypeScript project that can call Bedrock, a corpus made from our cheatsheets, and a set of test questions with reference answers.

<!--
| Lab | Study Buddy becomes | Concepts | Time | Detail |
|---|---|---|---|---|

| [**0**]({{</* ref "/project/study-buddy/lab-00-setup.md" */>}}) | A project, a corpus and a test set | Setup, model access, cost guardrails | 60 to 90 min | ✅ Full detail |
| [**1**]({{</* ref "/project/study-buddy/lab-01-embeddings.md" */>}}) | A trusted "search by meaning" | Embeddings, similarity, dimensions, same-model rule | 60 min | ✅ Full detail |
| [**2**]({{</* ref "/project/study-buddy/lab-02-rag-by-hand.md" */>}}) | **v1: answers with citations** | Chunking, retrieve, augment, generate | 2 hours | ✅ Full detail |
| [**3**]({{</* ref "/project/study-buddy/lab-03-knowledge-base.md" */>}}) | v2: a knowledge base over our website | Crawl, S3, OpenSearch Serverless, sync, teardown | 2 hours | ✅ Full detail |
| [**4**]({{</* ref "/project/study-buddy/lab-04-retrieve-and-generate.md" */>}}) | v3: fully managed answers | `RetrieveAndGenerate`, number of results, prompt templates | 1 hour | ✅ Full detail |
| [**5**]({{</* ref "/project/study-buddy/lab-05-retrieve-api.md" */>}}) | v4: our own prompt | `Retrieve`, hybrid vs semantic, `InvokeModel` | 1 hour | ✅ Full detail |
| [**6**]({{</* ref "/project/study-buddy/lab-06-langchain.md" */>}}) | v5: the same app in LangChain.js | Retrievers, chains, what a framework hides | 1 hour | ✅ Full detail |
| [**7**]({{</* ref "/project/study-buddy/lab-07-evaluation.md" */>}}) | v6: measured | LLM as a judge, RAG metrics | 2 hours | ✅ Full detail |
| [**8**]({{</* ref "/project/study-buddy/lab-08-guardrails.md" */>}}) | v7: guarded | Guardrails, grounding, trace | 1 hour | ✅ Full detail |
-->
<!--
| [**9**]({{</* ref "/project/study-buddy/lab-09-chunking.md" */>}}) | v8: tuned chunking | Parsers, fixed, hierarchical, semantic | 2 hours | 📋 Outline |
| [**10**]({{</* ref "/project/study-buddy/lab-10-precise-lookups.md" */>}}) | v9: precise lookups | Rerank, decomposition, metadata filters | 2 hours | 📋 Outline |
| [**11**]({{</* ref "/project/study-buddy/lab-11-auto-refresh.md" */>}}) | v10: updates itself | Scheduled crawl, sync, direct ingestion | 1 to 2 hours | 📋 Outline |
| [**12**]({{</* ref "/project/study-buddy/lab-12-audit.md" */>}}) | v11: audited | Bedrock RAG evaluation, troubleshooting | 2 hours | 📋 Outline |
| [**13**]({{</* ref "/project/study-buddy/lab-13-tool-use.md" */>}}) | v12: quiz master | Retrieval as a tool | 1 to 2 hours | 📋 Outline |
| [**14**]({{</* ref "/project/study-buddy/lab-14-flows.md" */>}}) | v13: our site first, the web as fallback | Bedrock Flows, web grounding | 2 to 3 hours | 📋 Outline |
-->

<!-- Temporarily commented out the exam-track note because its target page is unavailable. -->

{{% callout warning %}}
**Cost guardrail.** Labs 0 to 2 cost a fraction of a cent. From Lab 3 we run an **OpenSearch Serverless** collection, which bills **by the hour while it exists, even when idle** (about $0.24 an hour in the dev/test setup we use, roughly $175 a month if forgotten). Run `npm run kb:teardown` at the end of **every** sitting, and set the budget alert in Lab 0 first.
{{% /callout %}}

###### How to follow the series

1. Do the labs **in order**. Each one reuses code from earlier labs, in one project folder.
2. Start with **Before you start**, then work top to bottom. Type the code, predict, run.
3. Tick the **checkpoint** before moving on, and write the journal entry.
4. From Lab 3, run `npm run kb:teardown` before you stop for the day.

---

###### 0.1 Prerequisites

- [ ] An AWS account where we can create IAM users or use IAM Identity Center
- [ ] **Node.js 20 or newer** (`node -v`)
- [ ] **AWS CLI v2** (`aws --version`)
- [ ] A terminal: macOS or Linux Terminal, or on Windows **Command Prompt**, **PowerShell** or Windows Terminal. Most commands are identical everywhere because we run everything through `npm run`. The few that differ have **tabs for macOS / Linux, Windows Command Prompt and Windows PowerShell**.
- [ ] Our cheatsheet pages as `.md` files (this lab uses `prompts.md`, `generative-ai.md`, `finetuning.md` and `rag.md`)

###### 0.2 Permissions

For the labs, an identity that can call Bedrock models is enough. This policy is intentionally broad, so tighten it later:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": "*"
    }
  ]
}
```

This is an **identity-based policy**. It is not a role, and nothing creates or attaches it automatically, so we do that ourselves. It is intentionally broad (`"Resource": "*"`) for a personal learning account, so tighten it later. Two facts worth remembering for the exam: the Converse API is authorized by `bedrock:InvokeModel`, and ConverseStream by `bedrock:InvokeModelWithResponseStream`, which is why the policy lists those two actions.

Run these with an **administrator** identity (the account's first admin user or an SSO admin session is fine). Replace `ACCOUNT_ID` with our 12-digit account number:
 
```bash
aws iam create-policy --policy-name StudyBuddyBedrockInvoke --policy-document file://bedrock-invoke-policy.json
aws iam create-user --user-name study-buddy-dev
aws iam attach-user-policy --user-name study-buddy-dev --policy-arn arn:aws:iam::ACCOUNT_ID:policy/StudyBuddyBedrockInvoke
aws iam create-access-key --user-name study-buddy-dev
```

The last command prints an **access key ID** and a **secret access key**. The secret is shown once. 
We type both into `aws configure` in the next step. 

```bash
aws configure --profile study-buddy-dev
```

It asks for four things: the access key ID, the secret access key (both from `create-access-key`), a default region (for example `us-east-1`) and an output format (`json`). The command is the same on every system. Then tell the tools to use that profile:
 
| Shell | Command | Lasts for |
|---|---|---|
| macOS / Linux | `export AWS_PROFILE=study-buddy-dev` | this terminal window |
| Windows Command Prompt | `set AWS_PROFILE=study-buddy-dev` | this window (`setx AWS_PROFILE study-buddy-dev` keeps it for new windows) |
| Windows PowerShell | `$env:AWS_PROFILE="study-buddy-dev"` | this window |
 
We can also put the line `AWS_PROFILE=study-buddy-dev` in the project's `.env` file in step 0.5. Check who we are:
 
```bash
aws sts get-caller-identity
```
 
The `Arn` in the answer must end with `user/study-buddy-dev`. If it shows our admin user or root instead, the wrong profile is active.

###### 0.3 Budget alert (do this before anything else)

1. Console → **Billing and Cost Management** → **Budgets** → **Create budget**.
2. Choose a **monthly cost budget** (for example 10 USD) and add an **email alert at 80%**.

> 💡 A budget alert warns us. It does not stop spending, so the cleanup steps in later labs still matter.

###### 0.4 Pick a region and check model access

1. Choose **one region** for all labs (the examples use `us-east-1`). Keep it the same everywhere: knowledge bases, vector stores and models must live in a consistent region.
2. In the Bedrock console, open the **model catalog** and confirm we can use:
   - **Titan Text Embeddings V2** (model ID `amazon.titan-embed-text-v2:0`)
   - **one small, cheap chat model** (a Claude Haiku-class or an Amazon Nova Lite/Micro-class model)
3. Copy the chat model's **model ID**. If a call later fails saying the model needs an **inference profile**, use the profile ID with the region prefix (for example `us.` in front of the model ID) from the console instead.

{{% callout note %}}
Some providers ask for a one-time use-case form the first time we use their models. Model availability and IDs change, so trust the console over any ID printed in a tutorial. That is why the chat model ID lives in `.env`, not in the code.
{{% /callout %}}

###### 0.5 Create the project

{{< tabs name="Create the project" >}}
{{% tab name="macOS / Linux" %}}
```bash
mkdir study-buddy && cd study-buddy
npm init -y
npm i @aws-sdk/client-bedrock-runtime dotenv
npm i -D typescript tsx @types/node
mkdir -p src/lib corpus data
```
{{% /tab %}}
{{% tab name="Windows Command Prompt" %}}
```bat
mkdir study-buddy
cd study-buddy
npm init -y
npm i @aws-sdk/client-bedrock-runtime dotenv
npm i -D typescript tsx @types/node
mkdir src\lib corpus data
```
Command Prompt's `mkdir` creates the missing parent folder (`src`) by itself, and it does not understand `-p`. That flag is why `mkdir -p` printed "The syntax of the command is incorrect."
{{% /tab %}}
{{% tab name="Windows PowerShell" %}}
```powershell
mkdir study-buddy; cd study-buddy
npm init -y
npm i @aws-sdk/client-bedrock-runtime dotenv
npm i -D typescript tsx @types/node
mkdir src/lib, corpus, data
```
{{% /tab %}}
{{< /tabs >}}

Check the result with `ls` (macOS / Linux, PowerShell) or `dir` (Command Prompt). We should see `package.json`, `node_modules`, `src`, `corpus` and `data`, and a `lib` folder inside `src`.

`package.json`: `npm init -y` creates this file with `"type": "commonjs"`. We **change** that value to `"module"` (do not add a second `type` line) and replace the placeholder `test` script with ours. The version numbers will differ from the ones below. Keep the ones npm chose:

```json
{
  "name": "study-buddy",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "smoke": "tsx src/smoke.ts",
    "golden": "tsx src/golden.ts",
    "lab1": "tsx src/lab1.ts",
    "chunks": "tsx src/chunks-preview.ts",
    "create-index": "tsx src/create-index.ts",
    "ingest": "tsx src/ingest.ts",
    "ask": "tsx src/ask.ts",
    "eval": "tsx src/eval.ts",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@aws-sdk/client-bedrock-runtime": "^3.1190.0",
    "dotenv": "^18.0.10"
  },
  "devDependencies": {
    "@types/node": "^26.6.12",
    "tsx": "^4.23.16",
    "typescript": "^7.0.2"
  }
}
```

The changes from the generated file are: `"type"` is now `"module"`, the `scripts` section is ours, `"private": true` stops an accidental `npm publish`, and the unused `main`, `description`, `keywords`, `author` and `license` lines are gone (they are harmless if we keep them).

{{% callout note %}}
**Why `"module"`?** Our code uses `import` statements and top-level `await` (an `await` outside any function). Node and `tsx` accept those only when the package is an ES module. With `"commonjs"`, we would see an error such as *Top-level await is currently not supported with the cjs output format*.
{{% /callout %}}

`tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "noEmit": true,
    "types": ["node"]
  },
  "include": ["src"]
}
```

{{% callout note %}}
**Why `"types": ["node"]`?** Recent TypeScript versions no longer load `@types/node` on their own. Without that line we get `Cannot find name 'process'`.

**Why `tsx`?** It runs `.ts` files directly, so there is no build step. Imports inside the project use a `.js` ending (`"./lib/math.js"`) even though the file is `.ts`. That is the Node ESM rule, and `tsx` maps it for us.
{{% /callout %}}

`.env` (never commit it) and `.gitignore`:

```text
# .env
AWS_REGION=us-east-1
GEN_MODEL_ID=<the chat model ID or inference profile ID we copied>
```

```text
# .gitignore
node_modules
.env
data/index-*.json
data/eval-*.json
```

{{% callout note %}}
**Creating these two files on Windows.** The simplest way is to create them in an editor such as VS Code (`code .env`). If we use Notepad, choose **Save as type: All files** so it does not save `.env.txt`, and use **UTF-8** encoding. A file named `.env.txt` is silently ignored, and a stray byte-order mark at the start can make the first variable unreadable. `dir` (Command Prompt) or `ls` (PowerShell) shows the real file name. Windows Explorer hides known extensions by default, so turn on **File name extensions** in the View menu to check.
{{% /callout %}}

###### 0.6 The Bedrock helper (used by every lab)

`src/lib/bedrock.ts` is the only file that talks to AWS. Everything else calls `embed()` and `generate()`.

```ts
import "dotenv/config";
import {
  BedrockRuntimeClient,
  InvokeModelCommand,
  ConverseCommand,
} from "@aws-sdk/client-bedrock-runtime";

export const EMBED_MODEL = "amazon.titan-embed-text-v2:0";

const client = new BedrockRuntimeClient({
  region: process.env.AWS_REGION ?? "us-east-1",
});

async function withRetry<T>(fn: () => Promise<T>, tries = 5): Promise<T> {
  for (let i = 0; ; i++) {
    try {
      return await fn();
    } catch (e: any) {
      if (e?.name !== "ThrottlingException" || i >= tries) throw e;
      await new Promise((r) => setTimeout(r, 500 * 2 ** i)); // back off, then retry
    }
  }
}

/** Text in, vector out. Titan V2 supports 1024 (default), 512 or 256 dimensions. */
export async function embed(text: string, dimensions = 1024): Promise<number[]> {
  const res = await withRetry(() =>
    client.send(
      new InvokeModelCommand({
        modelId: EMBED_MODEL,
        contentType: "application/json",
        accept: "application/json",
        body: JSON.stringify({ inputText: text, dimensions, normalize: true }),
      })
    )
  );
  const json = JSON.parse(new TextDecoder().decode(res.body));
  return json.embedding as number[];
}

/** Generation through the Converse API (same code works for Claude, Nova, Llama...). */
export async function generate(system: string, prompt: string, maxTokens = 600): Promise<string> {
  const res = await withRetry(() =>
    client.send(
      new ConverseCommand({
        modelId: process.env.GEN_MODEL_ID!,
        system: [{ text: system }],
        messages: [{ role: "user", content: [{ text: prompt }] }],
        inferenceConfig: { maxTokens, temperature: 0.2 },
      })
    )
  );
  const block = res.output?.message?.content?.[0];
  return block && "text" in block && block.text ? block.text : "";
}

/** Used only by the Lab 1 stretch goal: a second embedding model that ALSO returns 1024 numbers. */
export async function embedCohere(text: string): Promise<number[]> {
  const res = await withRetry(() =>
    client.send(
      new InvokeModelCommand({
        modelId: "cohere.embed-english-v3",
        contentType: "application/json",
        accept: "application/json",
        body: JSON.stringify({ texts: [text], input_type: "search_document" }),
      })
    )
  );
  return JSON.parse(new TextDecoder().decode(res.body)).embeddings[0] as number[];
}
```

`src/smoke.ts`:

```ts
import { embed, generate } from "./lib/bedrock.js";

const v = await embed("hello world", 256);
console.log("embedding length:", v.length); // expect 256

const text = await generate("You are terse.", "Say hi in five words.");
console.log("model says:", text);
```

```bash
npm run smoke
```

{{< accordion "Expected output" >}}
```text
embedding length: 256
model says: Hello there, how are you?
```
The wording of the second line will differ. What matters: **256**, and some greeting.
{{< /accordion >}}

{{< accordion "If it fails" >}}
| Error | Likely cause | Fix |
|---|---|---|
| `Could not load credentials` | No AWS credentials in this shell | Run `aws configure`, or `aws sso login` and set `AWS_PROFILE` |
| `AccessDeniedException` | Missing IAM permission, or the model is not enabled for us | Check the policy in 0.2 and the model catalog in 0.4 |
| `ValidationException` mentioning on-demand throughput or an inference profile | The model must be called through an inference profile | Use the profile ID (region prefix such as `us.`) as `GEN_MODEL_ID` |
| `ResourceNotFoundException` or "model identifier is invalid" | Wrong model ID or a region where it is not offered | Copy the ID from the console for our region |
| `ThrottlingException` | Too many requests | The helper retries. If it persists, slow down or request a quota increase |
| `Cannot find name 'process'` | `types` missing in `tsconfig.json` | Add `"types": ["node"]` |
| `running scripts is disabled on this system` (PowerShell) | PowerShell's execution policy blocks `npm.ps1` | Use Command Prompt instead, or run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once |
| `.env` values are ignored (Windows) | The file is really `.env.txt`, or was saved with a byte-order mark | Re-create it in VS Code, and show file extensions in Explorer to check the name |
| `'tsx' is not recognized` | Run directly instead of through npm | Use `npm run smoke`, or `npx tsx src/smoke.ts` |
{{< /accordion >}}

###### 0.7 Our corpus and our test set

1. Copy our cheatsheet `.md` files into `corpus/`.
2. Create `src/golden.ts`. It pulls every `<details><summary>Question?</summary>Answer</details>` block into a test file:

```ts
import { readdirSync, readFileSync, writeFileSync, mkdirSync } from "node:fs";

mkdirSync("data", { recursive: true });

type Golden = { question: string; answer: string; source: string };
const golden: Golden[] = [];
const re = /<details>\s*<summary>([\s\S]*?)<\/summary>([\s\S]*?)<\/details>/g;

for (const file of readdirSync("corpus").filter((f) => f.endsWith(".md"))) {
  const md = readFileSync(`corpus/${file}`, "utf8");
  for (const m of md.matchAll(re)) {
    const question = m[1].trim();
    const answer = m[2].trim();
    if (question.endsWith("?")) golden.push({ question, answer, source: file });
  }
}

writeFileSync("data/golden.json", JSON.stringify(golden, null, 2));
console.log(`${golden.length} golden questions written to data/golden.json`);
const bySource = golden.reduce<Record<string, number>>((acc, g) => {
  acc[g.source] = (acc[g.source] ?? 0) + 1;
  return acc;
}, {});
console.table(bySource);
```

3. Create `data/out-of-scope.json`: questions our notes **cannot** answer. A good system must refuse them.

```json
[
  "What is the capital of Australia?",
  "How do I configure a Kubernetes ingress controller?",
  "Who won the 2018 football World Cup?",
  "What is the boiling point of ethanol?",
  "How do I bake sourdough bread?"
]
```

```bash
npm run golden
```

{{< accordion "Expected output with the four pages used while writing this lab" >}}
```text
54 golden questions written to data/golden.json
finetuning.md     20
generative-ai.md   8
rag.md            26
```
The numbers will differ if the pages differ. Aim for **at least 30**.
{{< /accordion >}}

{{% callout warning %}}
**Why the flashcards must stay out of the index.** The answer to each flashcard question is written right under it. If we indexed that text, "retrieval" would find the answer sitting next to the question, and every test would pass for the wrong reason. The cleaning step in Lab 2 removes `<details>` blocks from the corpus for this reason. This is called **test leakage**, and it is one of the most common ways to fool ourselves in RAG evaluation.
{{% /callout %}}

###### ✅ Lab 0 checkpoint

- [ ] `npm run smoke` prints `embedding length: 256` and a greeting
- [ ] `data/golden.json` exists with 30 or more questions
- [ ] A budget alert exists

{{< accordion "Think about it: why do the model IDs and region live in `.env`?" >}}
Model IDs, inference profiles and regional availability change often, and the right choice differs per account. Keeping them in configuration means we change one line, not our code. It also keeps account-specific values out of Git.
{{< /accordion >}}

---

## ➡️ Next

We now have the project, our notes and a test set. Next we turn text into vectors and search by meaning.

➡️ Next: [Lab 1: Search by meaning]({{< ref "/project/study-buddy/lab-1/_index.md" >}})

