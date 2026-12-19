---
title: AWS Generative AI
linktitle: ✨ Generative AI
type: book
tags:
  - AWS
  - AI
date: "2026-10-08T00:00:00Z"
weight: 170
toc: true
draft: false
---

Generative new content

<!--more-->

## 🔎 Overview

**Generative AI** is AI that creates new content (text, code, images, audio, video) instead of only classifying or predicting from existing data. You give it a **prompt**, and it generates a response.
 
###### How it works, in short:
 
1. A **foundation model** (FM) is trained once on a very large amount of data. This is expensive and is done by the model provider, such as Amazon, Anthropic, Meta, or Mistral.
2. Training adjusts billions of numbers called **weights**. Those weights are where the model's general knowledge and skills are stored.
3. When you use the model (**inference**), the weights are frozen. The model reads your prompt as **tokens** (small chunks of text) and predicts the most likely next token, over and over, until the response is complete.
 
A **large language model (LLM)** is a foundation model specialized for text. Many modern models are **multimodal**, meaning they can also work with images, audio, or video.

---

## 🧱 AWS Generative AI Stack

The stack has three layers: 

| Layer | AWS offering | 
|---|---|
| **Applications** | Amazon Quick, Kiro (and legacy Q Developer) | 
| **Models and tooling** | Amazon Bedrock (FMs, Knowledge Bases, custom models, Guardrails) | 
| **Build-your-own** | Amazon SageMaker, plus AWS Trainium and Inferentia chips | 

![AWS generative AI stack](/images/uploads/AWS-GenerativeAI-stack.jpg)

{{< tabs name="AWS Generative AI Stack" >}}
{{% tab name="Applications" %}}
The top layer contains tools people use directly. 

- **Amazon Q** in `Amazon Connect` provides improved customer service in contact centers. This integration helps customer service agents deliver more effective support by detecting customer issues and delivering real-time, personalized responses. Agents provide better customer service through real-time conversations enhanced with relevant company content.
- **Amazon Q** in `Quick Sight` helps customers who are seeking data-driven insights to make better decisions faster. This integration accelerates decision-making by helping business analysts and business users create meaningful visualizations, build comprehensive dashboards, and develop engaging data stories.  
- **Amazon Q** in `AWS Supply Chain` enhances visibility across your customer's supply chain operations. This integration reduces the complexity of supply chain management by simplifying information access and system configuration. 

{{% callout note %}}

Connecting **Amazon Q** to your own data sources is one of its main features, and it works through connectors that index your content so Q can answer questions grounded in it. It ships with 40+ managed connectors, including S3, SharePoint, Salesforce, ServiceNow, Confluence, Jira, Slack, Google Drive, Gmail, Zendesk, Box, Dropbox, and relational databases.

{{% /callout %}}

- `Kiro` supports AI-assisted software development, including spec-driven workflows.  

{{% /tab %}}
{{% tab name="Models and tools" %}}

```Amazon Bedrock``` provides API access to foundation models and managed capabilities for building generative AI applications, including model evaluation, knowledge bases, and model customization. 

Bedrock supports 100+ foundation models from providers including Amazon, Anthropic, DeepSeek, Moonshot AI, MiniMax, OpenAI, and xAI. You can swap models through one API, with the same IAM, KMS, VPC endpoints, CloudWatch, and CloudTrail integration across all of them.

{{% callout note %}}

Normally, using Claude, Llama, and Mistral means three vendors, three SDKs, three API keys, and three billing setups. In Bedrock you call the same API (e.g., Converse or InvokeModel) and change only the model ID:

```python
import boto3
client = boto3.client("bedrock-runtime")

response = client.converse(
    modelId="anthropic.claude-sonnet-...",   # change this line to switch models
    messages=[{"role": "user", "content": [{"text": "Summarize this ticket..."}]}]
)
```
{{% /callout %}}


{{% /tab %}}
{{% tab name="Infrastructure" %}}

`Amazon SageMaker` provides managed infrastructure and tools for building, training, and deploying machine-learning models. AWS-designed **Trainium** and **Inferentia** accelerators and **GPUs** provide compute options for training and inference workloads.
{{% /tab %}}
{{< /tabs >}}

---

## 🖋️ Types of Foundation Models (FMs)
 
Think **input → output**.
 
| Type | In → Out | Used for | Examples |
|---|---|---|---|
| **Text-to-text (LLM)** | Text → Text | Chat, summarize, translate, code | Claude, Llama, Mistral, Amazon Nova |
| **Text-to-embeddings** | Text → Vector | Semantic search, RAG | Titan Text Embeddings, Cohere Embed |
| **Text-to-image** | Text → Image | Image creation/editing | Titan Image Generator, Nova Canvas |
| **Multimodal** | Multiple types in/out | Read charts, docs, photos | Claude, Nova Pro/Lite, Titan Multimodal Embeddings |
| **Text-to-video** | Text → Video | Video generation | Nova Reel |
 
> "Multimodal" describes the *range* of data types, while the others describe the *output*. They overlap: image + question in, text out is both multimodal and text-to-text.
 
---

## λ Amazon Bedrock: The Essentials
 
Fully managed, **serverless** access to foundation models from multiple providers through a **single API**. No servers to size or patch.
 
📎 [Amazon Bedrock](https://aws.amazon.com/bedrock/)
 
```mermaid
flowchart LR
    APP["Your app"] --> API["Bedrock API"]
    API --> M1["Anthropic Claude"]
    API --> M2["Meta Llama"]
    API --> M3["Amazon Nova / Titan"]
    API --> M4["Mistral, Cohere,<br/>Stability AI, others"]
    API -.-> F["Knowledge Bases · Agents · Guardrails"]
```
 
**Toolbox**
 
| Feature | What it does | Remember it as |
|---|---|---|
| **Model access** | Call many FMs through one API; swap models with minimal code change | "One API, many models" |
| **Knowledge Bases** | Managed RAG (chunk, embed, store, retrieve) | "Bring your docs" |
| **Agents** | Let a model plan steps and call your APIs/tools | "Do things, not just talk" |
| **Guardrails** | Filter harmful content, block topics, redact PII | "Safety rails" |
| **Model customization** | Fine-tuning and continued pre-training on supported models | "Adapt the model" |
| **Model evaluation** | Compare models on quality and other metrics | "Pick the best fit" |
 
**Pricing modes**
- **On-demand:** pay per token (input + output). Best for variable or spiky usage.
- **Batch:** discounted, for non-urgent bulk jobs.
- **Provisioned Throughput:** reserved capacity for steady, high-volume workloads. **Required to run a customized model.**
 
**Security basics:** encryption with KMS, private connectivity with VPC endpoints (PrivateLink), IAM-based access control. AWS states your prompts and outputs aren't used to train the base models.
 
---
 
## 🕸️ Amazon SageMaker: The Essentials
 
A full **ML platform** for the whole lifecycle: prepare data, build, train, tune, deploy, and monitor models. 
 
📎 [Amazon SageMaker](https://aws.amazon.com/sagemaker/)
 
```mermaid
flowchart LR
    P["Prepare data<br/>Data Wrangler, Ground Truth,<br/>Feature Store"] --> B["Build<br/>Studio, notebooks,<br/>JumpStart"] --> T["Train and tune<br/>Training jobs, tuning,<br/>HyperPod"] --> D["Deploy<br/>Endpoints, batch"] --> M["Monitor<br/>Model Monitor, Clarify"]
    PL["Pipelines + Model Registry (MLOps)"] -.-> T
    PL -.-> D
```
 
**Toolbox**
 
| Stage | Tool | What it does |
|---|---|---|
| Prepare | **Ground Truth** | Build **labeled** datasets (humans and/or ML-assisted) |
| Prepare | **Data Wrangler** | Clean and transform data |
| Prepare | **Feature Store** | Store and reuse ML features |
| Build | **Studio / notebooks** | IDE and notebooks for development |
| Build | **JumpStart** | Catalog of pretrained models to deploy or fine-tune |
| Build | **Canvas** | No-code ML for analysts |
| Train | **Training jobs + built-in algorithms** | XGBoost, Linear Learner, K-Means, PCA, Random Cut Forest, and more |
| Train | **Automatic model tuning** | Hyperparameter search |
| Train | **HyperPod** | Resilient clusters for large-scale training |
| Deploy | **Endpoints** | Real-time, serverless, and asynchronous inference |
| Deploy | **Batch transform** | Offline predictions on large datasets |
| Operate | **Pipelines, Model Registry** | MLOps: automate, version, approve |
| Operate | **Model Monitor, Clarify** | Detect drift; check bias and explainability |
 
- **What you control:** instance types, your own training code and containers, hyperparameters, endpoint scaling, VPC placement.
- **What AWS handles:** provisioning and tearing down clusters, host operations, patching, built-in tooling.
 
> **Exam shortcut:** 
> - *labeled data creation* → Ground Truth. 
> - *Pretrained model catalog* → JumpStart. 
> - *MLOps / model versioning* → Pipelines + Model Registry. 
> - *Bias or explainability* → Clarify.
 
---
 
## 🆚 Bedrock vs SageMaker
 
| | **Bedrock** | **SageMaker** |
|---|---|---|
| Focus | *Consume* foundation models | *Build and operate* ML models |
| Infrastructure | Serverless | You pick instances |
| Customization | Prompting, RAG, limited fine-tuning | Full training and fine-tuning control |
| Good for | Adding gen AI to an app fast | Custom models, traditional ML (fraud, forecasting) |
| Pricing | Per token / provisioned throughput | Per instance hour |
| Skills needed | Low | Higher |
 
> **They overlap a little** - SageMaker JumpStart offers pretrained models you can deploy or fine-tune, which is close to Bedrock territory.
> 
> Rule of thumb:
> **start with Bedrock**; move to SageMaker when you need a model Bedrock lacks, deeper customization, or control over hosting. Many teams use both.
 
## 🧩 Customize a Foundation Model

Two common approaches solve different problems. **RAG** retrieves external information at request time; **fine-tuning** updates a supported model using examples. They can also be combined.

{{< tabs name="RAG or Fine-tuning" >}}
{{% tab name="RAG" %}}
Retrieval-Augmented Generation (RAG) searches a data source at query time and adds relevant results to the model's prompt. The model's weights do not change. With Amazon Bedrock, Knowledge Bases can manage parts of the ingestion, retrieval, and response-grounding workflow.

RAG is useful when answers must draw on private or changing information. It can provide citations and support permission-aware retrieval when the data pipeline is configured for it; retrieval does not guarantee a correct answer, so evaluate sources, access controls, and generated responses.
{{% /tab %}}
{{% tab name="Fine-tuning" %}}
Fine-tuning trains a supported model with curated examples to improve behavior on a task, such as following a tone or output format. It changes model parameters, but it is not a dependable way to keep frequently changing facts current.

Amazon Bedrock supports model-specific customization methods, including supervised fine-tuning for supported models. Training format, availability, evaluation, deployment options, and cost depend on the selected model and Region; check its current documentation.
{{% /tab %}}
{{< /tabs >}}

| Question | RAG | Fine-tuning |
|---|---|---|
| Main goal | Give the model relevant external context for this request | Adapt supported model behavior using examples |
| Update knowledge | Update/re-index the data source; freshness depends on ingestion | New training or customization may be needed |
| Typical data | Documents or other searchable sources | Curated examples in the model's required format |
| Main risks | Retrieval misses, stale data, weak grounding, or access-control mistakes | Overfitting, poor examples, or behavior regressions |
| Choose when | The answer needs current or private source material | The model needs a repeatable style, format, or task behavior |

###### RAG Example: An HR Assistant

Say your company has a 200-page employee handbook, and an employee asks:

{{% callout question %}}
How many weeks of parental leave do I get if I’m based in Germany?
{{% /callout %}}

A base model like ```Claude``` or ```Nova``` has never seen your handbook. Without help, it will guess or give generic answers. 

With RAG:
1. **Retrieve:** the system searches the handbook and finds the 3 to 5 most relevant passages, for example the "Parental Leave: EMEA" section.
2. **Augment:** it builds a prompt like this:

{{< accordion "Example prompt and retrieved context" >}}
```text
Answer using the supplied context. If it does not contain the answer, say so.

Context:
[Passage 1] Parental leave (Germany): employees are entitled to ...
[Passage 2] Leave must be requested ...

Question: How many weeks of parental leave do I get if I am based in Germany?
```
{{< /accordion >}}

3. **Generate:** the model reads that prompt and writes a grounded answer, ideally citing the passage.

The model learned nothing permanent. The handbook text was handed to it for that one request, like giving a smart new hire the right page before asking them a question.

###### Fine-Tuning Example: Support Replies

Say your company wants an assistant that drafts customer-support replies. Every reply must:

- use your brand voice (warm, concise, no jargon),
- follow a fixed structure (greeting, resolution, next step, sign-off),
- return a JSON object that your ticketing system can parse.

You can try to get this from a general model with a long prompt full of rules and examples. That often works, but the prompt is long (costly on every call), and the model still drifts: sometimes it adds chatty preambles, breaks the JSON, or slips into a generic tone. Fine-tuning teaches the model the pattern so it follows it by default, even with a very short prompt.

{{< accordion "A model-specific fine-tuning workflow" >}}

1. Collect examples of ideal behavior.** You need many input/output pairs showing exactly what a great response looks like. Typically hundreds to a few thousand curated examples, reviewed for quality. Quality matters more than quantity.
2. Format examples using the selected model's required training schema. Some customization methods use JSONL, but the fields are model-specific.

    ```json
      [
        {
          "prompt": "Customer: My invoice shows two charges for March. Can you fix it?",
          "completion": {
            "greeting": "Hi Sam, thanks for flagging this.",
            "resolution": "We found the duplicate charge and refunded $49.",
            "next_step": "The refund appears in 3-5 business days.",
            "signoff": "Happy to help anytime, The Billing Team"
          }
        },
        {
          "prompt": "Customer: How do I reset my password?",
          "completion": {
            "greeting": "Hi there, happy to help.",
            "resolution": "Use the 'Forgot password' link on the sign-in page.",
            "next_step": "You'll get a reset email within a minute.",
            "signoff": "Cheers, The Support Team"
          }
        }
      ]
    ```

3. Keep evaluation examples separate from training data. Compare the customized model against the base model with a well-designed prompt.
4. Run a supported Bedrock model customization job. Training controls and supported methods vary by model.
5. Evaluate task quality, such as format validity, tone, and factual correctness, using held-out and real-world test cases.
6. Deploy using the option available for that model. Review current throughput requirements and pricing before estimating cost.

Fine-tuning can encourage a format or tone, but it does not guarantee valid JSON or correct answers. Validate outputs in the application.

{{< /accordion >}}

---

###### Embeddings & RAG

An **Embedding model** converts a piece of text into a list of numbers (a vector), typically hundreds or thousands of dimensions long. Texts with similar meaning get vectors that point in similar directions.

![Embeddings](/images/uploads/text-to-embeddings.png)

The hard part of RAG is the first step: how do you find the right passages among thousands? Keyword search fails when wording differs. The handbook might say "maternity and paternity entitlement" while the user wrote "parental leave." Vectors solve this by searching on **meaning**.

###### The full pipeline

```mermaid
flowchart LR
    D["Documents"] --> C["Chunk"] --> E1["Embed"] --> V[("Vector store")]
    Q["User question"] --> E2["Embed<br/>(same model!)"] --> S["Similarity search"]
    V --> S --> P["Top chunks + question"] --> L["LLM"] --> A["Grounded answer"]
```

**Indexing (done ahead of time):**

1. Split documents into chunks (say 300 to 500 words each).
2. Run each chunk through an embedding model to get its vector (on AWS: Titan or Nova embeddings, Cohere Embed).
3. Store the chunks and vectors in a **vector database** (OpenSearch Serverless, Aurora pgvector, and so on).

**Query time (on every question):**

1. Embed the user's question with the *same* embedding model.
2. Ask the vector database for the chunks whose vectors are closest to the question's vector (using a measure like cosine similarity). This is the "nearest neighbor" search.
3. Optionally **rerank** the top results with a model like Cohere Rerank for better precision.
4. Put the winning chunks in the prompt and send it to the LLM.

###### Why "hybrid" search?

Pure vector search can miss exact terms like product codes, error IDs, or names (for example, "policy HR-4471"). Keyword search (BM25) catches those. **Hybrid search** combines both scores, which usually beats either alone.

###### Summary

| Piece | Role |
|---|---|
| **Weights** | The model's frozen, trained knowledge. RAG leaves them untouched |
| **Embeddings / vectors** | Numeric fingerprints of meaning, used to *find* relevant text |
| **Vector database** | Fast "find the nearest meanings" lookup |
| **Prompt** | Where retrieved text is handed to the model so it can answer from it |

The LLM does the *writing*, and vectors do the *finding*. In Amazon Bedrock Knowledge Bases, all of this (chunking, embedding, storing, retrieving) is handled as a managed service.

**Other embedding uses:** recommendations, clustering, deduplication, classifier features, anomaly detection.
 
**AWS pieces:** 

- Knowledge Bases for Amazon Bedrock handles chunking, embedding, and storage (OpenSearch Serverless, Aurora pgvector, Pinecone, etc.). 

- `RetrieveAndGenerate` does retrieval + generation in one call; `Retrieve` returns just the chunks.
 
📎 [Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
 
---

###### What are "weights"?

A neural network is a huge set of numbers (billions of them) that determine how it turns input into output. These numbers are the **weights**, also called parameters.

- During **training**, the weights are adjusted over and over until the model gets good at predicting text. That's where its general knowledge and skills are stored.
- During **inference** (when you chat with it), the weights are **frozen**. They are only read, never changed.

So "the model's weights don't change" means that after your question, the model is exactly the same as before. It hasn't absorbed your handbook. It only used the text in its prompt (its context window) for that response.

**Fine-tuning** is the opposite: it runs more training on your data, which *does* change the weights, so the information or behavior gets baked into the model itself.

An analogy: weights are what the model has *studied*, and the prompt is the *open-book notes* on the desk during the exam. RAG hands it the right notes. Fine-tuning makes it study more.

---

## 🖥️ Compute for AI Workloads

The infrastructure layer supplies compute for machine-learning development and workloads. **SageMaker AI** offers managed tools and infrastructure; **Trainium**, **Inferentia**, and **GPUs** are hardware choices for supported training and inference workloads. Compare availability, performance, and cost for the specific model and workload.

###### Custom Silicon: Trainium & Inferentia
 
> **Trainium trains. Inferentia infers.**
 
| Chip | Purpose | Instances |
|---|---|---|
| **AWS Trainium** | Training | Trn1 / Trn2 |
| **AWS Inferentia** | Inference | Inf1 / Inf2 |
 
- ✅ **Full control** (regular EC2): choose instance, networking, scaling, containers, serving framework, and bring your own model.
- ⚠️ **Catch:** you use the **AWS Neuron SDK** (supports PyTorch and JAX). **CUDA code doesn't run here**, and not every model/operator is equally supported.
- Can also be used *through* SageMaker if you want managed training and endpoints.
 
<details>
<summary>🔧 What about SageMaker HyperPod?</summary>
 
A special case for large-scale training with persistent clusters and more direct node access. It's closer to the EC2 end of the spectrum, but it isn't the SageMaker default.
 
</details>

###### AI Services Quick-Match
 
| Need | Service | One-liner |
|---|---|---|
| Speech → text | **Transcribe** | Batch + streaming ASR, diarization, PII redaction |
| Text → speech | **Polly** | Text-to-speech |
| Translate text | **Translate** | Text → text across languages |
| Understand text | **Comprehend** | Sentiment, entities, key phrases |
| Analyze images/video | **Rekognition** | Faces, objects, moderation |
| Label training data | **SageMaker Ground Truth** | Human/ML-assisted labeling |
 
**Transcribe highlights:** custom vocabulary, vocabulary filtering, timestamps + confidence scores, and **Call Analytics** for contact centers.
 
**Common pipelines**
 
```mermaid
flowchart LR
    A["Audio"] --> T["Transcribe"]
    T --> C["Comprehend<br/>sentiment, entities"]
    T --> TR["Translate<br/>subtitles"]
    T --> B["Bedrock<br/>summary / Q&A"]
```

---

## 🔚 Summary

```mermaid
flowchart TD
    Start["What do you need?"] --> Q1{"Ready-made assistant<br/>over company data?"}
    Q1 -->|Yes| QB["Amazon Q Business / Quick"]
    Q1 -->|No| Q2{"Use a foundation model<br/>via API?"}
    Q2 -->|Yes| BR["Amazon Bedrock<br/>(+ Knowledge Bases for RAG)"]
    Q2 -->|No| Q3{"Custom model training<br/>or traditional ML?"}
    Q3 -->|Managed| SM["Amazon SageMaker"]
    Q3 -->|Full infra control| EC2["EC2 with Trainium / Inferentia"]
```
 
---
 
## 📖 Last-Minute Flashcards 
 
<details>
<summary>Is a model's knowledge updated by RAG?</summary>
No. RAG supplies context at inference time; weights stay unchanged.
</details>
 
<details>
<summary>Why is LLM pre-training "self-supervised"?</summary>
The training target (the next word) comes from the data itself, so no human labels are needed.
</details>
 
<details>
<summary>Can an embeddings model write answers?</summary>
No. It only outputs vectors, so pair it with an LLM for natural-language answers.
</details>
 
<details>
<summary>Which service gives the most infrastructure control?</summary>
EC2 (including Trainium/Inferentia instances). SageMaker is in the middle; Bedrock has the least.
</details>
 
<details>
<summary>Which chip is for training vs inference?</summary>
Trainium = training. Inferentia = inference.
</details>
 
<details>
<summary>What do you need to run a customized Bedrock model?</summary>
Provisioned Throughput.
</details>
 
<details>
<summary>Which SageMaker tool creates labeled datasets?</summary>
Ground Truth.
</details>