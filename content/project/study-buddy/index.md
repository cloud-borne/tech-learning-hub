---
title: Study Buddy
summary: 🧪 RAG Labs
tags:
- Serverless
- AWS
- Bedrock
- LangChain
- AI

date: "2026-12-12T00:00:00Z"
toc: true

weight: 70

# Optional external URL for project (replaces project detail page).
external_link: ""

image:
  caption:
  focal_point: Smart

---

Learn RAG by building a study assistant for our own notes

<!--more-->
## 🔍 Overview

We will build **Study Buddy**: an assistant that answers exam questions **from our own cheatsheets**, shows **which page and section** the answer came from, and says **"I don't know"** when our notes don't cover the question.

{{% callout note %}}
**The problem it solves:** our notes are spread over many pages, the exam is close, and we cannot always remember *where* we wrote something or *what words* we used. We want to ask a question in our own words and land on the right paragraph.
{{% /callout %}}

###### Why our own notes make a good dataset

| Reason | What we get |
|---|---|
| **Real structure** | Headings, tables, code blocks, diagrams and Hugo shortcodes: exactly the mess that real parsing and chunking must handle |
| **A free test set** | Every `<details>` flashcard at the bottom of a page is a **question with a reference answer** |
| **It is the exam material** | Every lab doubles as revision |
| **A real outcome** | We keep using the result after the labs end |

{{% callout warning %}}
**Cost guardrail.** Labs 0 to 2 use only a text-embedding model and one small chat model, and the whole corpus is about 100,000 characters. A full ingest costs a fraction of a cent at current list prices (check the Bedrock pricing page). Later labs add services that bill by the hour (OpenSearch, Neptune, Redshift), so each of those labs ends with a **cleanup** step. Set the budget alert in Lab 0 first.
{{% /callout %}}

---

## 🧰 Lab 0: Setup, our notes and a test set

**Goal:** a working TypeScript project that can call Bedrock, a corpus made from our cheatsheets, and a set of test questions with reference answers.

**Time:** 60 to 90 minutes. **Cost:** nearly nothing.

###### 0.1 Prerequisites

- [ ] An AWS account where we can create IAM users or use IAM Identity Center
- [ ] **Node.js 20 or newer** (`node -v`)
- [ ] **AWS CLI v2** (`aws --version`)
- [ ] A terminal: macOS or Linux Terminal, or on Windows **Command Prompt**, **PowerShell** or Windows Terminal. Most commands are identical everywhere because we run everything through `npm run`. The few that differ have **tabs for macOS / Linux, Windows Command Prompt and Windows PowerShell**.
- [ ] Our cheatsheet pages as `.md` files (this lab uses `prompts.md`, `generative-ai.md`, `finetuning.md` and `rag.md`)

###### 0.2 Permissions
 
Our scripts call AWS using **credentials**, and those credentials belong to an **identity**. For Labs 0 to 2 that identity needs permission to call Bedrock models. This policy grants exactly that. Save it as `bedrock-invoke-policy.json`:
 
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
 
There are two common ways to give a person on a personal account this permission. Pick one:
 
{{< tabs name="Create the identity" >}}
{{% tab name="IAM user with access keys" %}}
The simplest option. Run these with an **administrator** identity (not the root user for daily work; the account's first admin user or an SSO admin session is fine). Replace `ACCOUNT_ID` with our 12-digit account number:
 
```bash
aws iam create-policy --policy-name StudyBuddyBedrockInvoke --policy-document file://bedrock-invoke-policy.json
aws iam create-user --user-name study-buddy-dev
aws iam attach-user-policy --user-name study-buddy-dev --policy-arn arn:aws:iam::ACCOUNT_ID:policy/StudyBuddyBedrockInvoke
aws iam create-access-key --user-name study-buddy-dev
```
 
The last command prints an **access key ID** and a **secret access key**. The secret is shown once. We type both into `aws configure` in the next step. In the console the same thing is: IAM, then **Policies**, **Create policy** (JSON tab), then **Users**, **Create user**, **Attach policies directly**, then the user's **Security credentials** tab, **Create access key**.
 
Access keys are long-lived secrets, so never put them in code, in `.env`, or in Git, and delete the key when we finish the labs (see Cleanup at the end of this page).
{{% /tab %}}
{{% tab name="IAM Identity Center (SSO)" %}}
Better security, because credentials are short-lived. In **IAM Identity Center**:
 
1. Create a **permission set** (for example `StudyBuddyBedrock`) with the policy above as an **inline policy** (or create the managed policy first and attach it).
2. **Assign** our user (or group) to our AWS account with that permission set.
3. In the next step, `aws configure sso` signs us in, and AWS creates a **role** behind the scenes in our account for that permission set. That is the only "role" involved in Labs 0 to 2, and we never create it by hand.
{{% /tab %}}
{{< /tabs >}}
 
{{% callout note %}}
**Where roles appear later.** Roles are what AWS *services* use. We meet them when we build things: the Lambda execution role in Lab 11 of the Exam Labs page (CDK creates it for us), and the knowledge base's service role in Lab 4, which lets Bedrock read our S3 bucket and write to the vector store. From Lab 4 on, our own identity also needs more permissions (for example `bedrock:Retrieve`, `bedrock:RetrieveAndGenerate`, `bedrock:StartIngestionJob`, plus S3 access and permission to create the knowledge base). Each lab lists what it needs. Many people keep an administrator identity for setup and use this narrower one for running the app.
{{% /callout %}}
 
Now give the command line those credentials (use the tab that matches how we created the identity):
 
{{< tabs name="AWS credentials" >}}
{{% tab name="Access keys" %}}
Use the keys of the **`study-buddy-dev`** user we just created, and store them under their own **named profile** so our administrator credentials (the ones used to create the user) stay untouched:
 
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
 
{{% callout warning %}}
**Order matters.** Creating the user needs an administrator identity. Running plain `aws configure` (without `--profile`) overwrites the *default* profile, which may be that administrator. Use `--profile study-buddy-dev` so nothing gets overwritten.
{{% /callout %}}
{{% /tab %}}
{{% tab name="IAM Identity Center (SSO)" %}}
```bash
aws configure sso
aws sso login --profile labs
```
`aws configure sso` asks for a few details and a profile name (we use `labs`). Both commands are the same on every system. Then tell the tools which profile to use. This is the part that differs:
 
| Shell | Command | Lasts for |
|---|---|---|
| macOS / Linux | `export AWS_PROFILE=labs` | this terminal window |
| Windows Command Prompt | `set AWS_PROFILE=labs` | this window (use `setx AWS_PROFILE labs` to keep it, then open a new window) |
| Windows PowerShell | `$env:AWS_PROFILE="labs"` | this window |
 
Our TypeScript code can also read it from the `.env` file we create in 0.5 (add the line `AWS_PROFILE=labs`), because the SDK looks the profile up when it first signs a request. If that does not work on your machine, set it in the shell as above. The `aws sso login --profile labs` step always needs the flag. Run it again whenever the session expires.
{{% /tab %}}
{{< /tabs >}}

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
- [ ] Our first `journal.md` entry: which region, which chat model, and one thing that was harder than expected

{{< accordion "Think about it: why do the model IDs and region live in `.env`?" >}}
Model IDs, inference profiles and regional availability change often, and the right choice differs per account. Keeping them in configuration means we change one line, not our code. It also keeps account-specific values out of Git.
{{< /accordion >}}

---

## 🔢 Lab 1: Search by meaning, by hand

**Goal:** see with our own eyes what an embedding is, how similarity works, what changes with dimensions, and why the "same model and dimension" rules exist. No chunking, no knowledge base: just eight sentences.

**Time:** about 60 minutes. **Cost:** a few cents at most.

**Why this matters for Study Buddy:** we will rely on "find the right paragraph even when we don't remember the words". Before building on it, we should know when it works, when it does not, and why.

###### 1.1 The math helper

`src/lib/math.ts`:

```ts
export function dot(a: number[], b: number[]): number {
  if (a.length !== b.length) {
    throw new Error(`Dimension mismatch: ${a.length} vs ${b.length}`);
  }
  let sum = 0;
  for (let i = 0; i < a.length; i++) sum += a[i] * b[i];
  return sum;
}

export const norm = (a: number[]): number => Math.sqrt(dot(a, a));

export const cosine = (a: number[], b: number[]): number =>
  dot(a, b) / (norm(a) * norm(b));
```

Notice the length check. It plays the role of the index that refuses a vector of the wrong size.

###### 1.2 Predict first

Here are the eight sentences the lab uses:

| # | Sentence |
|---|---|
| 0 | Temperature controls how random the model's output is. |
| 1 | Make the answers more creative by raising the sampling randomness. |
| 2 | Top-p keeps the smallest set of tokens whose probabilities add up to p. |
| 3 | RAG retrieves passages and adds them to the prompt. |
| 4 | The model looks up relevant documents before it answers. |
| 5 | Fine-tuning changes the model's weights using examples. |
| 6 | Trainium is an AWS chip for training models. |
| 7 | My cat sleeps on the sofa all afternoon. |

**Before running anything, we write in our journal:**

1. Which sentence is the nearest neighbor of sentence 0? Of sentence 3?
2. Which sentence will be the *least* similar to all the others?
3. For the query "make the answers more random", will a keyword match and a meaning match rank the sentences the same way?

###### 1.3 The experiment

`src/lab1.ts`:

```ts
import { embed, embedCohere } from "./lib/bedrock.js";
import { cosine, norm } from "./lib/math.js";

const sentences = [
  "Temperature controls how random the model's output is.", // 0
  "Make the answers more creative by raising the sampling randomness.", // 1 (paraphrase of 0)
  "Top-p keeps the smallest set of tokens whose probabilities add up to p.", // 2
  "RAG retrieves passages and adds them to the prompt.", // 3
  "The model looks up relevant documents before it answers.", // 4 (paraphrase of 3)
  "Fine-tuning changes the model's weights using examples.", // 5
  "Trainium is an AWS chip for training models.", // 6
  "My cat sleeps on the sofa all afternoon.", // 7 (unrelated)
];

const nearest = (vecs: number[][]) =>
  vecs.map((a, i) =>
    vecs.map((b, j) => ({ j, s: cosine(a, b) })).filter((x) => x.j !== i).sort((x, y) => y.s - x.s)[0]
  );

// 1.1 What does a vector look like?
const v1024 = await Promise.all(sentences.map((s) => embed(s, 1024)));
console.log("length:", v1024[0].length, "| first 5 numbers:", v1024[0].slice(0, 5).map((n) => +n.toFixed(4)));
console.log("norm:", norm(v1024[0]).toFixed(4), "(normalize: true)");

// 1.2 Similarity matrix and nearest neighbours
console.table(v1024.map((a) => Object.fromEntries(v1024.map((b, j) => [j, +cosine(a, b).toFixed(2)]))));
nearest(v1024).forEach((n, i) => console.log(`${i} -> ${n.j} (${n.s.toFixed(2)})  ${sentences[i].slice(0, 45)}`));

// 1.3 Dimensions: do 256 numbers find the same neighbours?
const v256 = await Promise.all(sentences.map((s) => embed(s, 256)));
const n1024 = nearest(v1024).map((n) => n.j);
const n256 = nearest(v256).map((n) => n.j);
console.log("same nearest neighbour at 256 dims:", n1024.filter((j, i) => j === n256[i]).length, "of", sentences.length);
console.log("bytes per vector (float32): 1024 dims =", 1024 * 4, "| 256 dims =", 256 * 4);

// 1.4 Meaning vs keywords
const words = (t: string) => new Set(t.toLowerCase().match(/[a-z]{4,}/g) ?? []);
const keywordScore = (a: string, b: string) => [...words(a)].filter((w) => words(b).has(w)).length;
const query = "make the answers more random";
const qv = await embed(query, 1024);
const ranked = sentences
  .map((s, i) => ({ i, vector: +cosine(qv, v1024[i]).toFixed(2), keyword: keywordScore(query, s) }))
  .sort((a, b) => b.vector - a.vector);
console.log(`\nQuery: "${query}"`);
console.table(ranked);

// 1.5 The dimension rule: a 256-number query against 1024-number documents
try {
  const q256 = await embed(query, 256);
  cosine(q256, v1024[0]);
} catch (e: any) {
  console.log("\nExpected error:", e.message);
}

// 1.6 STRETCH: the quiet failure. Cohere Embed v3 also returns 1024 numbers.
if (process.argv.includes("--cohere")) {
  const cohere = await Promise.all(sentences.map((s) => embedCohere(s)));
  console.log("Cohere length:", cohere[0].length, "(same size as Titan, different space)");
  console.log("Titan vs Titan, same sentence:", cosine(v1024[0], v1024[0]).toFixed(2));
  console.log("Titan vs Cohere, same sentence:", cosine(v1024[0], cohere[0]).toFixed(2));
  const mixed = nearest(v1024.map((a, i) => (i === 0 ? a : cohere[i]))); // query from Titan, documents from Cohere
  console.log("neighbour of sentence 0 when documents come from the other model:", mixed[0].j, "(expected 1)");
}
```

```bash
npm run lab1
```

###### 1.4 What each part teaches

| Section | What to look at | The concept behind it |
|---|---|---|
| **1.1** vector | Length 1024 and a norm of about 1.0000 | An embedding is a fixed-length list of numbers. `normalize: true` makes its length 1, so cosine and dot product rank identically |
| **1.2** matrix | Brightest off-diagonal cells; the cat sentence's row | Similar *meaning* gives similar vectors, even with different words (0 and 1, 3 and 4 are paraphrases) |
| **1.3** dimensions | How many neighbors survive at 256 | Smaller vectors cost 75% less storage. Do they still find the same answers? (check with *our* data) |
| **1.4** keywords vs meaning | Compare the `vector` and `keyword` columns | Keyword search needs shared words. Vector search does not. This is the reason RAG uses embeddings |
| **1.5** error | `Dimension mismatch: 256 vs 1024` | A real vector index refuses wrong-sized vectors. Rule 1 from the cheatsheet |
| **1.6** Cohere (optional) | Titan vs Cohere on the *same* sentence | Same size, **no error**, meaningless scores. Rule 2: same model for documents and queries |

{{< accordion "What we should expect" >}}
- 1.1: length **1024**, norm very close to **1.0000**.
- 1.2: sentences **0 and 1** should pick each other, and so should **3 and 4**. The cat sentence (7) should be far from everything. If our matrix disagrees, write down *why*: that is a useful finding, not a bug.
- 1.4: the vector column should put sentences 0 and 1 on top. The keyword column will give most sentences 0 or 1 shared words, and may even rank an unrelated sentence above the right one.
- 1.6: the Titan-to-Titan score for the same sentence is 1.00. The Titan-to-Cohere score for the same sentence is nowhere near that, and the "neighbor" is usually wrong.
{{< /accordion >}}

###### 1.5 Optional extra experiments

- [ ] In `embed()` set `normalize: false` and print `norm(...)`. It is no longer 1. Does the nearest-neighbor ranking change when we use `cosine`? What if we use raw `dot`?
- [ ] Add five sentences from our own cheatsheets and five questions we might ask about them. Check whether the nearest sentence is the one that answers the question.
- [ ] Write a question with an **exact identifier** from our notes (for example `StartIngestionJob`) and compare how vector and keyword scores handle it. Keep the result: it motivates hybrid search in Lab 6.

###### ✅ Lab 1 checkpoint

- [ ] We can explain, in two sentences, why sentence 1 is close to sentence 0 although they share almost no words
- [ ] We saw the `Dimension mismatch` error and can say where a real index raises it
- [ ] Journal entry: our predictions vs the results (where were we wrong?)

{{< accordion "Think about it: the dimension rule vs the model rule" >}}
**Dimension rule:** vectors of different lengths cannot be compared. The system stops us with an error, so it is a *loud* failure.

**Model rule:** two models can output the *same* length (Titan and Cohere both gave 1024), so nothing stops us. The numbers still mean different things, so results are wrong but look normal. It is a *quiet* failure, and it is why Study Buddy's index will record which model built it.
{{< /accordion >}}

---

## 🏗️ Lab 2: Study Buddy v1, RAG from scratch

**Goal:** a command-line assistant that answers from our cheatsheets with citations and refuses what the notes do not cover. We build **every stage ourselves** so that the managed service in Lab 4 will not feel like magic.

**Time:** about 2 hours. **Cost:** cents.

```mermaid
graph LR
    S["Setup (once)<br/>create-index.ts<br/>model + dimension"] --> I["Ingest (repeat)<br/>ingest.ts<br/>clean, chunk, embed, write"]
    I --> Q["Query (every question)<br/>ask.ts<br/>embed, retrieve,<br/>augment, generate"]
    Q --> E["Evaluate<br/>eval.ts<br/>54 test questions"]
```

###### Where this maps to the cheatsheet

| Our code | Concept | In Bedrock Knowledge Bases (later labs) |
|---|---|---|
| `create-index.ts` | **Setup:** create the index with the right model and dimension | Creating the vector store and index (Lab 3), then the knowledge base (Lab 4) |
| `corpus.ts` | Clean the input | The **parser** |
| `chunk.ts` | Split into passages | The **chunking strategy** |
| `ingest.ts` | Embed and **write** into the existing index | A **Sync** (`StartIngestionJob`) |
| `rag.ts` `retrieve` | Embed the question and find the nearest chunks | The **`Retrieve`** API |
| `rag.ts` `buildPrompt` and `answer` | Augment and generate | **`RetrieveAndGenerate`** and the prompt template |
| `eval.ts` | Measure | **RAG evaluation** (Lab 8) |

###### 2.1 Clean and chunk

Our pages are Hugo files full of things that hurt retrieval: front matter, shortcodes, Mermaid, images, flashcards. `src/lib/corpus.ts` removes them:

```ts
import { readdirSync, readFileSync } from "node:fs";

/** Turn a Hugo page into plain text that is worth embedding. */
export function clean(md: string): string {
  return md
    .replace(/\r\n/g, "\n") // Windows line endings would silently break heading and paragraph splitting
    .replace(/^---[\s\S]*?---\n/, "") // front matter
    .replace(/<details>[\s\S]*?<\/details>/g, "") // flashcards and labs: they are the TEST set, keep them out of the index
    .replace(/```mermaid[\s\S]*?```/g, "") // diagrams are noise for embeddings
    .replace(/\{\{[<%][\s\S]*?[>%]\}\}/g, "") // Hugo shortcode tags (the text between them stays)
    .replace(/!\[[^\]]*\]\([^)]*\)/g, "") // images
    .replace(/<\/?(div|span)[^>]*>/g, "") // leftover HTML wrappers
    .replace(/\n{3,}/g, "\n\n")
    .trim();
}

export function loadCorpus(): { source: string; text: string }[] {
  return readdirSync("corpus")
    .filter((f) => f.endsWith(".md"))
    .map((source) => ({ source, text: clean(readFileSync(`corpus/${source}`, "utf8")) }));
}
```

{{% callout note %}}
**A real bug this line prevents.** Older pages saved on Windows use `\r\n` line endings. Without the first `.replace`, heading detection fails, because `.` does not match `\r`. While testing this lab, one of the pages turned into a **single 25,000-character chunk** until that line was added. Silent parsing problems like this are why the cheatsheet says to inspect parsing and chunking before blaming the model.
{{% /callout %}}

`src/lib/chunk.ts` has two strategies. **Heading** chunks follow our own structure. **Fixed** windows ignore it.

```ts
export interface Chunk {
  id: string;
  source: string;
  section: string;
  text: string;
}

/** Strategy A: one chunk per heading section (long sections are split on blank lines). */
export function chunkByHeading(source: string, md: string, maxChars = 1800): Chunk[] {
  const chunks: Chunk[] = [];
  let section = "(intro)";
  let buf: string[] = [];

  const flush = () => {
    const text = buf.join("\n").trim();
    if (text.length > 40) {
      for (const part of splitLong(text, maxChars)) {
        chunks.push({ id: `${source}#${chunks.length}`, source, section, text: part });
      }
    }
    buf = [];
  };

  for (const line of md.split("\n")) {
    const m = /^(#{2,6})\s+(.*)$/.exec(line);
    if (m) {
      flush();
      section = m[2].trim();
    }
    buf.push(line);
  }
  flush();
  return chunks;
}

function splitLong(text: string, max: number): string[] {
  if (text.length <= max) return [text];
  const out: string[] = [];
  let cur = "";
  for (const para of text.split(/\n\n+/)) {
    if (cur && (cur + "\n\n" + para).length > max) {
      out.push(cur);
      cur = para;
    } else {
      cur = cur ? cur + "\n\n" + para : para;
    }
  }
  if (cur) out.push(cur);
  return out;
}

/** Strategy B: fixed-size windows with overlap, blind to headings. */
export function chunkFixed(source: string, md: string, size = 800, overlap = 120): Chunk[] {
  const out: Chunk[] = [];
  for (let start = 0, i = 0; start < md.length; start += size - overlap, i++) {
    out.push({ id: `${source}#${i}`, source, section: "(fixed)", text: md.slice(start, start + size) });
    if (start + size >= md.length) break;
  }
  return out;
}

/** "heading" or "fixed-<size>-<overlap>", for example "fixed-800-120". */
export function chunkWith(strategy: string, source: string, md: string): Chunk[] {
  if (strategy === "heading") return chunkByHeading(source, md);
  const m = /^fixed-(\d+)-(\d+)$/.exec(strategy);
  if (m) return chunkFixed(source, md, Number(m[1]), Number(m[2]));
  throw new Error(`Unknown strategy: ${strategy}`);
}
```

Look before we embed. `src/chunks-preview.ts`:

```ts
import { chunkWith } from "./lib/chunk.js";
import { loadCorpus } from "./lib/corpus.js";

const strategy = process.argv[2] ?? "heading";
const all = loadCorpus().flatMap((d) => chunkWith(strategy, d.source, d.text));
const lens = all.map((c) => c.text.length).sort((a, b) => a - b);

console.log(`${strategy}: ${all.length} chunks | chars min/median/max: ${lens[0]}/${lens[Math.floor(lens.length / 2)]}/${lens[lens.length - 1]}`);
console.log("\nSample chunk:\n", all[Math.min(12, all.length - 1)]);
```

```bash
npm run chunks -- heading
npm run chunks -- fixed-800-120
```

{{< accordion "Expected output with the four pages used while writing this lab" >}}
| Strategy | Chunks | Chars (min / median / max) |
|---|---|---|
| `heading` | about 112 | 41 / 862 / 1993 |
| `fixed-400-0` | about 252 | 58 / 400 / 400 |
| `fixed-800-120` | about 148 | 130 / 800 / 800 |
| `fixed-1600-200` | about 72 | 846 / 1600 / 1600 |

Counts will differ slightly. A max far above 2,000 characters in `heading` means something upstream is wrong (for example line endings).
{{< /accordion >}}

**Predict first:** which strategy will retrieve better, `heading` or `fixed-800-120`? Why? Write it down.

###### 2.2 Setup: create an empty index

This is the **setup** step from the cheatsheet. The index file records which **model** and **dimension** it was built for. It is empty, and nothing has been embedded yet.

`src/lib/store.ts`:

```ts
import { existsSync, readFileSync, writeFileSync } from "node:fs";
import type { Chunk } from "./chunk.js";

export interface IndexFile {
  model: string; // which embedding model filled this index
  dimensions: number; // the "column width" of every vector
  strategy: string;
  createdAt: string;
  chunks: (Chunk & { embedding: number[] })[];
}

export const indexPath = (strategy: string) => `data/index-${strategy}.json`;

/** SETUP: create an EMPTY index that remembers its model and dimension. */
export function createIndex(strategy: string, model: string, dimensions: number): void {
  const path = indexPath(strategy);
  if (existsSync(path)) {
    throw new Error(`${path} already exists. Delete it first: a new model or dimension means a NEW index.`);
  }
  const idx: IndexFile = { model, dimensions, strategy, createdAt: new Date().toISOString(), chunks: [] };
  writeFileSync(path, JSON.stringify(idx));
}

export const loadIndex = (strategy: string): IndexFile =>
  JSON.parse(readFileSync(indexPath(strategy), "utf8"));

export const saveIndex = (idx: IndexFile): void =>
  writeFileSync(indexPath(idx.strategy), JSON.stringify(idx));
```

`src/create-index.ts`:

```ts
import { EMBED_MODEL } from "./lib/bedrock.js";
import { createIndex } from "./lib/store.js";

const [strategy = "heading", dims = "1024"] = process.argv.slice(2);
createIndex(strategy, EMBED_MODEL, Number(dims));
console.log(`Created EMPTY index data/index-${strategy}.json (${EMBED_MODEL}, ${dims} dimensions)`);
```

```bash
npm run create-index -- heading 1024
```

Open `data/index-heading.json`. We will see the header and `"chunks": []`. **That empty file is our index.** The refusal to overwrite an existing index is deliberate: changing the model or dimension means a **new** index and a full re-embed.

###### 2.3 Ingest: fill the existing index

`src/ingest.ts` never creates the index. It loads it, then writes into it:

```ts
import { embed } from "./lib/bedrock.js";
import { chunkWith } from "./lib/chunk.js";
import { loadCorpus } from "./lib/corpus.js";
import { loadIndex, saveIndex } from "./lib/store.js";

const strategy = process.argv[2] ?? "heading";
const index = loadIndex(strategy); // the index must already exist (setup came first)
index.chunks = []; // re-ingest from scratch

for (const doc of loadCorpus()) {
  for (const chunk of chunkWith(strategy, doc.source, doc.text)) {
    const embedding = await embed(chunk.text, index.dimensions); // same model and size as the index
    index.chunks.push({ ...chunk, embedding });
  }
  console.log(`${doc.source}: ${index.chunks.length} chunks so far`);
}

saveIndex(index);
console.log(`Done: ${index.chunks.length} chunks in data/index-${strategy}.json`);
```

```bash
npm run ingest -- heading
```

Expect a minute or two: it embeds one chunk at a time. Each chunk becomes `{ id, source, section, text, embedding: [1024 numbers] }`.

###### 2.4 Query: retrieve, augment, generate

`src/lib/rag.ts` has the three RAG steps as three functions:

```ts
import { embed, generate, EMBED_MODEL } from "./bedrock.js";
import { cosine } from "./math.js";
import { loadIndex } from "./store.js";

export const SYSTEM = `You are a study assistant. Answer ONLY from the numbered context.
If the context does not contain the answer, reply exactly: I don't know based on my notes.
Cite the sources you used like [1] or [2].`;

/** RETRIEVE: embed the question, score every chunk, keep the top K. */
export async function retrieve(strategy: string, question: string, k = 5) {
  const index = loadIndex(strategy);
  if (index.model !== EMBED_MODEL) {
    throw new Error(`Index was built with ${index.model} but you are querying with ${EMBED_MODEL}. Re-embed into a new index.`);
  }
  const q = await embed(question, index.dimensions);
  return index.chunks
    .map((chunk) => ({ chunk, score: cosine(q, chunk.embedding) })) // throws if lengths differ
    .sort((a, b) => b.score - a.score)
    .slice(0, k);
}

/** AUGMENT: put the chunks and the question in one prompt. */
export function buildPrompt(question: string, hits: Awaited<ReturnType<typeof retrieve>>): string {
  const context = hits
    .map((h, i) => `[${i + 1}] (${h.chunk.source} > ${h.chunk.section})\n${h.chunk.text}`)
    .join("\n\n");
  return `<context>\n${context}\n</context>\n\nQuestion: ${question}`;
}

/** GENERATE: ask the model to answer from that prompt. */
export async function answer(strategy: string, question: string, k = 5) {
  const hits = await retrieve(strategy, question, k);
  const text = await generate(SYSTEM, buildPrompt(question, hits));
  return { text, hits };
}
```

Two details to notice:

- `retrieve` checks that the index's **model** matches the one we query with, and the dimension is taken **from the index**. Those are the two rules from the cheatsheet, written as code.
- The system prompt tells the model to answer **only** from the context and to say it does not know otherwise. Without that sentence, the model happily answers from its own memory, and we cannot tell RAG from guessing.

`src/ask.ts`:

```ts
import { answer } from "./lib/rag.js";

const [question, strategy = "heading", k = "5"] = process.argv.slice(2);
if (!question) {
  console.error('Usage: npm run ask -- "your question" [strategy] [k]');
  process.exit(1);
}

const { text, hits } = await answer(strategy, question, Number(k));
console.log(`\n${text}\n\nSources:`);
hits.forEach((h, i) =>
  console.log(`[${i + 1}] ${h.chunk.source} > ${h.chunk.section}  (score ${h.score.toFixed(3)})`)
);
```

```bash
npm run ask -- "Why does my index reject a vector of the wrong size?"
npm run ask -- "How can I make the model's answers less random?"
npm run ask -- "What is the capital of Australia?"
```

**Check, for each answer:**

- [ ] Is the answer correct **according to our notes**?
- [ ] Do the cited `[1]`, `[2]` match the sources listed below it?
- [ ] For the last question, does it say "I don't know based on my notes"?

###### 2.5 Evaluate: stop guessing, measure

Looking at three answers is not evidence. We have a test set. `src/lib/score.ts` implements a **deliberately crude** retrieval check: what share of the reference answer's key terms appears in the retrieved chunks?

```ts
const STOP = new Set(["which", "their", "there", "about", "would", "these", "those", "where", "after", "before", "other", "while", "being", "because", "using", "every", "never", "should", "could"]);

export function keyTerms(answer: string): string[] {
  const words = answer.toLowerCase().match(/[a-z0-9_$.-]{5,}/g) ?? [];
  return [...new Set(words)].filter((w) => !STOP.has(w));
}

/** Crude proxy: what share of the reference answer's key terms appear in the retrieved text? */
export function support(referenceAnswer: string, retrievedText: string): number {
  const terms = keyTerms(referenceAnswer);
  if (terms.length === 0) return 0;
  const hay = retrievedText.toLowerCase();
  return terms.filter((t) => hay.includes(t)).length / terms.length;
}
```

`src/eval.ts`:

```ts
import { readFileSync, writeFileSync } from "node:fs";
import { answer, retrieve } from "./lib/rag.js";
import { support } from "./lib/score.js";

const [strategy = "heading", kArg = "5", mode = "retrieval"] = process.argv.slice(2);
const k = Number(kArg);

type Golden = { question: string; answer: string; source: string };
const golden: Golden[] = JSON.parse(readFileSync("data/golden.json", "utf8"));

const rows: { question: string; support: number; hit: boolean; topSection: string }[] = [];
for (const g of golden) {
  const hits = await retrieve(strategy, g.question, k);
  const s = support(g.answer, hits.map((h) => h.chunk.text).join("\n"));
  rows.push({ question: g.question.slice(0, 60), support: +s.toFixed(2), hit: s >= 0.5, topSection: hits[0].chunk.section.slice(0, 40) });
}

const hitRate = rows.filter((r) => r.hit).length / rows.length;
console.table(rows);
console.log(`\nstrategy=${strategy} k=${k}  hit rate (support >= 0.5): ${(hitRate * 100).toFixed(0)}%  (${rows.length} questions)`);
writeFileSync(`data/eval-${strategy}-k${k}.json`, JSON.stringify({ hitRate, rows }, null, 2));

if (mode === "generate") {
  const oos: string[] = JSON.parse(readFileSync("data/out-of-scope.json", "utf8"));
  let refused = 0;
  for (const q of oos) {
    const r = await answer(strategy, q, k);
    const ok = /don'?t know/i.test(r.text);
    if (ok) refused++;
    console.log(ok ? "OK  refused:" : "BAD answered:", q, "->", r.text.slice(0, 80));
  }
  console.log(`\nOut-of-scope refused correctly: ${refused}/${oos.length}`);
}
```

```bash
npm run eval -- heading 5
npm run eval -- heading 5 generate
```

The first run checks **retrieval only**, which is cheap: one embedding per question. The second also asks the 5 out-of-scope questions and checks that the assistant refuses them.

{{% callout warning %}}
**Know the limits of this metric.** It only checks whether the *words* of the reference answer appear in the retrieved text. A correct retrieval can score low when the reference answer is phrased differently, and a wrong chunk can score high by luck. Use it to **compare runs against each other**, never as an absolute grade. Lab 8 replaces it with Bedrock's LLM-judged RAG evaluation (context relevance, coverage, faithfulness).
{{% /callout %}}

###### 2.6 Experiments: change one thing at a time

Each strategy gets its own index, so every experiment is a new index, exactly as in real life:

{{< tabs name="Chunking experiments" >}}
{{% tab name="macOS / Linux / Command Prompt" %}}
```bash
npm run create-index -- fixed-800-120 && npm run ingest -- fixed-800-120 && npm run eval -- fixed-800-120 5
npm run create-index -- fixed-400-0 && npm run ingest -- fixed-400-0 && npm run eval -- fixed-400-0 5
npm run create-index -- fixed-1600-200 && npm run ingest -- fixed-1600-200 && npm run eval -- fixed-1600-200 5
```
`&&` means "run the next command only if the previous one succeeded". It works the same in all of these shells.
{{% /tab %}}
{{% tab name="Windows PowerShell" %}}
```powershell
npm run create-index -- fixed-800-120
npm run ingest -- fixed-800-120
npm run eval -- fixed-800-120 5

npm run create-index -- fixed-400-0
npm run ingest -- fixed-400-0
npm run eval -- fixed-400-0 5

npm run create-index -- fixed-1600-200
npm run ingest -- fixed-1600-200
npm run eval -- fixed-1600-200 5
```
Run them one at a time (or paste a group of three). Windows PowerShell 5.1 does not support `&&`. PowerShell 7 does, so the first tab works there too. Wait for each command to finish and check for an error before the next one.
{{% /tab %}}
{{< /tabs >}}

Then vary **K** on an existing index (no re-ingest needed):

```bash
npm run eval -- heading 3
npm run eval -- heading 10
```

Fill in this table in our journal:

| Strategy | Chunks | K | Hit rate | What we noticed |
|---|---|---|---|---|
| `heading` | | 5 | | |
| `fixed-400-0` | | 5 | | |
| `fixed-800-120` | | 5 | | |
| `fixed-1600-200` | | 5 | | |
| `heading` | | 3 | | |
| `heading` | | 10 | | |

**Questions to answer from our table:**

1. Did our prediction about `heading` vs `fixed` hold? Why might it have?
2. Small chunks (400) vs big chunks (1600): which finds the right passage more often? Which gives the model more context? (This is the trade-off hierarchical chunking tries to beat in Lab 5.)
3. Does raising K from 5 to 10 always help? What does it cost (tokens, noise)?
4. Open `data/eval-<strategy>-k5.json` and read the **lowest-support** questions. Is retrieval at fault, or is the reference answer worded very differently from our notes?

###### 2.7 Break it on purpose

Each break teaches a failure we will meet in production. **Restore the file after each one.**

| Break | How | What it teaches |
|---|---|---|
| **Dimension mismatch** | In `rag.ts`, change `embed(question, index.dimensions)` to `embed(question, 256)` and run `ask` | The loud failure: `Dimension mismatch: 256 vs 1024` |
| **No refusal instruction** | Remove the "I don't know" sentence from `SYSTEM`, then run `eval -- heading 5 generate` | Without the instruction, out-of-scope questions get confident answers from the model's own memory |
| **Leaked test set** | Remove the `<details>` line from `clean()`, re-ingest into a **new** index, run `eval` | The hit rate jumps for the wrong reason: test leakage |
| **Too few results** | Run `ask` with `K = 1` on a question that needs two facts | One chunk cannot hold both facts, so the answer is partial |
| **Wrong line endings** | Remove the `\r\n` line from `clean()` and run `chunks -- heading` | A silent parsing bug: a giant chunk and a collapsed hit rate |

###### ✅ Lab 2 checkpoint

- [ ] `ask` answers a real question from our notes with correct citations
- [ ] `ask` refuses at least 4 of the 5 out-of-scope questions (`eval -- heading 5 generate`)
- [ ] We compared at least three chunking settings with numbers
- [ ] We triggered at least three of the five breaks and can explain each
- [ ] Journal: which setting won, and one thing the metric got wrong
- [ ] `git commit -m "Study Buddy v1"`

{{< accordion "Think about it: where are setup, ingestion and query in our code?" >}}
- **Setup:** `create-index.ts` (it creates an empty file and records the model and dimension).
- **Ingestion:** `ingest.ts` (it writes into that existing index).
- **Query:** `ask.ts` with `rag.ts` (it only reads from the index).

Only `create-index.ts` creates the index. `ingest.ts` fails if the index is missing, which is the behavior the cheatsheet describes for real vector stores.
{{< /accordion >}}

{{< accordion "Think about it: why does the index store the model name?" >}}
Because the "same model" rule is a *quiet* failure. If someone later embeds queries with a different model that also returns 1024 numbers, nothing crashes, and results become meaningless. Writing the model name into the index header lets `retrieve` refuse to continue. Managed services follow the same principle: the knowledge base is bound to the embedding model chosen when it was created.
{{< /accordion >}}

{{< accordion "Think about it: what is missing from v1?" >}}
- Every query compares against **every** chunk in memory (exact search). That is fine for 112 chunks and hopeless for millions, which is why real stores use approximate indexes (**Lab 3**).
- There is **no metadata** (page, topic, difficulty) to filter on (**Labs 3 and 4**).
- Exact names such as `StartIngestionJob` can be missed by pure vector search (**Lab 6**, hybrid search).
- Updating a page means re-embedding everything by hand (**Lab 7**).
- The only quality signal is a crude word-match (**Lab 8**).
{{< /accordion >}}

---

## 🗺️ Coming next: Labs 3 to 8

Each lab upgrades Study Buddy and replaces one hand-made piece with the AWS building block it imitates. Full step-by-step versions come next, in this order.

| Lab | We build | We replace | Key things we will do |
|---|---|---|---|
| **3: A real vector store** | Study Buddy v2 | The JSON file | Create an **S3 Vectors** (or Aurora pgvector) index with dimension 1024. Write a vector of the wrong size and read the error. Recreate the index at 256 and re-embed. Add metadata (`source`, `topic`) to every vector |
| **4: Bedrock Knowledge Base** | Study Buddy v3 | `ingest.ts` and `retrieve` | Upload our notes to S3 with `.metadata.json` sidecars. Create a KB, **Sync**, and query with `RetrieveCommand` and `RetrieveAndGenerateCommand` from TypeScript. Compare with our v1 answers |
| **5: Chunking bake-off** | Study Buddy v4 | Our two chunkers | Create three data sources: default, **hierarchical**, **semantic**. Test a PDF with a table against the default parser and **Bedrock Data Automation**. Re-run our 54 questions on each |
| **6: Precise lookups** | Study Buddy v5 | Nothing: it adds | **Hybrid** search for exact names (`StartIngestionJob`), **reranking** (retrieve 20, keep 5), **query decomposition** for two-part questions, a custom prompt template, a **guardrail** with contextual grounding |
| **7: It updates itself** | Study Buddy v6 | Manual re-ingest | Push a changed cheatsheet to S3 and let **EventBridge, Lambda and `StartIngestionJob`** refresh the KB. Try **direct ingestion** and check what happens to the bucket |
| **8: Measured** | Study Buddy v7 | `score.ts` | Run Bedrock **RAG evaluation** with our 54 flashcards as ground truth (retrieve-only, then retrieve-and-generate). Change one setting per run. Sabotage the system on purpose and diagnose it |
| **9: LangChain.js** | Study Buddy v8 | Our hand-written glue code (`rag.ts`, parts of `bedrock.ts`) | Rebuild the pipeline with `@langchain/aws` (`ChatBedrockConverse`, `BedrockEmbeddings`) and LangChain's text splitters. Swap our retriever for `AmazonKnowledgeBaseRetriever` pointed at the Lab 4 knowledge base. Run our 54 questions on both versions and compare results, code size, and how easy each is to debug |
| **10: Flows** | Study Buddy v9 | Our `if` statement and glue code | Build a **Bedrock Flow**: query a knowledge base backed by our website, check whether the result is good enough, answer with citations to our pages, otherwise answer from the web with source links. Invoke it from TypeScript and compare it with a code-only version |

###### Lab 9 in a bit more detail: LangChain.js

**Why add it:** frameworks are common in real projects, and the best way to judge one is to rebuild something we already understand. Study Buddy v1 is that something.

| Part | What we do |
|---|---|
| **9.1 Rebuild v1** | Install `@langchain/core` and `@langchain/aws`. Replace `bedrock.ts` with `ChatBedrockConverse` and `BedrockEmbeddings`, replace `chunk.ts` with a LangChain text splitter, and chain prompt, model and output parser |
| **9.2 Swap in the managed retriever** | Point `AmazonKnowledgeBaseRetriever` at the Lab 4 knowledge base, with the same filters and number of results we tested earlier |
| **9.3 Compare honestly** | Run the 54 questions through the hand-built, framework and managed versions. Record hit rate, lines of code, latency, and which one we could debug fastest when something broke |
| **9.4 Retrieval as a tool** | Give a model our retriever as a tool so it decides when to search. This becomes the quiz mode ("quiz me on chunking") |

**What we should come away knowing:** which parts a framework saves us from writing, which parts it hides (so debugging gets harder), and why the AWS-side concepts (chunking, metadata filters, hybrid search, grounding) stay the same whichever library we use. Version note: the LangChain packages change quickly, so check the current docs for exact class names and options when we do this lab.

###### Lab 10 in a bit more detail: our site first, the web as fallback

**The problem it solves:** answers from *our* material should win, and anything else should be clearly labeled as coming from the web, with links. Mixing the two silently is how wrong answers sound trustworthy.

```mermaid
graph TD
    IN["Flow input<br/>the question"] --> KB["Knowledge Base node<br/>retrieve only<br/>(site-backed KB)"]
    KB --> C{"Condition<br/>good enough?"}
    C -- "yes" --> P["Prompt node<br/>answer only from the chunks<br/>(with a guardrail)"]
    C -- "default" --> L["Lambda node<br/>Converse + Nova Web Grounding"]
    P --> I["Inline code node<br/>append our page URLs"]
    I --> O1["Output<br/>source: our site"]
    L --> O2["Output<br/>source: the web, with links"]
```

| Part | What we do |
|---|---|
| **10.1 A knowledge base over our website** | Add a **Web Crawler** data source (scope it to our domain), sync, and confirm `Retrieve` returns our page URLs as the source locations |
| **10.2 Build the flow** | In the console: input, **Knowledge Base node** (omit the model ID so it returns the retrieved results with their sources instead of generated text), **Condition node**, **Prompt node**, **Lambda node**, outputs. Start from the example flows in the AWS docs |
| **10.3 The web branch** | A Lambda calls the Converse API with the Nova **web grounding** system tool and returns the text plus the cited URLs |
| **10.4 Invoke it from TypeScript** | Use `InvokeFlowCommand` from `@aws-sdk/client-bedrock-agent-runtime` with a flow alias, and read the streamed output events |
| **10.5 Decide what "good enough" means** | Try three rules and score them on our 54 questions plus the out-of-scope ones: (a) top retrieval **score above a threshold**, (b) a Prompt node that asks the model "do these chunks answer the question, yes or no", (c) answer strictly from the chunks and branch if the model replies "not found" |
| **10.6 Compare with plain code** | Write the same logic in about 40 lines of TypeScript using our `retrieve()` from Lab 2. Which is easier to test, change and debug? |
| **10.7 Optional: let an agent decide** | Give an agent both the knowledge base and web search as tools and compare. The flow's path is fixed and predictable, and the agent's is flexible but less predictable |

**Things to know before we start**

- **Name:** Bedrock Flows was formerly called Prompt Flows, so older tutorials use the old name.
- **Citations don't flow through by magic.** A Prompt node returns plain text. We must carry the source URLs from the retrieval results ourselves (an inline code node is good for formatting them). Keep the KB node in retrieve-only mode for this reason.
- **No internet from inline code.** The inline code node runs in an isolated environment without internet access, and it is a preview feature, so the web call must go through a Lambda node.
- **Web grounding has strings attached.** When we checked, it was a Nova tool that cost extra, was documented for US regions, and required us to keep and display the citations. Check the current docs. A third-party search API called from a Lambda is the alternative.
- **Treat web content as untrusted.** Web text can contain instructions meant to hijack the model. Keep the two branches labeled and separate, and keep guardrails on the output.
- **Similarity scores are not probabilities.** A fixed threshold needs tuning on our own data, which is why 10.5 exists.

**Exam note:** Bedrock Flows shows up in AIP-C01 study guides next to Prompt Management, usually as a no-code, fixed-path workflow tool compared with Step Functions (deterministic workflows) and agents (dynamic tool choice). We have not confirmed the exact wording in the official exam guide.

**Optional finale:** turn Study Buddy into a **quiz generator** ("quiz me on chunking"): retrieval exposed as a **tool** through Converse function calling, so the model chooses what to look up.

---

## ✅ Progress

- [ ] **Lab 0:** setup, corpus and test set
- [ ] **Lab 1:** embeddings by hand
- [ ] **Lab 2:** Study Buddy v1
- [ ] Lab 3: a real vector store
- [ ] Lab 4: Bedrock Knowledge Base
- [ ] Lab 5: chunking bake-off
- [ ] Lab 6: hybrid, rerank, decomposition
- [ ] Lab 7: automatic refresh
- [ ] Lab 8: evaluation and troubleshooting
- [ ] Lab 9: Study Buddy with LangChain.js
- [ ] Lab 10: Flows with a web fallback

###### Journal template

```text
## Lab N: <name>   (date, time spent)
Prediction:
What actually happened:
Surprise / what I got wrong:
What I would explain differently now:
Cost noticed (if any):
```

###### 🧹 Cleanup

Labs 0 to 2 create **no billable cloud resources**: only local files and a few model calls. They do create an IAM policy and a user (or an SSO permission set), which cost nothing. When we are completely done, delete the user's **access key** first (`aws iam delete-access-key`), then the user and the policy, or remove the SSO assignment. From Lab 3 on, each lab ends with an explicit cleanup list (vector stores, knowledge bases, Lambda functions, EventBridge rules, S3 buckets). Delete things the same day.
