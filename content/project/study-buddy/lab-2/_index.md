---
title: "Lab 2: RAG from scratch"
linktitle: "Lab 2: RAG from scratch"
tags:
  - AI
  - AWS
date: "2026-12-22T00:00:00Z"
weight: 3
toc: false
draft: false
build:
  list: never
---

## 🧭 Where we are

We can compare texts by meaning. Now we will build the whole RAG pipeline ourselves: chunk, embed, store, retrieve, generate. No managed services, so nothing is hidden.

---

## 📋 Before you start

- [ ] `src/lib/bedrock.ts` and `src/lib/math.ts` from Labs 0 and 1
- [ ] The corpus and `data/golden.json` from Lab 0

---

## 🏗️ Lab 2: Study Buddy v1, RAG from scratch

**Goal:** a command-line assistant that answers from our cheatsheets with citations and refuses what the notes do not cover. We build **every stage ourselves** so that the managed service in Lab 3 will not feel like magic🪄.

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
| `create-index.ts` | **Setup:** create the index with the right model and dimension | Vector index and knowledge base (Lab 3) |
| `corpus.ts` | Clean the input | The **parser** |
| `chunk.ts` | Split into passages | The **chunking strategy** |
| `ingest.ts` | Embed and **write** into the existing index | A **Sync** (`StartIngestionJob`) |
| `rag.ts` `retrieve` | Embed the question and find the nearest chunks | The **`Retrieve`** API |
| `rag.ts` `buildPrompt` and `answer` | Augment and generate | **`RetrieveAndGenerate`** and the prompt template |
| `eval.ts` | Measure | **RAG evaluation** (Labs 7 and 12) |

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

The index file records which **model** and **dimension** it was built for. It is empty, and nothing has been embedded yet.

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

The pipeline worked end to end for me, but I got three "I don't know" answers meaning **three different things**.

| Question | Top score | My reading |
|---|---|---|
| Capital of Australia | 0.105 | ✅ Correct refusal. Nothing relevant exists |
| Wrong vector size | 0.384 | Right section found, but the model says the *consequence* isn't stated. Possibly too strict |
| Less random answers | 0.294 | ❌ Likely a **retrieval miss**. `prompts.md` has a Temperature section, and nothing from it appears |

- The "Sources" list only shows what was retrieved, even when the answer doesn't use it.
- For the second question, let's find out **where the right chunk ranked** before changing anything. Save this as `src/rank.ts`:

```ts
import { retrieve } from "./lib/rag.js";

const [question, word] = process.argv.slice(2);
const all = await retrieve("heading", question, 10_000); // every chunk, ranked

all.forEach((h, i) => {
  const label = `${h.chunk.source} > ${h.chunk.section}`;
  if (i < 5 || label.toLowerCase().includes(word.toLowerCase())) {
    console.log(i + 1, h.score.toFixed(3), label);
  }
});
```

```bash
npx tsx src/rank.ts "How can I make the model's answers less random?" temperature
```

My response: 

```text
  1 0.294 generativeai.md > 🧩 Customize a Foundation Model
  2 0.291 finetuning.md > (intro)
  3 0.286 rag.md > (intro)
  4 0.284 finetuning.md > 2. Types of customization
  5 0.275 finetuning.md > 2. Types of customization
  15 0.233 prompts.md > 🌡️ Temperature
```

The problem was **vocabulary**: our question said "less random", but the text section didn't.
What I did - added a plain sentence such as "Lower the temperature to make answers less random" to that section of our corpus copy in `prompt.md`, re-ingest, and run rank.ts again.

```bash
npm run ingest -- heading
npx tsx src/rank.ts "How can I make the model's answers less random?" temperature
```

Now I got this:

```text
1 0.302 prompts.md > 🌡️ Temperature
2 0.294 generativeai.md > 🧩 Customize a Foundation Model
3 0.291 finetuning.md > (intro)
4 0.286 rag.md > (intro)
5 0.284 finetuning.md > 2. Types of customization
```

When I reran the ask I got a *grounded* answer back:

```text
npm run ask -- "How can I make the model's answers less random?"

study-buddy@1.0.0 ask
tsx src/ask.ts How can I make the model's answers less random?

To make the model's answers less random, you can lower the temperature setting. According to the context, lowering the temperature makes the answers more deterministic and focused [1]. Here’s how you can adjust it:

Setting 0: Always pick the top token (greedy), which is deterministic.
Setting 0.1 – 0.3: Very focused and precise.

Lowering the temperature to these ranges will make the model's responses less random and more focused on the most likely next token.

Source: [1]

Sources:
[1] prompts.md > 🌡️ Temperature  (score 0.302)
[2] generativeai.md > 🧩 Customize a Foundation Model  (score 0.294)
[3] finetuning.md > (intro)  (score 0.291)
[4] rag.md > (intro)  (score 0.286)
[5] finetuning.md > 2. Types of customization  (score 0.284)
```

We did a full <u>debugging</u> loop:

```text
bad answer ─► check retrieval ─► rank 15 ─► fix the content ─► re-ingest ─► rank 1 ─► good answer
```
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

```text
ask:   your question ──────────────► embed ► search index ► model ► answer

eval:  golden question ────────────► embed ► search index ► retrieved chunks
       golden answer ──────────────────────────────────────► compared with them
```

{{% callout warning %}}
**Know the limits of this metric.** It only checks whether the *words* of the reference answer appear in the retrieved text. A correct retrieval can score low when the reference answer is phrased differently, and a wrong chunk can score high by luck. Use it to **compare runs against each other**, never as an absolute grade. Lab 7 replaces it with an LLM judge, and Lab 12 with Bedrock's RAG evaluation (context relevance, coverage, faithfulness).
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
2. Small chunks (400) vs big chunks (1600): which finds the right passage more often? Which gives the model more context? (This is the trade-off hierarchical chunking tries to beat in Lab 9.)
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
- There is **no metadata** (page, topic, difficulty) to filter on (**Labs 3 and 10**).
- Exact names such as `StartIngestionJob` can be missed by pure vector search (**Lab 5**, hybrid search).
- Updating a page means re-embedding everything by hand (**Labs 3 and 11**).
- The only quality signal is a crude word-match (**Lab 7**).
{{< /accordion >}}

---

## ➡️ Next

Study Buddy v1 works from a local JSON file. Next we hand chunking, embedding and storage to a Bedrock Knowledge Base, fed from our website.

⬅️ Previous: [Lab 1: Search by meaning]({{< ref "/project/study-buddy/lab-1/_index.md" >}})

➡️ Next: [Lab 3: Knowledge base over our website]({{< ref "/project/study-buddy/lab-3/_index.md" >}})
