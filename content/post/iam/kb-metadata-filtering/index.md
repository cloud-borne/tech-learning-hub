---
title:  "How To secure a Knowledge Base with Tags and Metadata"
subtitle: 🔐 KB Filtering

# Summary for listings and search engines
summary: 🔐 KB Filtering

# Link this post with a project
projects: []

# Date published
date: "2026-12-24T00:00:00Z"

toc: true

# Date updated
lastmod: "2026-12-24T00:00:00Z"

# Is this an unpublished draft?
draft: false

# Show this page in the Featured widget?
featured: false

# Featured image
# Place an image named `featured.jpg/png` in this page's folder and customize its options here.
image:
  caption:
  focal_point: "Center"
  placement: 1
  preview_only: false

authors:
- admin

tags:
- IAM
- S3
- AWS
- Bedrock

categories:

---

Protect the protected file and the search results

<!--more-->

## Overview

Two HR documents in S3. An **employee** may see only the internal one.

```mermaid
graph LR
    D["Documents in S3"] -- "sync" --> V[("Knowledge Base")]
    U["Employee role"] -- "open file: IAM checks TAG" --> D
    T["Test window"] -- "search: filter checks METADATA" --> V
```

| File | Object tag (protects the file) | Sidecar metadata (filters search) |
|---|---|---|
| `leave.txt` | `classification=internal` | `"classification": "internal"` |
| `salary.txt` | `classification=confidential` | `"classification": "confidential"` |

{{% callout note %}}
**Before you start:** sign in with an IAM user or role, **not root**, with admin rights in a practice account. Use one Region for everything. These resources can cost money, so clean up at the end.
{{% /callout %}}

---

{{% stepper %}}
<div class="step">
  
  ## 📄 Prepare the files

  Create these four files on your computer:

  `leave.txt`
  ```text
  Parental leave policy: eligible employees receive 16 weeks of paid parental leave.
  ```
  `salary.txt`
  ```text
  Salary bands: Band A is 50,000 to 65,000. Band B is 66,000 to 85,000.
  ```
  `leave.txt.metadata.json`
  ```json
  { "metadataAttributes": { "classification": "internal" } }
  ```
  `salary.txt.metadata.json`
  ```json
  { "metadataAttributes": { "classification": "confidential" } }
  ```

</div>
<div class="step">

  ## 🪣 Upload to S3

  1. Open **S3** and choose **Create bucket**. Give it a unique name, for example `hr-docs-<your-initials>-2026`. Keep **Block all public access** on.
  2. Open the bucket, choose **Create folder**, and name it `hr`.
  3. Inside `hr`, choose **Upload** and add `leave.txt`. Expand **Properties**, find **Tags**, add key `classification` and value `internal`, then upload.
  4. Upload `salary.txt` the same way with the value `confidential`.
  5. Upload both `.metadata.json` files. They need no tags.

  The sidecar files must sit in the **same folder** as their documents, with the full file name plus `.metadata.json`.

</div>
<div class="step">

  ## 🧠 Create the Knowledge Base

Here we would use a **Managed** Knowledge Base; AWS runs the vector store for you.
 
1. Open **Amazon Bedrock**, then **Knowledge Bases**.
2. Choose **Create Managed Knowledge Base**.
3. Name it `hr-kb` and let the console create a new service role.
4. Leave the embedding model on **Managed** (default). You cannot change this choice later.
5. Add **Amazon S3** as the data source and select the S3 URI. If you see a **metadata files prefix** setting, leave it empty so the sidecar files are detected next to the documents.
6. Create the Knowledge Base.
7. In the **Data source** section, select the source and choose **Sync**. Wait until it completes. Check that no files failed, and that the sync details count your metadata files, if shown.
 
{{% callout note %}}
Choose a **customer-managed** vector store instead if you want to practise picking the embedding model, dimensions and vector store, for example S3 Vectors.
{{% /callout %}}

</div>
<div class="step">

  ## 🎮 Retrieve in the test window

  The Knowledge Base **test window** is the playground for retrieval.

  1. Select `hr-kb` and choose **Test** button.
  2. Pick **Standard retrieval only**, so you see the raw chunks.
  3. Open the configurations icon and expand Filters. 
  {{% callout note %}} 
  Type string values then press Enter to add the filter. 
  {{% /callout %}}
  4. Run each test below, using the questions: 
  - `What are the salary bands?`
  - `How many weeks of parental leave do employees get?`

  | Test | Filter to enter | Expected result |
  |---|---|---|
  | No filter | none | Both chunks can appear |
  | Act as employee | `classification = internal` | Only the leave chunk, **no salary data** |
  | Act as HR manager | `classification = internal OR classification = confidential` (add both, then switch the operator to OR) | Both chunks can appear |

  Expand a result's details to see its source file and metadata.

  {{% callout note %}}
  The employee search still returns the leave chunk. A filter limits **which chunks can be searched**. It doesn't promise that they answer the question.
  {{% /callout %}}

  {{% callout warning %}}
  Here **you** type the filter, to simulate an application. In a real app, the backend adds it from the user's signed-in identity. Users must not be able to edit it.
  {{% /callout %}}

</div>
<div class="step">

  ## 🔒 Test the file lock

  ###### Create the policy

  In **IAM**, choose **Policies**, **Create policy**, open the **JSON** tab, paste this (replace `YOUR-BUCKET`), and name it `hr-employee-read`.

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      { "Effect": "Allow", "Action": "s3:ListAllMyBuckets", "Resource": "*" },
      {
        "Effect": "Allow",
        "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
        "Resource": "arn:aws:s3:::YOUR-BUCKET"
      },
      {
        "Effect": "Allow",
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::YOUR-BUCKET/hr/*",
        "Condition": {
          "StringEquals": { "s3:ExistingObjectTag/classification": "internal" }
        }
      }
    ]
  }
  ```

  ###### Create the role and try it

  1. In **IAM**, choose **Roles**, **Create role**, **AWS account**, **This account**.
  2. Attach `hr-employee-read` and name the role `hr-employee`.
  3. From the account menu, choose **Switch role** and enter your account ID and `hr-employee`.
  4. In S3, open the bucket's `hr` folder. Select `leave.txt` and choose **Open**: it works.
  5. Do the same with `salary.txt`: you get **Access Denied**.
  6. **Switch back** to your own identity.

</div>
<div class="step">

  ## 🔄 Make the leave policy confidential

  Change **both** labels.

  1. In S3, open `leave.txt`, go to **Properties** -> **Tags** -> **Edit**, and set `classification` to `confidential`.
  2. On your computer, change `leave.txt.metadata.json` to say `confidential`, then upload it again to `hr/`.
  3. **Before syncing**, run the employee filter in the KB test window. The leave chunk **still appears**: search has the old label.
  4. Choose **Sync** on the data source and wait for it to finish.
  5. Run the employee filter again. The leave chunk is **gone**.

  | Moment | Employee opens file | Employee filter finds chunk |
  |---|---|---|
  | Tag changed only | ❌ Blocked | ⚠️ Yes, a leak |
  | Sidecar uploaded, not synced | ❌ Blocked | ⚠️ Yes, a leak |
  | After sync | ❌ Blocked | ✅ No |

</div>
<div class="step">

  ## 🧹 Clean up

  1. Delete the Knowledge Base.
  2. In S3, check **Vector buckets** and delete the one created for this lab, if it remains.
  3. Empty and delete the document bucket.
  4. Delete the `hr-employee` role, the `hr-employee-read` policy and the Knowledge Base service role.

</div>
{{% /stepper %}}

## ✅ Remember

- **Object tag** → who can open the **file**
- **Sidecar metadata + filter** → what **search** can return
- A changed sidecar needs a **sync**



