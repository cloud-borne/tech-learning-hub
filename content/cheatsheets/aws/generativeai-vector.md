---
title: Vector Databases
linktitle: 🧭 Vector Databases
type: book
tags:
  - AWS
  - AI
  - Vector
date: "2026-12-22T00:00:00Z"
weight: 200
toc: true
draft: false
---

Search by meaning, not by keyword

<!--more-->

## 🔎 Overview

A **vector database** stores **embeddings** (numbers that capture meaning) and finds the closest ones to a query. It is the retrieval engine behind **RAG**: fresh, private knowledge for a foundation model (FM) with no retraining, plus source attribution and fewer hallucinations.

```mermaid
graph LR
    D["Documents"] --> C["Chunk"] --> E1["Embed"] --> V[("Vector store<br/>vector + text + metadata")]
    Q["Question"] --> E2["Embed<br/>SAME model"] --> S["Filter + similarity search"]
    V --> S
    S --> R["Rerank"] --> L["FM"] --> A["Grounded answer"]
```

---

## 🔢 Vectors and Similarity

###### Embeddings

An embedding model turns text, images or other content into a **fixed-length vector** (hundreds to thousands of dimensions). Similar meanings land close together: *"customer support"* sits near *"help desk"*.

![Similar concepts cluster in vector space, and three ways to measure closeness](/images/uploads/vdb-similarity.svg)

| Metric | Measures | Best for | Watch out |
|---|---|---|---|
| **Cosine** (-1 to 1, higher = closer) | Angle only | Text, documents of different lengths | Ignores magnitude |
| **Euclidean / L2** (lower = closer) | Straight-line distance | Magnitude carries meaning | Can suffer in high dimensions |
| **Dot product** (higher = closer) | Angle **and** magnitude | Speed; content "intensity" matters | May favour long or high-magnitude items |

{{% callout note %}}
Use the metric the **embedding model recommends**. On normalised (unit-length) vectors, all three rank results the same way.
{{% /callout %}}

###### Vector vs traditional database

| | Traditional | Vector |
|---|---|---|
| **Stores** | Rows and columns, schema | High-dimensional arrays + metadata |
| **Query** | Exact match, SQL, joins | **Top-k nearest neighbours** / similarity threshold |
| **Index** | B-tree, hash | HNSW, IVF (**approximate**) |
| **Good at** | Transactions, reporting | Semantic search, recommendations, RAG |

---

## 🗂️ Indexing

Comparing a query with every vector is exact but slow. **Approximate nearest neighbour (ANN)** indexes trade a little accuracy (**recall**) for a lot of speed.

{{< tabs name="ANN index types" >}}
{{% tab name="HNSW" %}}
**Hierarchical Navigable Small World:** a layered graph. Start on a sparse top layer, hop towards the query, drop down, repeat.

![HNSW search: long hops on the top layer, fine steps at the bottom](/images/uploads/vdb-hnsw.svg)

There are three **dials on the HNSW index**, which you can picture as a **road map connecting your vectors**. Search means driving from town to town, always getting closer to your question.

| Dial | On the road map | Example: turn it up |
|---|---|---|
| `m` | How many **roads** leave each town | 8 → 32 roads: more routes, so fewer dead ends, but a bigger map to keep in memory |
| `ef_construction` | How carefully the **map maker** looks around before building roads | Compares 200 possible neighbours instead of 50: better roads, but the map takes longer to make |
| `ef_search` | How many promising towns the **driver keeps on the shortlist** | Keeps 200 instead of 20: less likely to miss the best one, but the trip takes longer |

**Recall** means how many of the truly closest matches you found. If the real top 10 exist and your search returns 9 of them, recall is 90%.

So if results are missing good matches:

1. **Raise `ef_search` first.** It's a query-time setting, so you don't rebuild the index.
2. **Still poor?** Raise `m` or `ef_construction`, then **rebuild the index**.

You won't see these dials in your Managed Knowledge Base lab, because AWS handles the index for you. You set them when you run the index yourself, for example in OpenSearch.

{{< accordion "Example: OpenSearch k-NN index with HNSW" >}}

```json
PUT /kb-docs
{
  "settings": { "index.knn": true },
  "mappings": {
    "properties": {
      "embedding": {
        "type": "knn_vector",
        "dimension": 1024,
        "method": {
          "name": "hnsw",
          "engine": "faiss",
          "space_type": "l2",
          "parameters": { "m": 16, "ef_construction": 128, "ef_search": 128 }
        }
      },
      "text":       { "type": "text" },
      "department": { "type": "keyword" }
    }
  }
}
```
{{< /accordion >}}

{{% /tab %}}
{{% tab name="IVF" %}}
**Inverted File:** cluster vectors into buckets, then search only the nearest buckets. Lighter on memory than HNSW; probing more buckets raises recall and latency. Needs a training step.
{{% /tab %}}
{{% tab name="Others" %}}
- **Flat:** exact brute force. Perfect recall, small datasets only.
- **LSH:** hashes similar vectors into the same bucket.
{{% /tab %}}
{{< /tabs >}}

###### Storage cost levers

- **Dimensions:** more = richer meaning, more storage and compute.
- **Precision:** `float16` halves storage versus `float32` with little accuracy loss. Binary vectors (OpenSearch) shrink much further.
- **Memory:** in-memory indexes are fastest but limited by RAM.

---

## 🏬 AWS Vector Stores

###### Pick a store

```mermaid
graph TD
    Q{"Main need?"}
    Q -- "Least ops" --> KB["Bedrock Knowledge Bases"]
    Q -- "Keyword + semantic" --> OS["OpenSearch"]
    Q -- "SQL + vectors" --> AU["Aurora PostgreSQL pgvector"]
    Q -- "Relationships" --> NE["Neptune Analytics (GraphRAG)"]
    Q -- "Cheapest at scale" --> S3["S3 Vectors"]
    Q -- "Data already in DynamoDB" --> DD["DynamoDB vector search"]
    Q -- "Lowest latency" --> MEM["ElastiCache Valkey / MemoryDB"]
```

| Store | Strength | Read latency | Max dimensions | Bedrock KB? |
|---|---|---|---|---|
| **OpenSearch** (Serverless or managed) | Hybrid search, relevance tuning, analytics, fine-grained security | 10–100 ms | 16,000 | ✅ |
| **Aurora PostgreSQL** | SQL joins with vectors, existing Postgres skills | 10–100 ms | 2,000 (indexed) | ✅ |
| **Neptune Analytics** | Graph + vector, knowledge graphs | 10–100 ms | 65,535 | ✅ |
| **S3 Vectors** | Serverless, low cost, 2 billion vectors per index, hybrid search | ~100 ms frequent, sub-second infrequent | 4,096 | ✅ |
| **DynamoDB** | Native vector search next to operational data | Under 10 ms | 4,096 | ❌ |
| **DocumentDB** | MongoDB-compatible | Low ms | 2,000 (indexed) | ❌ |
| **ElastiCache / MemoryDB** | In-memory, semantic caching; MemoryDB is durable | µs / under 10 ms | varies | ❌ |

**Third party with Bedrock KB:** Pinecone, Redis Enterprise Cloud, MongoDB Atlas. Others run on EC2 or come from AWS Marketplace.

###### Bedrock Knowledge Bases

Fully managed RAG: parsing, chunking, embedding, storage, sync and retrieval.

- **Managed knowledge base:** AWS also runs the vector store.
- **Customer-managed knowledge base:** you choose and run a supported store.
- **Trade-off:** less operational work, less control over customisation.

{{< accordion "Example: retrieve with hybrid search and a metadata filter" >}}

```python
import boto3

client = boto3.client("bedrock-agent-runtime")

response = client.retrieve(
    knowledgeBaseId="<kb-id>",
    retrievalQuery={"text": "What is our data retention rule for invoices?"},
    retrievalConfiguration={
        "vectorSearchConfiguration": {
            "numberOfResults": 5,
            "overrideSearchType": "HYBRID",  # or "SEMANTIC"; support depends on the store
            "filter": {
                "andAll": [
                    {"equals": {"key": "department", "value": "finance"}},
                    {"greaterThanOrEquals": {"key": "year", "value": 2025}},
                ]
            },
        }
    },
)

for r in response["retrievalResults"]:
    print(r["score"], r["content"]["text"][:80])
```
{{< /accordion >}}

###### S3 Vectors: know the limits

| Item | Value |
|---|---|
| Distance metrics | **Cosine or Euclidean** only |
| Metadata per vector | 40 KB total, of which **2 KB filterable** |
| Fixed at index creation | Name, dimension, metric, non-filterable keys |
| Hybrid search | Added Nov 2026 (needs an `ENHANCED` index) |

{{% callout warning %}}
S3 Vectors supporting hybrid search does **not** mean a Knowledge Base on S3 Vectors does. The Bedrock docs list KB hybrid search for Aurora/RDS, OpenSearch Serverless and MongoDB (with a filterable text field). Check the current docs.
{{% /callout %}}

###### Implementation checklist

- Same embedding model for ingestion **and** query
- Chunk size suited to the content and the FM's context window
- Similarity threshold / top-k tuned for precision vs recall
- Metadata designed for filtering and attribution
- Weigh latency, operational load, cost, integration points and security

---

## 📚 Organizing Knowledge

| Approach | How | Use when | Typical tool |
|---|---|---|---|
| **Hierarchical** | Parent-child taxonomy, inherited properties, controlled vocabulary | Clear structure, drill-down | Bedrock Knowledge Bases |
| **Topic-based** | Group by semantic similarity | Fuzzy or fast-changing domains, discovery, cross-discipline | OpenSearch + Neural plugin |
| **Combined** | Hierarchy for boundaries, similarity inside and across them | Most advanced RAG | Both |

###### Storage architectures

{{< tabs name="Storage architectures" >}}
{{% tab name="Hybrid: RDS + S3" %}}
![Filter in RDS, search in S3 Vectors, fetch passages from S3, then answer with the FM](/images/uploads/vdb-storage-hybrid.svg)

Structured facts live in the database, vectors in S3 Vectors and bulk content in S3.
{{% /tab %}}
{{% tab name="Specialised: low latency" %}}
![DynamoDB filter and vector search run in parallel, and the app keeps the overlap](/images/uploads/vdb-storage-specialised.svg)

Each store scales on its own. With moderate latency needs, S3 Vectors can be the vector database.
{{% /tab %}}
{{< /tabs >}}

**Choose by:** query patterns, latency, data growth, team capacity, budget.

###### Advanced patterns

| Pattern | Idea |
|---|---|
| **Tiered retrieval** | Different stores by content importance |
| **Federated query** | One interface over several vector stores |
| **Event-driven updates** | Re-embed when the source changes |
| **Multi-modal storage** | Separate indexes for text, image and other embeddings |

---

## 🏷️ Metadata

Vectors find **similar** content. Metadata finds the **right** content.

| Metadata enables | Using |
|---|---|
| Relevance filtering | Domain, content type |
| Authority weighting | Author, source reliability |
| Recency | Timestamps |
| Access control | Sensitivity, permissions |
| Quality gating | Approval and validation status |

- Encode complex values as JSON strings; keep keys short and consistently named.
- Large attribute sets belong in an external store (for example DynamoDB).

{{% callout note %}}
**Object tags** (used for ABAC, lifecycle and cost allocation) are not the same as object metadata. For Bedrock KB filtering with an S3 source, use a **sidecar file** next to each document: `policy.pdf.metadata.json`. See "How To" guide [here]({{< ref "/post/iam/kb-metadata-filtering/index.md" >}})
{{% /callout %}}

```json
{
  "metadataAttributes": {
    "department": "finance",
    "document_type": "policy",
    "year": 2026,
    "classification": "internal"
  }
}
```

###### What to capture

{{< tabs name="Metadata categories" >}}
{{% tab name="Attribute schema" %}}
| Group | Fields |
|---|---|
| **Identity** | Unique ID, version, source-system reference, related documents |
| **Descriptive** | Title, summary, keywords, language, subject tags |
| **Administrative** | Timestamps, owner, author, approval status |
| **Technical** | Format, size, encoding, processing needs, quality status |
{{% /tab %}}
{{% tab name="Timestamps" %}}
| Type | Purpose |
|---|---|
| **Created** | Audit; never changes |
| **Modified** | Freshness and versioning |
| **Accessed** | Usage, caching |
| **Processed** | Pipeline status |
| **Expires** | Lifecycle and compliance |

Use **ISO-8601 in UTC** (`2026-12-22T17:30:00Z`), pick a precision (second, millisecond or microsecond) and validate format and ranges. For range filters in a Knowledge Base, also store a **number** (year or epoch).
{{% /tab %}}
{{% tab name="Authorship" %}}
| Role | Record |
|---|---|
| **Primary author** | Identity, credentials, expertise, source |
| **Contributors** | Scope of contribution, timestamps |
| **Editors** | What changed and when |
| **Reviewers** | Comments, approval status |
| **Approvers** | Final sign-off, compliance check |

Integrate with the company directory, role precedence and access control.
{{% /tab %}}
{{% tab name="Purpose" %}}
- **Classification:** format, domain, sensitivity, language
- **Provenance:** author, source system, version, approval
- **Processing:** embedding model, extraction rules, quality checks
- **Business:** department, project, customer, retention
{{% /tab %}}
{{< /tabs >}}

###### Tags and hierarchies

- **Namespaces** avoid clashes: `dept:finance`, `topic:tax`, `security:internal`
- **Hierarchical** (`Finance > Accounting > Tax`): drill-down, facets, inheritance
- **Flat** (`project-x`): quick, flexible, low upkeep
- **Hybrid:** hierarchy for stable taxonomies, flat tags for cross-cutting labels

| Hierarchy | Example |
|---|---|
| **Domain** | Legal: practice area → document type → jurisdiction |
| **Functional** | Marketing: campaign → channel → format |
| **Temporal** | Year → quarter → month → content type |

###### Governance

```mermaid
graph LR
    A["Standards<br/>schema, naming"] --> B["Generate<br/>NLP, ML, source systems"]
    B --> C["Validate<br/>schema, content, business rules"]
    C --> D["Monitor<br/>completeness, accuracy, audit"]
    D -- "feedback" --> A
```

**Align storage with retrieval:** analyse query patterns → design the schema (extensible, backward compatible) → plan indexing and caching → measure and tune. Validate JSON payloads before calling Bedrock APIs.

---

## ⚡Performance

**The problem:** your knowledge base grew from 1,000 chunks to 50 million, and answers are slow or wrong.
 
**The mental model:** think of a **huge hospital library** and remember four verbs.
 
```mermaid
graph LR
    A["1. SPLIT<br/>the books into rooms"] --> B["2. POINT<br/>to the right room"] --> C["3. NARROW<br/>to the best pages"] --> D["4. CHECK<br/>speed and quality"]
```
 
A doctor asks: **"What is the latest dose of drug X for children?"** Follow this one question through all four steps.
 
###### 1. Split: don't keep everything in one room
 
Do this **ahead of time**. There are two different ways to split.
 
- **Separate indexes (different rooms):** drugs, research and patient records each get their own. Each can have its own embedding model (for example BioBERT for medical text, FinBERT for finance), dimensions, distance metric and metadata fields.
- **Shards (shelves in one room):** one large index is cut into pieces that are searched in parallel.
 
Ways to decide what goes where:
 
- **By domain** (medical, legal, products) when each needs its own tuning.
- **By size or key** (time, alphabet, hash) when you want evenly filled, predictable shards.
- **Both** (domain first, then a size limit) when one domain grows much bigger than the rest.
 
👉 **Apply it:** start with one index. Split when domains need different settings or the index gets too slow.
 
{{% callout note %}}
OpenSearch spreads documents across shards with a routing hash. To split **by domain**, you usually use separate indexes or custom routing keys.
 
If indexes use different embedding models, embed the question once **per model**, and rerank before merging results. Their scores are not comparable.
{{% /callout %}}
 
###### 2. Point: the receptionist sends you to one room
 
Splitting only helps if you **don't search every room**. The router can decide in three ways:
 
- **Read the label (metadata):** "content type is drug guide, date is 2026".
- **Understand the question (semantic):** "dose" and "drug" means the drug index. It can use a classifier, embedding similarity or past queries.
- **Avoid the busy desk (adaptive):** pick a copy that is healthy and less loaded, or fail over to another.
 
👉 **Apply it:** use metadata when the app already knows the category, and semantic routing when only the question tells you.
 
###### 3. Narrow: skim many, read a few
 
Reading every page closely is too slow, so narrow in stages.
 
```text
50,000,000 chunks
   │  filter: drug guides, current, paediatric
   ▼
    20,000 chunks
   │  ANN search: fast and approximate
   ▼
        50 candidates
   │  rerank: slow and careful, plus business rules and variety
   ▼
         5 best  →  add metadata and citations  →  send to the model
```
 
The numbers are only an illustration.
 
👉 **Apply it:** right document found but ranked too low? Add a **reranker**, or send it more candidates.
 
###### 4. Check: is it still fast and right?
 
**Fast**
 
- **p95 = 200 ms** means 95 of 100 queries finish within 200 ms. Also watch **p50** (typical), **p99** (worst cases) and **queries per second**.
 
**Right**

- Say 4 chunks are truly relevant, you return 5, and 3 of them are relevant.

    ```text
    Truly relevant chunks:   R1  R2  R3  R4          → 4
    You returned (k = 5):    R1  R2  R3  X1  X2      → 5
    Found in both:           R1  R2  R3              → 3
    ```
- **recall@5 = 3 of 4 = 75%** (did you find what you should?)
- **precision@5 = 3 of 5 = 60%** (is what you returned useful?)
 
**Healthy:** watch CPU, memory, disk I/O, vector cache, thread pools and error rate.
 
**Too slow or too full? Grow.**
 
- **Scale up:** a stronger librarian (bigger instance). Good for steady, moderate growth.
- **Scale out:** more librarians (more nodes). Good for large or spiky traffic.
- **Auto scaling:** call them in automatically when the queue grows.
 
###### Choosing dimensions
 
Bigger vectors are like longer book summaries: more detail, but slower to read and costlier to store. Understand your content, pick a model, **test recall, latency and cost on your own data**, then deploy and monitor.
 
###### Use it: diagnose the symptom
 
- **"Every query searches everything"** → Split, then Point.
- **"Right answer is found but buried"** → Narrow: rerank.
- **"Medical and finance need different models"** → Split into separate indexes.
- **"Traffic spikes at 9 am"** → Check: scale out, automatically.
- **"Fast, but misses documents"** → Raise `ef_search`.
 
---

## 🔄 Keeping Vectors Fresh

Stale vectors mean stale answers: missing new facts, and deleted content that still shows up.

###### The embedding lifecycle

| Source event | Vector action |
|---|---|
| New | Chunk, embed, index |
| Changed | Re-embed **all affected chunks**, update index |
| Deleted | Remove vectors **and** metadata |

{{% callout note %}}
**Bedrock Knowledge Bases:** a data source sync (`StartIngestionJob`) processes only added, changed and deleted documents. Trigger it on a schedule or from an event, or use direct ingestion for individual documents.
{{% /callout %}}

###### Event, batch or hybrid

| | Event-driven | Scheduled batch | Hybrid |
|---|---|---|---|
| **Latency** | Seconds | Hours | By priority |
| **Services** | S3 events, EventBridge, DB triggers, Lambda | EventBridge Scheduler, AWS Batch, ECS | Both |
| **Pros** | Fresh, on demand | Predictable, simple errors, cheaper | Balanced |
| **Cons** | Ordering, duplicates, retries | Lag | Coordination, priority queues |
| **Use for** | Prices, regulations, safety | Docs, history | Most production systems |

```mermaid
graph LR
    S["Source change<br/>CDC, webhook, S3 event"] --> E["EventBridge / SQS / Kinesis"]
    E --> W["Step Functions"]
    W --> P["Extract + chunk + embed<br/>Lambda, ECS, EKS"]
    P --> V[("Vectors + metadata")]
    V --> C{"Valid?"}
    C -- "Yes" --> M["CloudWatch + X-Ray"]
    C -- "No" --> R["Roll back / DLQ / alert"]
```

###### Four parts of a maintenance system

| Component | Job |
|---|---|
| **Change detection** | Database logs or triggers, file monitoring, API webhooks, scans |
| **Update** | **Incremental (delta)** for routine work; periodic **full rebuild** to verify consistency |
| **Sync workflow** | Order, retries, rollback across stores |
| **Validation** | Embedding quality, retrieval tests, cross-store consistency |

**Version every embedding** (source version, model, parameters, timestamp) to find stale vectors, roll back and audit. **Prioritise** by importance, access frequency, business value and recency; safety and regulatory content goes first.

###### Reliability toolkit

- **Idempotent** operations, so retries are safe
- **Exponential backoff**, **circuit breakers**, **dead-letter queues**, human escalation
- **Saga** (compensating actions) or two-phase commit across stores; otherwise accept eventual consistency
- Handle **concurrent updates** with conflict resolution
- **Step Functions** (Amazon States Language): parallel, branching, retry and catch, human approval

###### Scheduled refresh tuning

- **Frequency:** match each content type's change rate (hourly to weekly) and adapt from feedback
- **Resources:** run off-peak, throttle, prioritise, pre-scale
- **Batches:** group by model or target; small batches fail and recover faster, large ones are more efficient

###### Hard problems

| Problem | Answer |
|---|---|
| Thousands of updates a minute | Queues, horizontal scaling, back-pressure, graceful degradation |
| Cross-region | Eventual consistency, conflict rules, failover, data residency |
| Many sources | Normalise formats, link related records, per-source alerts |
| Cost | Off-peak batches, embed only what changed, shared resources |

**Metrics:** embedding **age** · retrieval **quality** (precision, recall) · update **latency** (change to searchable) · **consistency** with source.

---

## 🔌Enterprise Integration

{{% callout warning %}}
**Amazon Kendra** is closed to new customers (since 30 July 2026). AWS points new work to **Bedrock Managed Knowledge Base**. Still recognise Kendra in exam questions.
{{% /callout %}}

```mermaid
graph LR
    subgraph SRC["Sources"]
        A["SharePoint, Confluence,<br/>Box, wikis, databases"]
    end
    A --> B["Connectors / API Gateway"]
    B --> C["S3"]
    C --> D["Textract + Comprehend + Lambda"]
    D --> E["Knowledge Base or Kendra"]
    E --> F["GenAI app"]
```

###### Assess sources first

API limits and auth · data formats and metadata · security and compliance · capacity and peak load · freshness and quality.

###### Choose a pattern

| Choice | Option A | Option B |
|---|---|---|
| **Timing** | **Event-driven:** real time, on demand | **Scheduled:** bulk, predictable, easy retries |
| **Direction** | **Push:** source calls your webhook (authenticate, rate limit, validate) | **Pull:** you poll (change detection, incremental fetch) |

###### Who does what

| Service | Role |
|---|---|
| **S3** | Document store, versioning |
| **Textract** | OCR, tables, forms |
| **Comprehend** | Entities, classification |
| **Lambda** | Transform, metadata, query processing |
| **Step Functions** | Orchestration |
| **EventBridge** | Event routing |
| **Kendra** | Intelligent search, connectors |
| **RDS / DynamoDB** | Structured data |
| **CloudWatch / CloudTrail** | Monitoring / audit |

{{< tabs name="Integration details" >}}
{{% tab name="Documents in S3" %}}
- Prefixes: `{environment}/{department}/{document-type}/{yyyy/mm/dd}/`
- Versioning, least-privilege bucket policies, cross-region replication
- Intelligent-Tiering, or lifecycle: Standard → IA (30 days) → Glacier (90) → Deep Archive (365)
- Archived objects need a restore before they can be re-ingested
{{% /tab %}}
{{% tab name="Kendra" %}}
- Enterprise edition, custom field mappings, incremental indexing
- Relevance tuning, custom thesaurus, FAQs, query analytics
- User-context filtering by role and permissions
- Connectors: SharePoint (keeps permissions and metadata), Confluence, Box (webhooks), JDBC databases; custom crawlers for legacy systems
{{% /tab %}}
{{% tab name="Extraction" %}}
1. **Formats:** PDF, Office, scans (Textract)
2. **Structure:** keep hierarchy, tables, links; chunk sensibly
3. **Metadata:** system fields plus NLP-generated
4. **Quality:** monitor, human review for complex or high-value files, feedback loop
{{% /tab %}}
{{% tab name="Query layer (Lambda)" %}}
- Parse and validate → route to the right source → cache
- Format, filter and sanitise, add metadata, merge and rank
- Fallbacks on failure
- Set memory and timeout, reuse connections, cap concurrency
{{% /tab %}}
{{< /tabs >}}

###### Secure access

| Control | Use |
|---|---|
| **IAM** | Least-privilege service roles, cross-account access, permission boundaries, temporary credentials |
| **Cognito** | User sign-in, MFA, SAML / OIDC federation (Active Directory), group-to-role mapping |
| **API Gateway** | IAM, JWT / OAuth or Lambda authorisers; throttling, usage plans, validation, caching |
| **Secrets Manager** | Store and rotate third-party credentials |
| **VPC endpoints + KMS** | Private traffic, encryption |

{{% callout warning %}}
**API keys identify and meter callers; they do not authenticate them.** Use IAM, Cognito or a Lambda authoriser for authorisation.
{{% /callout %}}

###### Production readiness

- **Test:** end to end, load, security, data quality, disaster recovery
- **Operate:** dashboards and SLAs, incident response and self-healing, cost and capacity reviews, runbooks and change control

---

## 🧬 Embedding Models

| Model | Input | Output dimensions |
|---|---|---|
| **Titan Text Embeddings V2** | Up to 8,192 tokens | **256, 512 or 1,024** |
| **Titan Multimodal Embeddings G1** | Text up to 256 tokens, images | **256, 384 or 1,024** (default) |

Cohere Embed and Amazon Nova embeddings are also options.

| Need | Lean towards |
|---|---|
| Legal, technical, specialised | Higher dimensions |
| General support and search | Middle |
| Huge corpus, speed, low cost | Lower |

Always **test with your own data**.

###### Generating embeddings at scale

- **Batch** (Bedrock batch inference, AWS Batch, ECS, Lambda) for backfills; **real time** (direct API) for queries; often both
- Batch requests, run in parallel within throttling limits, cache duplicates
- EventBridge triggers, Step Functions coordinates, track state per document

###### Governance

- **Pin** the model version
- Changing model or dimensions means **re-embedding everything** into a new index
- Switch **blue/green** so you can roll back
- IAM, VPC endpoints, encryption, multi-region failover, CloudWatch + X-Ray, infrastructure as code

---

## 🏢 Case Studies

| Who | Design | Reported result |
|---|---|---|
| **Healthcare provider** | Index per domain (literature 1024, drugs 768, patients 512, guidelines 384 dims), HNSW, specialty sharding, time partitions | p95 under 200 ms, 99.9% availability, 10,000+ users |
| **AnyCompany Financial** | Kendra, Lambda, EventBridge, IAM + Active Directory, multi-region | 70% less research time |
| **AnyCompany Retail** | SharePoint and Confluence → Kendra; S3, Lambda, EventBridge, Comprehend, CloudFront | 85% faster responses, 70% less content effort |

---

## 🆕 Course vs Current AWS

| Course says | As of Dec 2026 |
|---|---|
| DynamoDB vectors come via partners | DynamoDB has **native** vector search |
| Titan V2 takes any size from 256 to 1,024 | Only **256, 512, 1,024** |
| Titan Multimodal takes 128 text tokens | **256** for inference (128 is the fine-tuning caption limit) |
| Kendra for new integrations | **Closed to new customers** |
| `max_connections`, `segment_size` as HNSW tuning | Focus on `m`, `ef_construction`, `ef_search` |

---

## 🎯 Exam Cheats

| If the question says... | Think |
|---|---|
| Least operational overhead RAG | **Bedrock Knowledge Bases** |
| Exact codes or names **and** meaning | **Hybrid search** (OpenSearch) |
| Lowest cost, billions of vectors, infrequent queries | **S3 Vectors** |
| Existing PostgreSQL, joins | **Aurora pgvector** |
| Multi-hop relationships | **Neptune Analytics / GraphRAG** |
| Microseconds, semantic cache | **ElastiCache (Valkey)** |
| Better recall in HNSW | Raise `ef_search` (no rebuild), then `m` / `ef_construction` |
| Restrict results by team or date | **Metadata filtering** |
| Results poor after changing embedding model | Re-embed and re-index |
| Only changed documents | **Incremental sync / CDC** |

###### 📖 Flashcards

<div class="flashcard-container">

{{< flashcard front="**Same model twice?**" >}}
Yes. Documents and queries must use the same embedding model and dimensions.
{{< /flashcard >}}

{{< flashcard front="**Cosine similarity**" >}}
Compares direction, ignores length.
{{< /flashcard >}}

{{< flashcard front="**ANN trade-off**" >}}
Gives up some recall for much faster search.
{{< /flashcard >}}

{{< flashcard front="**S3 object metadata limit**" >}}
User-defined metadata: 2 KB per object.
{{< /flashcard >}}

{{< flashcard front="**Deleted source document**" >}}
Remove its vectors and metadata, or it keeps being retrieved.
{{< /flashcard >}}

{{< flashcard front="**Safe retries**" >}}
Idempotent operations, backoff and a dead-letter queue.
{{< /flashcard >}}

</div>

---

## 📎 Resources

- [Choosing an AWS vector database](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/vector-database-guide.html)
- [S3 Vectors limits](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-limitations.html)
- [Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html)