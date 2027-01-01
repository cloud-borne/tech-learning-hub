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

Learn RAG by building a study assistant from our own notes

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

###### How Study Buddy grows

```mermaid
graph LR
    A["Foundations<br/>Labs 0 to 2<br/>setup, embeddings,<br/>RAG by hand"] --> B["Go managed<br/>Labs 3 to 6<br/>crawl, Knowledge Base,<br/>APIs, LangChain.js"]
    B --> C["Trust it<br/>Labs 7 and 8<br/>evaluation,<br/>guardrails"]
    C --> D["Improve it<br/>Labs 9 to 14<br/>chunking, rerank,<br/>refresh, flows"]
```

---

## Lab 0: Setup
[Setup, our notes and a test set]({{< ref "/project/study-buddy/lab-0/_index.md" >}})
## Lab 1: Search by Meaning
[Search by meaning]({{< ref "/project/study-buddy/lab-1/_index.md" >}})
## Lab 2: RAG from scratch
[RAG from scratch]({{< ref "/project/study-buddy/lab-2/_index.md" >}})
## Lab 3: Knowledge Base
[Knowledge base over our website]({{< ref "/project/study-buddy/lab-3/_index.md" >}})
## Lab 4: RetrieveAndGenerate
[RetrieveAndGenerate]({{< ref "/project/study-buddy/lab-4/_index.md" >}})

---

## 🧹 Cleanup

Labs 0 to 2 create **no billable cloud resources**: only local files and a few model calls. They do create an IAM policy and a user (or an SSO permission set), which cost nothing. When we are completely done, delete the user's **access key** first (`aws iam delete-access-key`), then the user and the policy, or remove the SSO assignment. From Lab 3 on, each lab ends with an explicit cleanup list (vector stores, knowledge bases, Lambda functions, EventBridge rules, S3 buckets). Delete things the same day.
