---
title: "Lab 1: Search by meaning"
linktitle: "Lab 1: Search by meaning"
tags:
  - AI
  - AWS
date: "2026-12-22T00:00:00Z"
weight: 2
toc: false
draft: false
build:
  list: never
---

## 🧭 Where we are

We have a project, a clean copy of our notes and a test set. No search yet. This lab shows how text becomes a vector, and why that lets us search by meaning.

---

## 📋 Before you start

- [ ] Lab 0 checkpoint passed: the smoke test calls Bedrock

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
- [ ] Write a question with an **exact identifier** from our notes (for example `StartIngestionJob`) and compare how vector and keyword scores handle it. Keep the result: it motivates hybrid search in Lab 5.

###### ✅ Lab 1 checkpoint

- [ ] We can explain, in two sentences, why sentence 1 is close to sentence 0 although they share almost no words
- [ ] We saw the `Dimension mismatch` error and can say where a real index raises it
- [ ] Journal entry: our predictions vs the results (where were we wrong?)

{{< accordion "Think about it: the dimension rule vs the model rule" >}}
**Dimension rule:** vectors of different lengths cannot be compared. The system stops us with an error, so it is a *loud* failure.

**Model rule:** two models can output the *same* length (Titan and Cohere both gave 1024), so nothing stops us. The numbers still mean different things, so results are wrong but look normal. It is a *quiet* failure, and it is why Study Buddy's index will record which model built it.
{{< /accordion >}}

---

## ➡️ Next

We can rank a few sentences by meaning. Next we scale that to our whole notes and add a model that writes the answer.

⬅️ Previous: [Lab 0: Setup, our notes and a test set]({{< ref "/project/study-buddy/lab-0/_index.md" >}})

➡️ Next: [Lab 2: RAG from scratch]({{< ref "/project/study-buddy/lab-2/_index.md" >}})
