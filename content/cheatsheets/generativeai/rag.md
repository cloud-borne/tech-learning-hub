---
title: Retrieval Augmented Generation
linktitle: 📖 RAG
type: book
date: "2026-12-09T00:00:00+01:00"
tags:
  - AI
# Prev/next pager order (if `docs_section_pager` enabled in `params.toml`)
weight: 40
---


Give the model an open book, not a new brain
 
<!--more-->
## 🔍 Overview
 
**Retrieval-Augmented Generation (RAG)** means that, at question time, your application **searches your own data**, puts the best passages into the prompt, and lets the model write an answer **grounded in those passages**. The model's weights never change.
 
![Closed-book LLM versus open-book RAG](/images/uploads/rag-open-book.svg)
 
> - 📕 **Without RAG** is a closed-book exam. The model answers from whatever it memorized in training.
> - 📖 **With RAG** is an open-book exam. The model gets the right pages for *this* question, then writes the answer.
 
---
 
## 🧠 Why RAG
 
A foundation model is trained once, then its weights are **frozen**. That causes five practical problems:
 
| Problem | Example | What RAG does |
|---|---|---|
| **Knowledge cutoff** | The model has never seen last week's policy change | Retrieves today's document |
| **No private data** | The model has never read your 200-page handbook | Retrieves the relevant page |
| **Hallucination** | A confident but invented parental-leave number | Gives the model facts to quote |
| **No sources** | You cannot check where an answer came from | Returns citations to the chunks used |
| **No per-user access** | Everyone should not see every document | Filters retrieval by metadata or identity |
 
###### The three steps
 
<div class="flashcard-container">
 
{{< flashcard front="**Retrieve** 🔎" >}}
Find the few passages most relevant to the question in your knowledge base.
{{< /flashcard >}}
 
{{< flashcard front="**Augment** ➕" >}}
Put the question and the retrieved passages together in one prompt, with an instruction to answer only from them.
{{< /flashcard >}}
 
{{< flashcard front="**Generate** ✍️" >}}
The model writes the answer from that prompt, ideally with citations.
{{< /flashcard >}}
 
</div>
 
Example, using the HR handbook:
 
{{% callout question %}}
How many weeks of parental leave do I get if I'm based in Germany?
{{% /callout %}}
 
```text
Answer using only the context. If it does not contain the answer, say you don't know.
 
<context>
[1] Parental leave (Germany): employees are entitled to ...
[2] Leave must be requested at least ...
</context>
 
Question: How many weeks of parental leave do I get if I'm based in Germany?
```
 
###### Prompting, RAG or fine-tuning?
 
| Need | Reach for | Why |
|---|---|---|
| Better wording, tone, structure, a few examples | **Prompting** | Cheapest, instant, no data pipeline |
| Answers from private or changing facts | **RAG** | Update the data, not the model |
| A repeatable style, format or task behavior | **Fine-tuning** | Changes behavior, not fresh facts |
| A small, stable document set that fits the context window | **Just put it in the prompt** | Add prompt caching to cut repeat cost |
| Both facts and behavior | **RAG + fine-tuning** | They combine well |
 
{{% callout warning %}}
**RAG is not magic.** It retrieves a few passages, so it struggles with questions that need the *whole* corpus ("summarize every contract") or heavy reasoning across many documents. Bad retrieval gives bad answers however good the model is.
{{% /callout %}}
 
---
 
## 🔢 Embeddings and vector search
 
An **embedding model** turns a piece of text into a list of numbers (a **vector**). Texts with similar *meaning* get vectors that point in similar directions, even when the words differ.
 
![Embedding space with query and nearest chunks](/images/uploads/rag-embedding-space.svg)
 
Keyword search fails when wording differs. The handbook says "maternity and paternity entitlement", the user types "parental leave". Vectors search on **meaning**.
 
###### How similarity is measured
 
| Measure | Idea | Notes |
|---|---|---|
| **Cosine similarity** | The angle between two vectors | The usual choice for text |
| **Dot product** | Angle and length together | Same ranking as cosine when vectors are normalized |
| **Euclidean (L2) distance** | Straight-line distance | Smaller is closer |
 
{{< accordion "Cosine similarity in one line" >}}
```text
cosine(a, b) = (a · b) / (|a| × |b|)
```
 
The result runs from -1 to 1. Closer to 1 means "pointing the same way", so more similar in meaning. If every vector is **normalized** to length 1, dot product and cosine give the same ranking, which is why Titan Text Embeddings V2 offers a `normalize` option.
{{< /accordion >}}
 
###### Embedding models on Bedrock
 
| Model | Output | Good for |
|---|---|---|
| **Amazon Titan Text Embeddings V2** | 1024 (default), 512 or 256 dimensions, up to 8,192 input tokens | General text RAG |
| **Amazon Titan Text Embeddings G1** | Older generation, larger default vector | Existing knowledge bases |
| **Amazon Titan Multimodal Embeddings G1** | Text and image in one space | Image plus text search |
| **Cohere Embed** | Text embeddings, multilingual variants | Multilingual or domain-tuned search |
| **Amazon Nova Multimodal Embeddings** | Text, image, audio and video in one space | Multimodal knowledge bases |
 
- **Dimensions are a storage trade-off.** At float32, one 1024-dimension vector is about 4 KB, so 1 million chunks is about 4 GB before index overhead. A 256-dimension vector cuts that by 75%. AWS reports Titan V2 keeps roughly 99% of accuracy at 512 dimensions and roughly 97% at 256.
- **Binary vectors** use 1 bit per dimension instead of 32. They are cheaper to store but less precise, and they need an embedding model *and* a vector store that support them (OpenSearch Serverless and OpenSearch managed clusters).
- **Normalizing** vectors is a good default for RAG.
 
{{% callout warning %}}
**Three rules you cannot break:**
 
1. Embed the **query** with the **same model** (and dimensions) that embedded the documents.
2. The vector index dimension must match the model's output size.
3. Changing the embedding model means **re-embedding everything** into a new index.
{{% /callout %}}
 
> An embedding model only outputs vectors. It does not write answers. Pair it with an LLM. Temperature and top-p do not apply to it.
 
---
 
## 🏗️ The two pipelines
 

Every RAG system has **one setup step** and **two pipelines**. The two pipelines meet in a vector store, and that store must exist *before* either pipeline runs.
 
###### Step 0: Setup (once, before any document is processed)
 
```mermaid
graph LR
    A["Choose embedding model<br/>and dimension"] --> B["Create vector store<br/>and index"]
    B --> C["Index dimension =<br/>model output size"]
    C --> D["Point the pipelines<br/>at that index"]
```
 
- The **index** is the search structure inside the vector store. It needs the vector length up front, so it is created **before** the first chunk is embedded.
- **Who creates it:** Bedrock does, if you use *quick create* or a Managed Knowledge Base. **You** do, if you bring your own store (OpenSearch, Aurora pgvector) or build a DIY pipeline.
- Change the model or dimension later and you need a **new index** and a full re-embed.
 
###### Pipeline 1: ingestion (offline, ahead of time and whenever data changes)
 
Ingestion **fills** an index that already exists. It never creates it.
 
```mermaid
graph LR
    A["Source files<br/>S3, wikis, web"] --> B["Parse<br/>extract text, tables"]
    B --> C["Chunk<br/>split into passages"]
    C --> D["Embed<br/>text to vector"]
    D -- "write" --> E["Existing index<br/>vectors + text + metadata"]
```
 
###### Pipeline 2: query (online, every question)
 
```mermaid
graph LR
    Q["User question"] --> R["Rewrite or<br/>decompose"]
    R --> E["Embed<br/>same model"]
    E --> S["Search + filter<br/>the same index"]
    S --> K["Rerank<br/>keep best N"]
    K --> P["Augment<br/>build the prompt"]
    P --> L["LLM generates"]
    L --> A["Answer + citations"]
```
 
| | Setup | Ingestion | Query |
|---|---|---|---|
| **When** | Once, before anything else | Ahead of time, and again when data changes | On every question |
| **What happens to the index** | **Created** with the right dimension | **Written to** | **Searched** |
| **Who runs it** | You, or Bedrock (quick create, managed KB) | The ingestion job (Sync) or your own code | Your application |
| **Cost driver** | Mostly none | Parsing, embedding tokens | Query embedding, search, LLM input and output tokens |
| **Typical bugs** | Dimension mismatch, wrong store settings | Bad parsing, wrong chunk size, stale data | Wrong filters, weak ranking, bad prompt |
| **You tune** | Model, dimension, store type | Parser, chunking, metadata | Search type, K, filters, reranker, prompt |
 
{{% callout note %}}
**Why quick create feels like ingestion makes the index:** one wizard creates the store and index, and later you press **Sync**. Setup still came first, just automatically.
{{% /callout %}}
 
> 💡 If ingestion succeeds but answers are poor, **inspect parsing and chunk quality before changing the generation model**.
  
---
 
## ✂️ Parsing and chunking
 
Retrieval quality is built from small choices that multiply. **Weak parsing or weak chunking can ruin retrieval before any model is involved.**
 
###### 1. Parsing: turn files into clean text
 
| Parser | Handles | Cost | Pick it when |
|---|---|---|---|
| **Bedrock default parser** | Text from `.txt`, `.md`, `.html`, `.doc/.docx`, `.xls/.xlsx`, `.pdf` | No usage charge | Plain text documents |
| **Bedrock Data Automation (BDA)** | Figures, charts, tables, images in PDFs, plus `.jpeg` and `.png` | Per page or image | Visual or table-heavy documents, no prompt tuning |
| **Foundation model parser** | Same multimodal content | Input and output tokens | You want to **customize the extraction prompt** |
 
- BDA and foundation-model parsers can store extracted figures and tables as files in an S3 location you specify, so they can come back in responses.
- If you pick BDA or a foundation-model parser, it is used for **all** `.pdf` files in the data source, even text-only ones, and you pay for it.
- With a foundation-model parser the total file size across files must stay under 100 GB.
 
###### 2. Chunking: split text into passages
 
Small chunks match a question precisely but lack context. Big chunks carry context but blur the match. Every strategy balances the two.
 
![Fixed-size, semantic and hierarchical chunking](/images/uploads/rag-chunking.svg)
 
{{< tabs name="Chunking strategies" >}}
{{% tab name="Default and fixed-size" %}}
**Default:** about **300 tokens** per chunk, always keeping whole sentences.
 
**Fixed-size:** you set the **maximum tokens per chunk** and an **overlap percentage**, so a sentence cut at a boundary still appears whole in the next chunk.
 
- ✅ Predictable, cheap, fast
- ⚠️ Can split a topic in the middle
- **Fits:** uniform text such as FAQs, short articles
{{% /tab %}}
{{% tab name="Hierarchical" %}}
Two levels: **parent** chunks (big) and **child** chunks (small). You set a maximum token size for each and an **overlap in tokens**.
 
- The search runs on the small **child** chunks, which match precisely.
- Before the prompt is built, each child is **replaced by its parent**, so the model gets broad context.
- Several children with the same parent collapse into one parent, so you can get **fewer results than `numberOfResults`**. That number counts child chunks.
- ⚠️ Not recommended with **S3 Vectors** because of metadata size limits (large token totals hit them).
- **Fits:** manuals, policies, long support articles
{{% /tab %}}
{{% tab name="Semantic" %}}
Splits where the **meaning changes**, by comparing the similarity of neighboring sentences.
 
| Setting | What it does |
|---|---|
| **Maximum tokens** | Upper size of a chunk, honoring sentence boundaries |
| **Buffer size** | How many neighboring sentences are embedded together to judge a boundary (1 means previous, current and next) |
| **Breakpoint percentile threshold** | Higher means sentences must differ more to split, so fewer and larger chunks |
 
- ✅ Keeps related ideas together
- ⚠️ Slower, and it **costs extra** because a foundation model is used
- **Fits:** rich prose with topic transitions
{{% /tab %}}
{{% tab name="None and custom" %}}
**No chunking:** each file is one chunk. Pre-split your files yourself. You lose page numbers in citations and the page-number metadata filter.
 
**Custom transformation with Lambda:** run your own code inside the ingestion job to chunk by headings, split tables row by row, clean text or add metadata. It exchanges data with an intermediate S3 bucket. Pair it with "no chunking" for full control (check the current docs for the exact hooks).
 
- **Fits:** structured content, legal clauses, code, special formats
{{% /tab %}}
{{< /tabs >}}
 
{{% callout note %}}
**Tables and figures:** for content parsed as markdown (BDA or a foundation-model parser, or converted HTML), a matching chunk can be swapped for the **whole page or whole table** (up to 10,000 characters). This helps the model, but results can then be fewer and larger than expected. Choose *no chunking* plus a Lambda if you need row-level chunks.
{{% /callout %}}
 
###### Choosing a strategy
 
| Your content | Start with |
|---|---|
| Short, uniform documents | Default or fixed-size |
| Long structured manuals or policies | Hierarchical |
| Narrative text with topic shifts | Semantic |
| Tables, forms, code, special formats | None + custom Lambda |
| Charts and tables inside PDFs | BDA or foundation-model parser first, then a chunking strategy |
 
{{% callout warning %}}
Chunk sizes you see in blog posts are **starting points**. Pick two or three candidates, run the same labeled questions through each, and compare retrieval metrics (see the evaluation section). Do not guess.
{{% /callout %}}
 
---
 
## 🗃️ Vector stores and metadata
 
A **vector store** keeps each chunk's text, its vector, and its metadata, and finds the nearest vectors fast.
 
###### Stores supported by Bedrock Knowledge Bases
 
| Store | Pick it when | Worth knowing |
|---|---|---|
| **Amazon OpenSearch Serverless** | Production RAG, hybrid search, binary vectors; the common quick-create default | Metadata filtering needs a **`faiss`** engine index (`nmslib` does not work) |
| **Amazon OpenSearch Service (managed clusters)** | You want cluster-level control or already run OpenSearch | Also supports binary vectors |
| **Amazon Aurora PostgreSQL (pgvector)** | You already live on Postgres and want SQL and vectors together | Good for relational data next to embeddings |
| **Amazon S3 Vectors** | A large vector collection with lower query rates, cost-sensitive | Avoid hierarchical chunking; no `startsWith` or `stringContains` filters |
| **Amazon Neptune Analytics** | Answers depend on **relationships** across entities | Enables **GraphRAG**: graph plus vectors |
| **Pinecone**, **Redis Enterprise Cloud**, **MongoDB Atlas** | You already use them | Third-party, you manage them |
 
{{% callout note %}}
**Hybrid search** inside Bedrock Knowledge Bases works with Amazon RDS (Aurora), OpenSearch Serverless and MongoDB stores that have a filterable text field. On other stores the query uses semantic search.
{{% /callout %}}
 
```mermaid
graph TD
    Start["Which vector store?"] --> Q0{"Want zero infrastructure?"}
    Q0 -- Yes --> MKB["Managed Knowledge Base"]
    Q0 -- No --> Q1{"Answers depend on<br/>relationships?"}
    Q1 -- Yes --> NEP["Neptune Analytics<br/>GraphRAG"]
    Q1 -- No --> Q2{"Already on Postgres?"}
    Q2 -- Yes --> AUR["Aurora pgvector"]
    Q2 -- No --> Q3{"Cheapest storage,<br/>modest query rate?"}
    Q3 -- Yes --> S3V["S3 Vectors"]
    Q3 -- No --> OS["OpenSearch<br/>hybrid, binary, scale"]
```
 
###### Metadata: the secret to precise retrieval
 
**Metadata** is information about a chunk (department, region, year, author, document type) stored next to its vector. It lets you **filter before or during the search**, so the right documents compete for the top spots.
 
For an S3 data source, add a **sidecar file** named `<file>.<ext>.metadata.json` next to each document:
 
```json
// handbook-de.pdf.metadata.json
{
  "metadataAttributes": {
    "department": "HR",
    "region": "EMEA",
    "year": 2026,
    "tags": ["policy", "leave"]
  }
}
```
 
| Fact | Detail |
|---|---|
| **Types** | `STRING`, `NUMBER`, `BOOLEAN`, `STRING_LIST` |
| **CSV files** | One `.csv.metadata.json` marks one content column (it is chunked and embedded) and which other columns are metadata. One content field is supported, and each row becomes a chunk |
| **Reserved** | Fields starting `x-amz-bedrock` are reserved (managed KBs use an underscore prefix such as `_source_uri`) |
| **Automatic** | Many connectors crawl basics such as source URI or modification time; PDF page numbers are stored in `x-amz-bedrock-kb-document-page-number` (OpenSearch Serverless and Aurora, not with no chunking) |
| **Limits** | There is a limit on metadata per chunk, so keep it small and useful |
 
> 💡 Metadata is also how you track **where content came from**: tag source system, owner and timestamp, then show them in citations.
 
###### Building your own retrieval layer (without Knowledge Bases)
 
The exam also expects you to know the DIY building blocks.
 
{{< tabs name="DIY vector search" >}}
{{% tab name="OpenSearch" %}}
Create a k-NN index, then search with a **neural** query. With the **Neural plugin** and an ML connector to a Bedrock embedding model, OpenSearch can embed text at index time and at query time for you.
 
```json
PUT /handbook
{
  "settings": { "index.knn": true },
  "mappings": { "properties": {
    "text":      { "type": "text" },
    "dept":      { "type": "keyword" },
    "embedding": { "type": "knn_vector", "dimension": 1024,
                   "method": { "name": "hnsw", "engine": "faiss", "space_type": "innerpro​duct" } }
  } }
}
```
 
```json
POST /handbook/_search
{ "query": { "neural": { "embedding": {
    "query_text": "parental leave in Germany", "model_id": "<model-id>", "k": 20 } } } }
```
 
**Scaling ideas:** more **shards** for write and search parallelism, **separate indexes per domain** (legal, HR, support), and **hierarchical indexing**: search a small document-summary index first, then search chunks only inside the winning documents.
{{% /tab %}}
{{% tab name="Aurora pgvector" %}}
```sql
CREATE EXTENSION IF NOT EXISTS vector;
 
CREATE TABLE chunks (
  id        bigserial PRIMARY KEY,
  doc_id    text,
  content   text,
  metadata  jsonb,
  embedding vector(1024)
);
 
CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops);
 
-- filter by metadata and rank by cosine distance
SELECT content
FROM   chunks
WHERE  metadata->>'dept' = 'HR'
ORDER  BY embedding <=> $1      -- $1 is the query vector
LIMIT  5;
```
 
SQL filters, joins and vector search in one query, plus the same security and backups as the rest of your database.
{{% /tab %}}
{{% tab name="DynamoDB and S3" %}}
Common exam patterns for **keeping metadata and embeddings close together**:
 
- **Amazon S3** holds the source documents. **Amazon RDS or Aurora** holds metadata and records. A vector store holds the embeddings and points back to them by ID.
- **Amazon DynamoDB** keeps fast key-value metadata (document owner, timestamps, version) next to a vector database that does the similarity search.
- **Lambda** generates embeddings in **batches** (for example with SQS) and writes them to the store.
 
Keep a stable `doc_id` in every system so a delete or update touches all of them.
{{% /tab %}}
{{< /tabs >}}
 
---
 
## ☁️ Amazon Bedrock Knowledge Bases
 
**Bedrock Knowledge Bases** is the managed RAG service: it connects data sources, parses, chunks, embeds, stores, retrieves and (optionally) generates, with citations.
 
![Amazon Bedrock Knowledge Bases architecture](/images/uploads/bedrock-kb-architecture.svg)
 
###### Two flavors
 
| | **Managed Knowledge Base** | **Customer-managed Knowledge Base** |
|---|---|---|
| **Data store** | Bedrock runs an auto-scaling store of embeddings, text, metadata and files | **You** pick and operate the vector store |
| **Embeddings** | Built-in managed model, or choose a Bedrock model (float32, 1024 dimensions) | Any supported Bedrock embedding model |
| **Reranking** | Built-in managed reranker, or choose your own | Choose your own |
| **Search** | Agentic plus semantic-hybrid retrieval | You pick the search strategy |
| **Parsing** | Built-in multimodal parser | Default, foundation model or BDA |
| **Chunking** | Default or fixed-size | Default, fixed, hierarchical, semantic, none, custom |
| **Extras** | ACL-aware retrieval, AgentCore Gateway target, Amazon Quick integration | Full access to your vector DB |
| **Best for** | End-to-end managed RAG with minimal operations | Custom vector DB setups and advanced chunking |
 
{{% callout note %}}
AWS now recommends the **Managed Knowledge Base** for an optimized combination of ease, accuracy and cost, and notes that some customization options (hierarchical and semantic chunking, choosing a vector store) belong to the customer-managed type. For the exam, know **both**.
{{% /callout %}}
 
###### Data sources
 
| Type | Sources |
|---|---|
| **Unstructured** | Amazon S3, Confluence, SharePoint, Google Drive, OneDrive, Web Crawler, Custom (connector availability differs between the two flavors, so check the current docs) |
| **Structured** | **Amazon Redshift** and **AWS Glue Data Catalog** (Lake Formation) |
 
- **Structured data is not embedded.** The knowledge base converts the user's question into **SQL** (the `GenerateQuery` API does just that), queries the store directly, and generates an answer.
- Supported content includes text, markdown, HTML, PDFs and multimodal documents with tables, charts and images.
 
###### Sync: getting changes into the knowledge base
 
```mermaid
graph LR
    S["S3 object added,<br/>changed or deleted"] --> E["EventBridge or<br/>schedule"]
    E --> L["Lambda"]
    L --> I["StartIngestionJob"]
    I --> V["Vector store<br/>updated"]
    D["Direct ingestion<br/>IngestKnowledgeBaseDocuments"] --> V
```
 
| Method | API | Notes |
|---|---|---|
| **Sync a data source** | `StartIngestionJob` | Scans the source, indexes **new, changed and deleted** documents. Required after first connecting an S3 source |
| **Direct ingestion** | `IngestKnowledgeBaseDocuments` | Add, update or delete files in one call. For **S3 and custom** sources only |
 
{{% callout warning %}}
With an S3 source, a direct ingestion is **not** written back to the bucket. Make the same change in S3 too, or the next sync overwrites it. Never run `IngestKnowledgeBaseDocuments` and `StartIngestionJob` at the same time.
{{% /callout %}}
 
```python
import boto3
agent = boto3.client("bedrock-agent")
 
job = agent.start_ingestion_job(knowledgeBaseId="KB_ID", dataSourceId="DS_ID")["ingestionJob"]
status = agent.get_ingestion_job(
    knowledgeBaseId="KB_ID", dataSourceId="DS_ID",
    ingestionJobId=job["ingestionJobId"])["ingestionJob"]["status"]
```
 
###### Where multimodal fits
 
Images, tables and charts can be parsed into text (BDA or a foundation model) **or** embedded directly with a multimodal embedding model such as Nova Multimodal Embeddings or Titan Multimodal Embeddings G1. With Nova multimodal embeddings, audio and video chunking happens inside the embedding model (1 to 30 seconds, default 5), and your text chunking settings apply only to text files.
 
---
 
## 🔎 Retrieval and querying
 
###### The query APIs
 
| API | What it does |
|---|---|
| **`Retrieve`** | Returns the most relevant **chunks** (or images) as an array. You build the prompt and call the model yourself |
| **`RetrieveAndGenerate`** | `Retrieve` + model call in one step, with a generated answer and **citations** |
| **`RetrieveAndGenerateStream`** | Same, but streams the answer |
| **`GenerateQuery`** | Turns natural language into SQL for a structured knowledge base |
| **`AgenticRetrieveStream`** | (Managed KB) A model splits a hard question into sub-queries, retrieves repeatedly, checks whether results are enough, returns de-duplicated chunks with trace events |
| **`Rerank`** | Reorders any list of documents against a query with a reranker model |
 
> **Retrieve** when you want control (custom prompt, tool use, multiple sources). **RetrieveAndGenerate** when you want the fastest path. By default Bedrock returns up to **5** results.
 
{{< tabs name="Query code" >}}
{{% tab name="Retrieve" %}}
```python
import boto3
rt = boto3.client("bedrock-agent-runtime")
 
resp = rt.retrieve(
    knowledgeBaseId="KB_ID",
    retrievalQuery={"text": "How many weeks of parental leave in Germany?"},
    retrievalConfiguration={"vectorSearchConfiguration": {
        "numberOfResults": 20,                  # retrieve wide ...
        "overrideSearchType": "HYBRID",         # or "SEMANTIC"
        "filter": {"andAll": [
            {"equals":      {"key": "region", "value": "EMEA"}},
            {"greaterThan": {"key": "year",   "value": 2024}},
        ]},
        "rerankingConfiguration": {             # ... then keep the best 5
            "type": "BEDROCK_RERANKING_MODEL",
            "bedrockRerankingConfiguration": {
                "modelConfiguration": {"modelArn": "RERANK_MODEL_ARN"},
                "numberOfRerankedResults": 5,
            },
        },
    }},
)
for r in resp["retrievalResults"]:
    print(r["score"], r["location"], r["content"]["text"][:80])
```
{{% /tab %}}
{{% tab name="RetrieveAndGenerate" %}}
```python
resp = rt.retrieve_and_generate(
    input={"text": "How many weeks of parental leave in Germany?"},
    retrieveAndGenerateConfiguration={
        "type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {
            "knowledgeBaseId": "KB_ID",
            "modelArn": "MODEL_OR_INFERENCE_PROFILE_ARN",
            "retrievalConfiguration": {"vectorSearchConfiguration": {"numberOfResults": 5}},
            "orchestrationConfiguration": {
                "queryTransformationConfiguration": {"type": "QUERY_DECOMPOSITION"}},
            "generationConfiguration": {
                "guardrailConfiguration": {"guardrailId": "GR_ID", "guardrailVersion": "1"},
                "inferenceConfig": {"textInferenceConfig": {"temperature": 0.2, "maxTokens": 600}},
            },
        },
    },
)
print(resp["output"]["text"])
print(resp["citations"])     # source chunks behind each part of the answer
print(resp["sessionId"])     # pass it back to continue a multi-turn chat
```
{{% /tab %}}
{{% tab name="As a tool (function calling)" %}}
Expose retrieval as a **tool** so the model decides *when* to search and with *what* query. This is the pattern behind agents, function-calling interfaces and MCP clients.
 
```python
br = boto3.client("bedrock-runtime")
tools = {"tools": [{"toolSpec": {
    "name": "search_handbook",
    "description": "Search the HR handbook. Use for any policy question.",
    "inputSchema": {"json": {"type": "object",
        "properties": {"query": {"type": "string"}}, "required": ["query"]}}}}]}
 
resp = br.converse(modelId=MODEL_ID, messages=msgs, toolConfig=tools)
if resp["stopReason"] == "tool_use":
    call = next(b["toolUse"] for b in resp["output"]["message"]["content"] if "toolUse" in b)
    hits = rt.retrieve(knowledgeBaseId="KB_ID",
                       retrievalQuery={"text": call["input"]["query"]})["retrievalResults"]
    msgs += [resp["output"]["message"],
             {"role": "user", "content": [{"toolResult": {
                 "toolUseId": call["toolUseId"],
                 "content": [{"text": "\n\n".join(h["content"]["text"] for h in hits)}]}}]}]
    resp = br.converse(modelId=MODEL_ID, messages=msgs, toolConfig=tools)
```
{{% /tab %}}
{{< /tabs >}}
 
###### The retrieval pipeline and where each knob sits
 
```mermaid
graph LR
    Q["Question"] --> T["Query transform<br/>rewrite, expand, decompose"]
    T --> F["Metadata filter"]
    F --> S["Search<br/>semantic or hybrid"]
    S --> R["Rerank"]
    R --> P["Prompt template"]
    P --> G["LLM + Guardrails"]
    G --> A["Answer + citations"]
```
 
###### Search type: semantic or hybrid
 
![Hybrid search and reranking](/images/uploads/rag-hybrid-rerank.svg)
 
| Type | How | Strong at | Weak at |
|---|---|---|---|
| **Semantic** | Vector similarity only | Paraphrases, meaning | Exact codes, IDs, names |
| **Keyword (BM25)** | Matches the raw text | Exact terms ("policy HR-4471") | Different wording |
| **Hybrid** | Combines both scores | Usually beats either alone | Needs a store with a text field |
 
Set it with `overrideSearchType` (`HYBRID` or `SEMANTIC`). If you leave it out, Bedrock picks a strategy for your store.
 
###### Metadata filtering
 
| Operator | API name | Types |
|---|---|---|
| Equals, not equals | `equals`, `notEquals` | string, number, boolean |
| Greater / less than (or equal) | `greaterThan`, `greaterThanOrEquals`, `lessThan`, `lessThanOrEquals` | number |
| In, not in | `in`, `notIn` | string list |
| Starts with, contains | `startsWith`, `stringContains`, `listContains` | string, list |
 
- Combine with **`andAll`** and **`orAll`** (up to 5 expressions per group, one level of nesting).
- `startsWith` is only for OpenSearch Serverless; `startsWith` and `stringContains` are not supported on S3 Vectors or on managed knowledge bases. `in` and `notIn` work best on OpenSearch Serverless and Neptune Analytics.
- **Time filter trick:** filter on `epoch_modification_time` greater than a number to prefer recent documents.
- **Implicit filtering:** describe your metadata attributes (`key`, `type`, `description`) in `implicitFilterConfiguration` and a Claude model **builds the filter from the user's question** ("2024 reports from Amazon" becomes company and year filters).
 
###### Query handling
 
| Technique | What it does | AWS way |
|---|---|---|
| **Query rewriting** | Turns a chatty or vague question into a good search query | Orchestration prompt in the KB, or a model call |
| **Query expansion** | Adds synonyms or related terms | Bedrock model call |
| **Query decomposition** | Splits a multi-part question into sub-queries, answers each, combines them | `QUERY_DECOMPOSITION` in `RetrieveAndGenerate`; or Lambda or Step Functions for custom flows |
| **Agentic retrieval** | A model plans, searches repeatedly, checks sufficiency | `AgenticRetrieveStream` on a managed KB |
| **Multi-turn context** | Uses chat history to resolve "what about Germany?" | `sessionId`, or store history in DynamoDB |
 
> Example decomposition: "Who scored higher in the 2022 World Cup final, Argentina or France?" becomes two sub-queries, one per team.
 
###### Reranking
 
A **reranker model** reads the query and each candidate chunk together and re-scores them, which is more accurate than vector distance alone.
 
- Pattern: **retrieve wide (K = 20 to 50), rerank, keep the best 3 to 5.**
- Fewer, better chunks mean **lower token cost and lower latency** in the generation step.
- Reranking works on **text only**. Its results override the default ranking.
- Use it inside `Retrieve` or `RetrieveAndGenerate`, or call `Rerank` directly on results from any source.
 
###### Prompt template, citations and guardrails
 
| Placeholder | Replaced by | Notes |
|---|---|---|
| `$search_results$` | The retrieved chunks | **Required** in the generation template |
| `$output_format_instructions$` | Formatting and citation instructions | Remove it and **citations disappear** |
| `$query$` | The user question | Needed for some older models |
| `$current_time$` | The current time | Optional |
 
- Set a custom `textPromptTemplate` under `generationConfiguration`. Say clearly: *answer only from the context, say "I don't know" if it is missing.*
- Attach **Guardrails** with `guardrailConfiguration`. Use **contextual grounding checks** to catch answers that are not supported by the retrieved text.
- Inference parameters (`temperature`, `topP`, `maxTokens`, `stopSequences`) go in `inferenceConfig`. Use a **low temperature** for factual answers.
 
###### Connecting retrieval to agents and tools
 
- **Bedrock Agents** can attach a knowledge base as a tool, and decide when to use it.
- **Function calling** (Converse API `toolConfig`) lets any application expose "search the knowledge base" as a standard tool.
- **Model Context Protocol (MCP)** servers can wrap vector search so any MCP client uses one standard interface. Managed knowledge bases also integrate with **Amazon Bedrock AgentCore** (Gateway target) and agent frameworks such as Strands Agents, LangChain, LlamaIndex and CrewAI.
 
---
 
## 🔄 Keeping data fresh
 
An out-of-date index is a silent bug. The model answers confidently from old text.
 
```mermaid
graph TD
    C["Content changes"] --> Q1{"How fast must<br/>it be searchable?"}
    Q1 -- Within seconds --> D["Direct ingestion<br/>API call per document"]
    Q1 -- Within minutes --> E["Event-driven<br/>S3 event, Lambda, sync"]
    Q1 -- Within hours or a day --> S["Scheduled sync<br/>EventBridge Scheduler"]
```
 
| Mechanism | Use for | Watch out for |
|---|---|---|
| **Incremental sync** (`StartIngestionJob`) | Most S3 and connector sources | It handles adds, edits **and deletions** |
| **Direct ingestion** | Near-real-time updates, custom sources | S3 bucket is not updated; do not overlap with a sync |
| **Event-driven refresh** | S3 events through EventBridge to Lambda | Batch or debounce bursts so you do not start many jobs |
| **Scheduled refresh** | Nightly or hourly full checks | Gap between change and search |
| **Change detection** | Hash or version in your own catalog | Needed for sources without events |
| **Metadata timestamps** | Prefer recent content at query time | Combine with filters, do not replace sync |
 
{{% callout note %}}
**Deleted source, still answering?** Confirm the sync ran after the deletion, then check ingestion job statistics. Removing a file from the source only removes it from the index after a successful sync (or a direct delete).
{{% /callout %}}
 
---
 
## 🛡️ Security, privacy and grounding
 
| Concern | Control |
|---|---|
| **Who can build and query** | IAM roles with least privilege; the KB **service role** needs read on the data, invoke on the embedding model, and access to the vector store |
| **Encryption** | KMS keys for KB data and S3; encryption in transit |
| **Private networking** | VPC endpoints (PrivateLink) for Bedrock and the vector store |
| **Per-user document access** | **Metadata filters** driven by the caller's identity (department, clearance), separate knowledge bases per audience, or **ACL-aware retrieval** on managed KBs (IAM Identity Center or SAML identities) |
| **Structured data** | AWS Lake Formation permissions on Glue Data Catalog tables |
| **PII in documents** | Amazon Comprehend or Macie to detect it before ingestion; mask or drop it |
| **PII in answers** | Bedrock Guardrails sensitive information filters on output |
| **Hallucination** | Grounded prompt, **contextual grounding check**, "I don't know" fallback, citations |
| **Prompt injection in documents** | Treat retrieved text as data, sanitize, use Guardrails and instruction hierarchy in the prompt |
| **Auditability** | CloudTrail, model invocation logging, tagged sources, Glue Data Catalog for lineage |
 
> **Source attribution:** use citations from `RetrieveAndGenerate` plus metadata (source URI, owner, last updated) so a user can click through to the original.
 
---
 
## 📊 Evaluate, optimize and troubleshoot
 
###### Measure retrieval and generation separately
 
If you only grade final answers, you cannot tell *where* it broke.
 
```mermaid
graph LR
    A["Golden question set<br/>with reference answers"] --> B["Run the RAG system"]
    B --> C["Retrieve-only metrics"]
    B --> D["Retrieve-and-generate metrics"]
    C --> E["Fix chunking, embeddings,<br/>filters, reranker"]
    D --> F["Fix prompt, model,<br/>guardrails"]
    E --> A
    F --> A
```
 
Amazon Bedrock **RAG evaluation** uses an LLM as the judge. It works for Knowledge Bases and for your own RAG pipeline (bring your own retrieved contexts and responses).
 
| Job type | Metric | Question it answers |
|---|---|---|
| **Retrieve only** | **Context relevance** | Are the retrieved chunks relevant to the question? |
| **Retrieve only** | **Context coverage** | Do they contain everything in the reference answer? (needs ground truth) |
| **Retrieve and generate** | **Faithfulness** | Does the answer avoid claims the retrieved text does not support? |
| **Retrieve and generate** | **Correctness**, **Completeness**, **Helpfulness**, **Logical coherence** | Is the answer right, thorough, useful and consistent? |
| **Retrieve and generate** | **Citation precision** and **Citation coverage** | Are citations correct, and are claims actually cited? Use them together |
| **Retrieve and generate** | **Refusal**, harmfulness, stereotyping | Responsible-AI checks |
 
- Compare evaluation jobs across settings: chunking strategy, vector dimensions, reranker, generation model.
- Add **regression tests** and **quality gates** so a new prompt or index cannot ship worse than the last one.
 
###### Troubleshooting guide
 
| Symptom | Likely cause | Try |
|---|---|---|
| The right document exists but is not retrieved | Chunks too big or too small; vocabulary gap; weak embeddings | Hybrid search, query rewriting, smaller or hierarchical chunks, test another embedding model |
| Relevant chunks retrieved, answer still wrong | Too many chunks, weak prompt, model ignores context | Rerank and keep fewer, tighten the template, lower temperature |
| Context window overflow or truncated answers | Too many or too large chunks | Lower `numberOfResults`, smaller chunks, summarize chunks, raise `maxTokens` |
| Tables and charts garbled | Default parser only reads text | Use BDA or a foundation-model parser |
| Filter returns nothing | Attribute missing or wrong type; `nmslib` index on OpenSearch Serverless; operator unsupported by the store | Check the sidecar file, use a `faiss` index, change operator |
| Citations missing | `$output_format_instructions$` removed, or no chunking used | Restore the placeholder, use a chunking strategy |
| Stale answers | Sync not run or failed | Check ingestion job status, add event or scheduled sync |
| Ingestion job partly fails | Unsupported or oversized files, quotas, S3 or KMS permissions | Read the job's failure reasons and CloudWatch logs |
| Fewer results than requested | Hierarchical chunking merged children, or page and table context merged | Expected behavior, raise `numberOfResults` |
| Slow responses | Large K, reranker latency, big vectors, cold index | Lower K, stream the answer, shrink dimensions, cache |
| Embeddings look "off" after a change | Model or dimension mismatch between index and query | Re-embed everything with one model |
 
###### Cost and performance levers
 
| Lever | Effect |
|---|---|
| **Rerank, then send fewer chunks** | Fewer input tokens, lower latency |
| **Smaller vectors** (512 or 256, or binary) | Less storage, faster search, small accuracy cost |
| **S3 Vectors** for large, low-traffic corpora | Cheaper storage |
| **Semantic caching** | Reuse an answer when a new question is nearly identical (cache keyed by query embedding) |
| **Prompt caching** | Cheaper repeated static context |
| **Smaller model for easy questions** | Route simple queries to a cheaper FM, hard ones to a stronger one |
| **Batch embedding** | Lambda or batch jobs for bulk ingestion |
| **Index tuning** | ANN parameters, sharding, replicas, monitor vector DB latency and recall |
| **Monitor** | CloudWatch metrics for latency, token use, empty-retrieval rate; model invocation logs |
 
---
 
## 🆚 Which AWS option for retrieval?
 
| Option | What it is | Pick it when |
|---|---|---|
| **Bedrock Knowledge Bases** | Managed RAG building block with APIs | You are building an app or agent that needs grounded answers |
| **Amazon Q Business / Quick** | Ready-made assistant over company data with connectors | You want an assistant, not a build |
| **Amazon Kendra** | Enterprise search service; can serve as retrieval source | You already run it, or need its connectors and ACL search |
| **OpenSearch (DIY)** | You build ingestion, search and ranking | You need full control of the retrieval layer |
| **Bedrock Agents / AgentCore** | Orchestration that can call a KB as a tool | The model must decide when and what to retrieve, and take actions |
 
---
 
## 🧭 AIP-C01 exam map
 
RAG and vector stores sit mostly in **Domain 1 (31% of scored content)**, with RAG-related skills in Domains 3, 4 and 5. The exam has 65 scored and 10 unscored questions, a 180-minute limit, multiple choice and multiple response, and a passing scaled score of 750 out of 1000. Scoring is compensatory, so you pass on the overall score rather than per domain.
 
| Skill | What to know | Section above |
|---|---|---|
| **1.4.1** Vector database architectures | Bedrock KBs, OpenSearch with Neural plugin, RDS plus S3, DynamoDB plus vector DB | Vector stores |
| **1.4.2** Metadata frameworks | S3 object metadata, custom attributes, tags, filters | Metadata |
| **1.4.3** High-performance vector architectures | Sharding, multi-index, hierarchical indexing | DIY tab |
| **1.4.4** Integration components | Connectors to document systems, wikis, knowledge bases | Data sources |
| **1.4.5** Data maintenance | Incremental updates, change detection, scheduled refresh | Keeping data fresh |
| **1.5.1** Document segmentation | Bedrock chunking, Lambda fixed-size, hierarchical by structure | Chunking |
| **1.5.2** Embedding selection | Titan dimensions and domain fit, batch embedding with Lambda | Embeddings |
| **1.5.3** Vector search deployment | OpenSearch, Aurora pgvector, Bedrock KBs | Vector stores |
| **1.5.4** Advanced search | Semantic, **hybrid**, **rerankers** | Retrieval |
| **1.5.5** Query handling | Query expansion, decomposition, transformation | Query handling |
| **1.5.6** Consistent access mechanisms | Function calling, **MCP** clients, standard retrieval APIs | Tool use |
| **3.1.3** Reduce hallucination | KB grounding, confidence, semantic similarity checks, JSON schema | Security and grounding |
| **3.3.2** Data source tracking | Source attribution, Glue Data Catalog, CloudTrail | Security |
| **4.1.4**, **4.2.2** Caching and retrieval performance | Semantic and prompt caching, index optimization, hybrid scoring | Cost and performance |
| **4.3.5** Vector store operations | Monitoring, automated index optimization, data quality checks | Cost and performance |
| **5.1.5**, **5.1.6** RAG evaluation | LLM-as-judge, relevance scoring, context matching, retrieval latency | Evaluate |
| **5.2.1**, **5.2.4** Troubleshooting | Context overflow, chunking remediation, embedding diagnostics, drift | Troubleshooting guide |
 
> **Exam-style shortcuts:**
> - *Ingestion works but answers are poor* → inspect **parsing and chunking** before changing the model
> - *Tables or charts in PDFs ignored* → **BDA or foundation-model parser**, not the default parser
> - *Long manuals: precise match plus broad context* → **hierarchical chunking**
> - *Keep related ideas together in prose* → **semantic chunking** (extra model cost)
> - *Exact codes, IDs or names missed* → **hybrid search**
> - *Right chunks, wrong order, or too many tokens* → **reranker**
> - *Filter by region, date or department* → **metadata** (sidecar file), **implicit filtering** with Claude
> - *Multi-part question* → **query decomposition** (or agentic retrieval on a managed KB)
> - *Multi-hop relationship questions* → **Neptune Analytics GraphRAG**
> - *Natural-language questions over warehouse tables* → **structured KB** (Redshift or Glue Data Catalog) with SQL generation
> - *Cheapest store for a large, modest-traffic corpus* → **S3 Vectors**
> - *Already on Postgres, want SQL plus vectors* → **Aurora pgvector**
> - *Need binary vectors* → **OpenSearch** (Serverless or managed)
> - *Least operational effort* → **Managed Knowledge Base**
> - *Control over the vector DB and chunking* → **Customer-managed Knowledge Base**
> - *Need freshness within seconds* → **direct ingestion**; *within minutes* → **event-driven sync**
> - *Different documents for different users* → **metadata filters or ACL-aware retrieval**
> - *Changed the embedding model* → **re-embed everything into a new index**
> - *Judge retrieval separately from generation* → **RAG evaluation, retrieve-only**
 
---
 
## 🔚 Summary
 
```mermaid
graph TD
    Start["What do you need?"] --> Q1{"Need current or private<br/>facts in answers?"}
    Q1 -- No --> P["Prompting, then fine-tuning<br/>for behavior"]
    Q1 -- Yes --> Q2{"Small stable corpus<br/>fits the prompt?"}
    Q2 -- Yes --> LC["Put it in the prompt<br/>+ prompt caching"]
    Q2 -- No --> Q3{"Want AWS to run the<br/>whole pipeline?"}
    Q3 -- Yes --> MKB["Managed Knowledge Base"]
    Q3 -- No --> Q4{"Need your own vector DB<br/>or special chunking?"}
    Q4 -- Yes --> CKB["Customer-managed KB<br/>or DIY on OpenSearch, Aurora"]
    Q4 -- No --> Q5{"Ready-made assistant<br/>for employees?"}
    Q5 -- Yes --> QB["Amazon Q Business / Quick"]
    Q5 -- No --> MKB
```
 
---
 
## ⚡ Quick reference
 
| Term | One-liner |
|---|---|
| **RAG** | Retrieve relevant passages, add them to the prompt, generate a grounded answer |
| **Embedding** | A vector of numbers capturing meaning |
| **Vector store** | A database that finds the nearest vectors |
| **ANN, HNSW, IVF** | Fast approximate nearest-neighbor search and its common indexes |
| **Cosine similarity** | Angle between vectors, higher means more similar |
| **Chunk** | A passage of a document, the unit that is embedded and retrieved |
| **Overlap** | Shared text between neighboring chunks |
| **Parent and child chunks** | Search small, return big (hierarchical chunking) |
| **Semantic chunking** | Split where meaning changes |
| **BDA** | Bedrock Data Automation, a managed parser for multimodal files |
| **Metadata** | Attributes next to a chunk, used for filtering and attribution |
| **Hybrid search** | Vector plus keyword search combined |
| **Reranker** | Model that re-scores candidates against the query |
| **Query decomposition** | Split a complex question into sub-queries |
| **Implicit filtering** | A model builds the metadata filter from the question |
| **GraphRAG** | Retrieval that uses a graph of entity relationships (Neptune Analytics) |
| **`Retrieve`** | Returns chunks only |
| **`RetrieveAndGenerate`** | Chunks, model call and citations in one |
| **`StartIngestionJob`** | Sync a data source into the knowledge base |
| **`IngestKnowledgeBaseDocuments`** | Direct ingestion of specific documents |
| **Managed KB** | Bedrock runs the store, embeddings and reranking |
| **Faithfulness** | The answer is supported by the retrieved text |
| **Context relevance and coverage** | Retrieved chunks are relevant, and contain what is needed |
 
## ✅ Remember
 
- [x] RAG changes **what the model reads**, not **what it knows**: the weights stay frozen
- [x] **Retrieve → Augment → Generate**
- [x] Embed queries with the **same model** as the documents
- [x] **Parsing and chunking quality** cap retrieval quality
- [x] **Hierarchical** = search small, return big
- [x] **Hybrid** search finds exact terms, **reranking** fixes the order
- [x] **Metadata** enables filtering, access control and citations
- [x] **Retrieve wide, rerank, send few**
- [x] Keep the index **fresh** with sync, events or direct ingestion
- [x] Evaluate **retrieval and generation separately**
- [x] **Citations** and **guardrails** are part of the design, not extras
- [ ] Fine-tune a model to keep facts up to date (use RAG!)
- [ ] Change the embedding model without re-embedding
- [ ] Blame the LLM before checking the chunks
 
<details>
<summary>🧪 Practice lab: build, break and fix a knowledge base</summary>
 
1. Put 10 to 20 documents (an employee handbook split into policies works well) in an S3 bucket. Add a `.metadata.json` sidecar to each with `department`, `region` and `year`.
2. Create a knowledge base with a **default** chunking strategy and a vector store of your choice. Sync, then ask 10 questions and note which fail.
3. In the console test window, ask the same questions with **`Retrieve`** only, and read the returned chunks. Which chunks are wrong or incomplete?
4. Create a second data source (or knowledge base) with **hierarchical** chunking. Compare results.
5. Try **hybrid** vs **semantic** search with a question that contains an exact code (for example a policy ID).
6. Add a **metadata filter** (`region = "EMEA"`) and then try **implicit filtering**.
7. Turn on a **reranker** and request 20 results, keeping 5. Compare answers and latency.
8. Enable **query decomposition** and ask a two-part question.
9. Add a **guardrail** and ask something the documents do not cover. Does it say "I don't know"?
10. Run a **RAG evaluation** (retrieve-only) with 10 to 20 reference questions, then change one setting and compare scores.
11. Add an S3 event, EventBridge rule and Lambda that calls `StartIngestionJob` when a file changes. Delete a file and confirm it stops appearing in answers.
 
</details>
 
---
 
## 📖 Last-Minute Flashcards
 
<details>
<summary>Does RAG update the model's weights?</summary>
No. RAG adds retrieved text to the prompt at inference time. The weights stay frozen.
</details>
 
<details>
<summary>What are the three steps of RAG?</summary>
Retrieve relevant passages, augment the prompt with them, generate a grounded answer.
</details>
 
<details>
<summary>Why must the query use the same embedding model as the documents?</summary>
Vectors from different models live in different spaces, so distances between them are meaningless. Changing the model means re-embedding everything.
</details>
 
<details>
<summary>Which dimensions does Titan Text Embeddings V2 support?</summary>
1024 (default), 512 and 256. Smaller vectors save storage with a small accuracy loss.
</details>
 
<details>
<summary>Which vector stores support binary vectors in Bedrock Knowledge Bases?</summary>
OpenSearch Serverless and OpenSearch managed clusters.
</details>
 
<details>
<summary>What is the default chunking strategy in Bedrock Knowledge Bases?</summary>
About 300 tokens per chunk, preserving sentence boundaries.
</details>
 
<details>
<summary>How does hierarchical chunking work?</summary>
Documents are split into large parent chunks and small child chunks. The search matches child chunks, then each child is replaced by its parent to give the model more context.
</details>
 
<details>
<summary>Why can a hierarchical knowledge base return fewer results than requested?</summary>
`numberOfResults` counts child chunks, and children that share a parent are replaced by that one parent.
</details>
 
<details>
<summary>What does semantic chunking cost extra, and why?</summary>
It uses a foundation model to judge sentence similarity, so you pay for those model calls on top of embedding.
</details>
 
<details>
<summary>Which parser should you use for PDFs with charts and tables?</summary>
Bedrock Data Automation or a foundation-model parser. The default parser only extracts text.
</details>
 
<details>
<summary>What happens to text-only PDFs if you choose BDA or a foundation-model parser?</summary>
The chosen parser is used for all PDFs in the data source, and you pay for it.
</details>
 
<details>
<summary>How do you attach metadata to an S3 document?</summary>
Add a sidecar file named `<file>.<ext>.metadata.json` containing `metadataAttributes`.
</details>
 
<details>
<summary>What do you need for metadata filtering on OpenSearch Serverless?</summary>
A vector index that uses the `faiss` engine. An `nmslib` index will not work.
</details>
 
<details>
<summary>What is the difference between `Retrieve` and `RetrieveAndGenerate`?</summary>
`Retrieve` returns chunks only so you control the prompt and model call. `RetrieveAndGenerate` also calls a model and returns a generated answer with citations.
</details>
 
<details>
<summary>Why add hybrid search?</summary>
Vector search can miss exact terms such as product codes, error IDs or names. Keyword search catches them, and hybrid combines both.
</details>
 
<details>
<summary>What is the benefit of reranking?</summary>
It re-scores candidates against the query, so you can retrieve wide, then send only the best few chunks. That raises relevance and cuts tokens and latency.
</details>
 
<details>
<summary>What does query decomposition do?</summary>
It splits a complex question into smaller sub-queries, retrieves for each, and combines the results into one answer.
</details>
 
<details>
<summary>What is implicit metadata filtering?</summary>
You describe your metadata attributes, and a supported model (Claude) generates the filter from the user's question.
</details>
 
<details>
<summary>Which store would you pick for relationship-heavy, multi-hop questions?</summary>
Amazon Neptune Analytics, which enables GraphRAG by combining a graph with vector search.
</details>
 
<details>
<summary>How does a structured-data knowledge base answer questions?</summary>
It converts the question into SQL, queries Redshift or the Glue Data Catalog directly (no embeddings), and generates an answer.
</details>
 
<details>
<summary>What is the difference between `StartIngestionJob` and `IngestKnowledgeBaseDocuments`?</summary>
`StartIngestionJob` syncs a whole data source (adds, edits, deletes). `IngestKnowledgeBaseDocuments` adds, updates or deletes specific documents directly, for S3 and custom sources, without a sync.
</details>
 
<details>
<summary>Why do citations disappear from a custom prompt template?</summary>
The `$output_format_instructions$` placeholder was removed. It is required for citations.
</details>
 
<details>
<summary>What is the difference between context relevance and context coverage?</summary>
Context relevance asks whether retrieved chunks are relevant to the question. Context coverage asks whether they contain all the information in the reference answer, and needs ground truth.
</details>
 
<details>
<summary>Why use citation precision and citation coverage together?</summary>
Precision says whether the cited passages are correct. Coverage (like recall) says whether the claims are actually supported by citations. Together they give the full view.
</details>
 
<details>
<summary>Managed vs customer-managed knowledge base: which gives agentic retrieval?</summary>
The managed knowledge base. The customer-managed type does not support it, but gives you control over the vector database and chunking options.
</details>
 
<details>
<summary>Answers are poor but ingestion succeeded. What do you check first?</summary>
Parsing and chunking quality, then retrieval settings, before changing the generation model.
</details>
 

