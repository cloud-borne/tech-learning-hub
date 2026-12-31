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

## 🔢 Lab 1: Search by meaning, by hand 🖖

**Goal:** See👀 for ourselves what an embedding is, how similarity works, what changes with dimensions, and why the "same model and dimension" rules exist. No chunking, no knowledge bases yet; just eight sentences.

**Time:** about 60 minutes. **Cost:** a few cents at most.

**Why this matters for Study Buddy:** We will rely on "find the right paragraph even when we don't remember the words". Before building on it, we should know when it works, when it does not, and why.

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

**Before running anything** - Let's think🤔

1. Which sentence is the nearest neighbor of sentence 0? Of sentence 3?
2. Which sentence will be the *least* similar to all the others?
3. For the query "make the answers more random", will a keyword match and a meaning match rank the sentences the same way?

###### 1.3 The experiment

`src/lab1.ts`:

```ts
import { embed, embedCohere } from "./lib/bedrock.js";
import { cosine, norm } from "./lib/math.js";

const sampleSentences = [
  "Temperature controls how random the model's output is.", // 0
  "Make the answers more creative by raising the sampling randomness.", // 1
  "Top-p keeps the smallest set of tokens whose probabilities add up to p.", // 2
  "RAG retrieves passages and adds them to the prompt.", // 3
  "The model looks up relevant documents before it answers.", // 4
  "Fine-tuning changes the model's weights using examples.", // 5
  "Trainium is an AWS chip for training models.", // 6
  "My cat sleeps on the sofa all afternoon.", // 7
];

/**
 * Finds the highest-cosine-similarity sentence for every vector.
 * Each vector is compared with every other vector, never with itself.
 */
const findNearestNeighbors = (vectors: number[][]) =>
  vectors.map((sourceVector, sourceIndex) =>
    vectors
      .map((candidateVector, candidateIndex) => ({
        index: candidateIndex,
        score: cosine(sourceVector, candidateVector)
      }))
      .filter((candidate) => candidate.index !== sourceIndex)
      .sort((left, right) => right.score - left.score)[0]
  );

// 1.1 What does a vector look like?
// Generate one numeric embedding for each sentence using 1024 dimensions.
// With Titan's normalize option enabled, each vector should already have a unit length.
const titanVectors1024 = await Promise.all(
  sampleSentences.map((sentence) => embed(sentence, 1024))
);
console.log(
  "length:",
  titanVectors1024[0].length,
  "| first 5 numbers:",
  titanVectors1024[0].slice(0, 5).map((number) => +number.toFixed(4))
);
console.log(
  "norm:",
  norm(titanVectors1024[0]).toFixed(4),
  "(normalize: true)"
);

// 1.2 Similarity matrix and nearest neighbours
// Cosine similarity measures the angle between vectors: values near 1 are similar,
// while values near 0 are unrelated.
console.table(
  titanVectors1024.map((sourceVector) =>
    Object.fromEntries(
      titanVectors1024.map((candidateVector, candidateIndex) => [
        candidateIndex,
        +cosine(sourceVector, candidateVector).toFixed(2),
      ])
    )
  )
);

findNearestNeighbors(titanVectors1024).forEach(
  (nearestNeighbor, sourceIndex) =>
    console.log(
      `${sourceIndex} -> ${nearestNeighbor.index} (${nearestNeighbor.score.toFixed(2)})  ${sampleSentences[sourceIndex].slice(0, 45)}`
    )
);

// 1.3 Dimensions: do 256 numbers find the same neighbours?
// Re-embed the same sentences at a lower dimension and compare nearest neighbors.
const titanVectors256 = await Promise.all(
  sampleSentences.map((sentence) => embed(sentence, 256))
);
const neighborsAt1024Dimensions = findNearestNeighbors(titanVectors1024).map(
  (nearestNeighbor) => nearestNeighbor.index
);
const neighborsAt256Dimensions = findNearestNeighbors(titanVectors256).map(
  (nearestNeighbor) => nearestNeighbor.index
);
const matchingNeighborCount = neighborsAt1024Dimensions.filter(
  (neighborAt1024, sentenceIndex) =>
    neighborAt1024 === neighborsAt256Dimensions[sentenceIndex]
).length;

console.log(
  "same nearest neighbour at 256 dims:",
  matchingNeighborCount,
  "of",
  sampleSentences.length
);
console.log(
  "bytes per vector (float32): 1024 dims =",
  1024 * 4,
  "| 256 dims =",
  256 * 4
);

// 1.4 Meaning vs keywords
// Keyword matching uses only words of at least four letters. It provides a simple
// lexical baseline for comparison with semantic similarity from embeddings.
const extractKeywords = (text: string) =>
  new Set(text.toLowerCase().match(/[a-z]{4,}/g) ?? []);
const countSharedKeywords = (leftText: string, rightText: string) =>
  [...extractKeywords(leftText)].filter((word) =>
    extractKeywords(rightText).has(word)
  ).length;

const searchQuery = "make the answers more random";
const queryVector1024 = await embed(searchQuery, 1024);
const rankedSentences = sampleSentences
  .map((sentence, sentenceIndex) => ({
    index: sentenceIndex,
    vector: +cosine(
      queryVector1024,
      titanVectors1024[sentenceIndex]
    ).toFixed(2),
    keyword: countSharedKeywords(searchQuery, sentence),
  }))
  .sort((left, right) => right.vector - left.vector);

console.log(`\nQuery: "${searchQuery}"`);
console.table(rankedSentences);

// 1.5 The dimension rule: a 256-number query against 1024-number documents
// Cosine similarity requires vectors with the same dimensions, so this should fail.
try {
  const queryVector256 = await embed(searchQuery, 256);
  cosine(queryVector256, titanVectors1024[0]);
} catch (error: unknown) {
  const errorMessage =
    error instanceof Error ? error.message : String(error);
  console.log("\nExpected error:", errorMessage);
}

// 1.6 STRETCH: the quiet failure. Cohere Embed v3 also returns 1024 numbers.
// Matching dimensions alone does not mean vectors share an embedding space.
// Titan and Cohere vectors may both contain 1024 numbers but are trained differently.
if (process.argv.includes("--cohere")) {
  const cohereVectors1024 = await Promise.all(
    sampleSentences.map((sentence) => embedCohere(sentence))
  );

  console.log(
    "Cohere length:",
    cohereVectors1024[0].length,
    "(same size as Titan, different space)"
  );
  console.log(
    "Titan vs Titan, same sentence:",
    cosine(titanVectors1024[0], titanVectors1024[0]).toFixed(2)
  );
  console.log(
    "Titan vs Cohere, same sentence:",
    cosine(titanVectors1024[0], cohereVectors1024[0]).toFixed(2)
  );

  // Keep sentence 0 from Titan and use Cohere vectors for the remaining documents
  // to demonstrate that mixing embedding spaces can produce misleading results.
  const mixedEmbeddingVectors = titanVectors1024.map(
    (titanVector, sentenceIndex) =>
      sentenceIndex === 0 ? titanVector : cohereVectors1024[sentenceIndex]
  );
  const mixedNeighbors = findNearestNeighbors(mixedEmbeddingVectors);

  console.log(
    "neighbour of sentence 0 when documents come from the other model:",
    mixedNeighbors[0].index,
    "(expected 1)"
  );
}
```

```bash
npm run lab1
```
or to run with `cohere` model:

```bash
npm run lab1 -- --cohere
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

{{< accordion "Think about it: the dimension rule vs the model rule" >}}
**Dimension rule:** vectors of different lengths cannot be compared. The system stops us with an error, so it is a *loud* failure.

**Model rule:** two models can output the *same* length (Titan and Cohere both gave 1024), so nothing stops us. The numbers still mean different things, so results are wrong but look normal. It is a *quiet* failure, and it is why Study Buddy's index will record which model built it.
{{< /accordion >}}

---

## ➡️ Next

We can rank a few sentences by meaning. Next we scale that to our whole notes and add a model that writes the answer.

⬅️ Previous: [Lab 0: Setup, our notes and a test set]({{< ref "/project/study-buddy/lab-0/_index.md" >}})

➡️ Next: [Lab 2: RAG from scratch]({{< ref "/project/study-buddy/lab-2/_index.md" >}})
