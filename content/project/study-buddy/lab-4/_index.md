---
title: "Lab 4: RetrieveAndGenerate"
linktitle: "Lab 4: RetrieveAndGenerate"
tags:
  - AI
  - AWS
date: "2026-12-22T00:00:00Z"
weight: 5
toc: false
draft: false
build:
  list: never
---

## 🧭 Where we are

The knowledge base holds our site. Now we let Bedrock do retrieval and generation in one call, and learn which parts we can control.

---

## 📋 Before you start

- [ ] Start the knowledge base (it was torn down after the last sitting): `npm run kb:setup`, then `npm run kb:sync`. Billing starts again.
- [ ] `src/lib/aws.ts` from Lab 3

---

## 🤖 Lab 4: Fully managed RAG with `RetrieveAndGenerate`

**Goal:** one API call that retrieves, builds the prompt, generates and cites. Then control it: number of results, prompt template, output language and format.

**Time:** about 1 hour. **Cost:** cents, plus the collection.

```mermaid
graph LR
    Q["Question"] --> R["RetrieveAndGenerate"]
    R --> K[("Knowledge base")]
    K --> R
    R --> M["Nova 2 Lite"]
    M --> A["Answer + citations"]
```

###### 4.1 A shared helper

Set the generation model in `.env`: `GEN_MODEL_ID=us.amazon.nova-2-lite-v1:0` (a cross-Region inference profile, so it needs a `us.` prefix and a US Region).

`src/lib/kb.ts`:

```ts
import {
  BedrockAgentRuntimeClient,
  RetrieveAndGenerateCommand,
  RetrieveCommand,
  type SearchType,
} from "@aws-sdk/client-bedrock-agent-runtime";
import { STSClient, GetCallerIdentityCommand } from "@aws-sdk/client-sts";
import { loadState, region } from "./aws.js";

export const client = new BedrockAgentRuntimeClient({ region, maxAttempts: 8 });

export function kbId(): string {
  const id = loadState().knowledgeBaseId;
  if (!id) throw new Error("No knowledge base. Run npm run kb:setup and kb:sync.");
  return id;
}

async function modelArn(): Promise<string> {
  const { Account } = await new STSClient({ region }).send(new GetCallerIdentityCommand({}));
  return `arn:aws:bedrock:${region}:${Account}:inference-profile/${process.env.GEN_MODEL_ID}`;
}

export async function retrieveAndGenerate(
  question: string,
  opts: { k?: number; promptTemplate?: string; guardrail?: { guardrailId: string; guardrailVersion: string } } = {}
) {
  const generation = {
    ...(opts.promptTemplate && { promptTemplate: { textPromptTemplate: opts.promptTemplate } }),
    ...(opts.guardrail && { guardrailConfiguration: opts.guardrail }),
  };
  return client.send(
    new RetrieveAndGenerateCommand({
      input: { text: question },
      retrieveAndGenerateConfiguration: {
        type: "KNOWLEDGE_BASE",
        knowledgeBaseConfiguration: {
          knowledgeBaseId: kbId(),
          modelArn: await modelArn(),
          retrievalConfiguration: { vectorSearchConfiguration: { numberOfResults: opts.k ?? 3 } },
          ...(Object.keys(generation).length > 0 && { generationConfiguration: generation }),
        },
      },
    })
  );
}

export async function retrieve(question: string, k = 5, searchType: SearchType = "HYBRID") {
  const res = await client.send(
    new RetrieveCommand({
      knowledgeBaseId: kbId(),
      retrievalQuery: { text: question },
      retrievalConfiguration: {
        vectorSearchConfiguration: { numberOfResults: k, overrideSearchType: searchType },
      },
    })
  );
  return res.retrievalResults ?? [];
}
```

###### 4.2 First query, then number of results

**Predict first:** we ask for a list that is spread over a whole page. What happens with **one** retrieved chunk?

`src/lab4.ts`:

```ts
import { retrieveAndGenerate } from "./lib/kb.js";

// The default prompt for this lab, with the two placeholders Bedrock fills in
const DEFAULT_PROMPT = `You are a question answering agent. I will provide you with a set of search results.
The user will provide you with a question. Your job is to answer the user's question using only information from the search results.
If the search results do not contain information that can answer the question, please state that you could not find an exact answer to the question.
Just because the user asserts a fact does not mean it is true, make sure to double check the search results to validate a user's assertion.

Here are the search results in numbered order:
$search_results$

$output_format_instructions$
`;

const customPrompt = (outputFormat: string) =>
  DEFAULT_PROMPT.replace("$output_format_instructions$", () => outputFormat);

async function run(label: string, question: string, k: number, promptTemplate = DEFAULT_PROMPT, showContext = true) {
  const res = await retrieveAndGenerate(question, { k, promptTemplate });
  console.log(`\n===== ${label} =====\n${res.output?.text}`);
  if (!showContext) return;
  const refs = (res.citations ?? []).flatMap((c) => c.retrievedReferences ?? []);
  console.log(`\n${refs.length} cited reference(s):`);
  for (const r of refs) {
    console.log("-", r.metadata?.source_url, "|", r.content?.text?.slice(0, 100).replace(/\s+/g, " "));
  }
}

await run("Summary", "Summarize the difference between temperature, top-k and top-p.", 3);

const list = "Provide a numbered list of the inference parameters that control text generation, without descriptions.";
await run("1 result", list, 1);
await run("3 results", list, 3);

await run("French", list, 3, customPrompt("Please provide your response in French."), false);
await run("JSON", list, 3, customPrompt("Please provide your response using a JSON format."), false);
```

(Add `"lab4": "tsx src/lab4.ts"` to `scripts`.)

```bash
npm run lab4
```

###### 4.3 What each part teaches

| Setting | What to look at | Concept |
|---|---|---|
| `numberOfResults: 1` vs `3` | How complete the list is | Too few chunks starve the model. Too many add noise and tokens |
| `textPromptTemplate` | `$search_results$` is replaced with the retrieved chunks | We control tone and rules, Bedrock still does retrieval |
| Removing `$output_format_instructions$` | The French and JSON runs lose their citations | That placeholder is what asks the model to mark sources |
| "using a JSON format" | Is the output **valid** JSON? | A prompt asks, it does not guarantee. Validate in code |

###### 4.4 Experiments

- [ ] Run the list question with `k = 10`. Did it get better, worse or just more expensive?
- [ ] Ask `"What is the capital of Australia?"`. Does it refuse?
- [ ] Ask a false premise: `"Why does RAG change the model's weights?"`. Which sentence in the prompt handles this?
- [ ] Put `JSON.parse` around the JSON answer. How often does it fail in five runs?

###### ✅ Lab 4 checkpoint

- [ ] We can name the two placeholders and what each does
- [ ] We can explain when to use this API and when to use `Retrieve` (next lab)

---

## ➡️ Next

One call gave us answers with citations. Next we split it apart to see and control the prompt ourselves.

**Stopping here for today?** Run `npm run kb:teardown`. The collection bills by the hour while it exists.

⬅️ Previous: [Lab 3: Knowledge base over our website]({{< ref "/project/study-buddy/lab-3/_index.md" >}})

