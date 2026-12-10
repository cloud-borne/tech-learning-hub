---
title: FineTuning
linktitle: 🎛️ FineTuning
type: book
date: "2024-06-17T00:00:00+01:00"
tags:
  - AI
# Prev/next pager order (if `docs_section_pager` enabled in `params.toml`)
weight: 30
---

Teach a model your style, not your facts

<!--more-->
## 🔍 Overview

**Fine-tuning** means continuing to train a pretrained foundation model on **your own examples**, so it behaves the way you want by default: your tone, your format, your task.
 
To really understand it, you need a few building blocks first. Each section below rests on the one before it:
 
```mermaid
graph LR
    A["1. Transformer<br/>how a model reads"] --> B["2. Attention<br/>how words relate"]
    B --> C["3. Encoder vs Decoder<br/>reader vs writer"]
    C --> D["4. Training<br/>how a model learns"]
    D --> E["5. Customization ladder<br/>prompt, RAG, fine-tune"]
    E --> F["6. Fine-tuning<br/>what and which kind"]
    F --> G["7. LoRA<br/>doing it cheaply"]
    G --> H["8. Practice<br/>data, workflow, AWS"]
```
 
| Step | Question it answers | Why the next step needs it |
|---|---|---|
| 1-2 | What is a model made of? | The weights live in these parts |
| 3 | Which kind of model do I have? | It decides what you can tune it for |
| 4 | What does "adjusting weights" mean? | This *is* fine-tuning |
| 5 | Do I even need to fine-tune? | Most problems don't need it |
| 6-7 | How do I fine-tune, and cheaply? | LoRA attaches to the parts from steps 1-2 |
| 8 | How do I do it properly? | Data, evaluation, pitfalls, services |
 
> - 🎓 **Pretraining** is years of general education. 
> - 🎛️ **Fine-tuning** is the on-the-job training for one specific role.
 
---

## 🤖 Transformer
 
A **Transformer** is the design behind almost every modern LLM. It is a **stack of identical blocks**. Text goes in at the bottom, gets refined by each block, and comes out at the top.
 
![How an LLM turns a prompt into the next word](/images/uploads/transformer-pipeline.jpg)

> "The cat didn't cross the street because it was too ___". Who is "it"? The cat (so *tired*, *scared*) or the street (so *wide*, *busy*)? Resolving that is exactly what attention is for.
 
| Stage | What it is | Where the weights are |
|---|---|---|
| **Tokens** | Text split into small chunks (about ¾ of a word each) | None, this is just splitting |
| **Embeddings** | Each token becomes a list of numbers capturing its *meaning*. Similar meanings get similar numbers | A big lookup table of learned numbers |
| **Position** | Extra numbers marking *where* each token sits, because attention alone doesn't know word order | Added to the embeddings |
| **Blocks** | The repeated layers that refine understanding | Attention and feed-forward matrices |
| **Logits and sampling** | Scores for every possible next token, then one is picked | The final layer, plus your sampling settings |
 
Each **block** does two things:
 
1. **Attention:** every word looks at the other words to work out what they mean *in this sentence*.
2. **Thinking step (feed-forward):** each word's understanding is processed and enriched.
 
Early blocks tend to pick up grammar, and later ones pick up meaning and context.
 
{{% callout note %}}
**Tokens** and **embeddings** are the input side. **Logits, temperature, top-p and sampling** are the output side (see the [Prompt Engineering page]({{< ref "/cheatsheets/generativeai/prompts.md" >}})). The Transformer is the middle. Every table of numbers in this picture is part of the model's **weights**, and weights are exactly what fine-tuning adjusts.
{{% /callout %}}
 
---
 
## 👀 Attention

###### Self-Attention
 
**Self-attention** means words look at **other words in the same text** to understand each other.
 
> *"The cat didn't cross the street because **it** was too tired."*
 
What does "it" mean? The cat, not the street. Attention lets "it" score every other word and pay the most attention to the relevant ones.
 
```mermaid
graph LR
    IT["it"] -- strong --> CAT["cat"]
    IT -- weak --> STREET["street"]
    IT -- weak --> TIRED["tired"]
```
 
| "it" looks at... | Attention score |
|---|---|
| cat | 0.70 |
| street | 0.15 |
| tired | 0.10 |
| the | 0.05 |
 
- Scores come from **softmax**, so they are all positive and sum to 1 (the same softmax as in text generation).
- The word then blends in information mostly from the high-scoring words.
- Same word, different neighbours, different meaning: *"deposited money at the **bank**"* vs *"picnic by the river **bank**"*.
 
{{% callout note %}}
**Self vs cross attention:** self-attention stays inside one text. *Cross*-attention is when one text looks at a different one, for example a translation decoder looking at the source sentence.
{{% /callout %}}
 
###### Multi-head attention
 
A sentence has **many kinds of relationships at once**. One attention pass can't focus on all of them, so the model runs **several passes in parallel**. Each is called a **head**.
 
> 🕵️ Think of a team of detectives at the same crime scene. One checks fingerprints, one the timeline, one who was where. Then they pool their findings.
 
```mermaid
graph LR
    A["Sentence<br/>(as embeddings)"] --> H1["Head 1<br/>who refers to whom"]
    A --> H2["Head 2<br/>who did what"]
    A --> H3["Head 3<br/>nearby words"]
    A --> H4["Head N<br/>other patterns"]
    H1 --> M["Combine<br/>all heads"]
    H2 --> M
    H3 --> M
    H4 --> M
    M --> O["Richer understanding<br/>of every word"]
```
 
- **Real-world size:** BERT-base uses **768 numbers per word** and **12 heads**, so each head works on its own **64-number slice**.
- Both encoders and decoders use multi-head self-attention.
 
{{% callout warning %}}
The head "jobs" above are a **teaching analogy**. Nobody assigns them. The model **learns** what each head focuses on during training, and many heads are messy or hard to describe.
{{% /callout %}}
 
---
 
## ⚖️ Encoder vs Decoder
 
| Job | Name | Superpower |
|---|---|---|
| 📖 **Reader** | **Encoder** | Turns text into numbers that capture its *meaning* |
| ✍️ **Writer** | **Decoder** | Generates the next token, over and over |
 
Both use attention. The difference is **who each word is allowed to look at**:
 
- 📖 **Encoder:** every word sees **all** words, before and after it.
- ✍️ **Decoder:** every word sees **only the words before it**. The future hasn't been written yet.
 
For *"I love pizza"* (`●` = can look at, `·` = blocked):
 
```text
  ENCODER (sees everything)         DECODER (sees only the past)
 
           I   love  pizza                   I   love  pizza
  I        ●    ●     ●             I        ●    ·     ·
  love     ●    ●     ●             love     ●    ●     ·
  pizza    ●    ●     ●             pizza    ●    ●     ●
```
 
| | 📖 Encoder | ✍️ Decoder |
|---|---|---|
| **Sees** | The whole text at once | Only what came before |
| **Like** | Fill in a blank: *"The cat didn't cross the street because ___ was too tired"* | Finish a sentence: *"The cat didn't cross the street because it was too ___"* |
| **Output** | Meaning (vectors) | Next token (text) |
| **Best at** | Understanding, searching, classifying | Writing, chatting, coding |
 
###### The Family of Three 🐷🐷🐷
 
```mermaid
graph TD
    T["Transformer design"] --> E["📖 Encoder-only<br/>Understands"]
    T --> D["✍️ Decoder-only<br/>Generates"]
    T --> ED["🔁 Encoder + Decoder<br/>Transforms one text into another"]
```
 
{{< tabs name="Transformer families" >}}
{{% tab name="Encoder + Decoder" %}}
The encoder reads the input, and the decoder writes the output. This was the **original Transformer**, built for translation.
 
- **Examples:** the **original Transformer** (the 2017 translation model that started it all) and **T5** (Google's "text-to-text" model: every task is text in, text out)
- **Jobs:** translation, summarization
 
```mermaid
graph LR
    A["I love pizza"] --> B["📖 Encoder<br/>understands the English"]
    B -- meaning --> C["✍️ Decoder<br/>writes the French"]
    C --> D["J'adore la pizza"]
```

{{% /tab %}}
{{% tab name="Encoder-only" %}}
Reads the whole text and outputs **meaning** (a vector per word). It does not write text.
 
- **Examples:** `BERT` and its relatives (such as `RoBERTa` and `DistilBERT`), plus embedding and reranking models (such as `Cohere Embed` and `Rerank`)
- **Jobs:** semantic search, classification, entity extraction

{{% /tab %}}
{{% tab name="Decoder-only" %}}
Predicts the **next token** repeatedly, seeing only the past.
 
- **Examples:** `Llama`, `Mistral` and GPT-style chat models
- **Jobs:** chat, writing, code, summaries
- `Claude` and `Nova` are generally described the same way, but their providers don't publish full architecture details, so treat that as common understanding rather than a spec.
{{% /tab %}}
{{< /tabs >}}
 
###### ↔️ The bidirectional encoder (BERT)
 
**Bidirectional** means the model uses context on the **left and right** of a word.
 
> *"I sat on the **bank** of the river."* The clue ("river") comes **after** "bank". A decoder processing "bank" can't see it yet. An encoder can.
 
```text
Left to right only (decoder style):
 
  I → sat → on → the → [bank] ← bank of what? money? river? unclear
 
Both directions (encoder style):
 
  I → sat → on → the → [bank] ← of ← the ← river ← river = clear
```
 
**BERT** = **B**idirectional **E**ncoder **R**epresentations from **T**ransformers. It trains by **filling in masked words**:
 
```mermaid
graph LR
    A["The cat didn't cross the street because [MASK] was too tired"] --> B["📖 Bidirectional<br/>Encoder"]
    B --> C["Guess: it"]
```
 
- The hidden word is the answer, so no human labels are needed. This is **self-supervised**, like next-word prediction.
- **Output:** one **vector per word**, reflecting its meaning *in context*. "bank" in *river bank* and *bank account* get different vectors.
- **Used for:** semantic search and RAG (embeddings), classification, extraction.
 
| | ✍️ Decoder | 📖 Bidirectional encoder |
|---|---|---|
| **Training game** | "Finish the sentence" | "Fill in the blank" |
| **Example** | *The capital of France is ___* | *The ___ of France is Paris* |
| **Context** | Left only | Left **and** right |
| **Result** | Good at writing | Good at understanding |
 
{{% callout warning %}}
**It is not two models.** A bidirectional encoder is a **single** Transformer whose attention can see the whole sentence at once (no mask). It is not a forward model plus a backward model glued together.
{{% /callout %}}
 
###### Inference parameters only matter for decoders
 
| Setting | Applies to |
|---|---|
| Temperature, top-k, top-p, stop sequences | ✍️ **Decoders** (they pick the next token) |
| Same settings | ❌ **Embedding models** (they output a vector, with no sampling) |
 
---
 
## 🧠 How a model learns
 
Fine-tuning is just *more training*, so you need to know what training is.
 
###### The training loop
 
```mermaid
graph LR
    A["Show an example"] --> B["Model predicts<br/>the next token"]
    B --> C["Compare with the<br/>real answer: the loss"]
    C --> D["Nudge the weights<br/>to reduce the loss"]
    D --> A
```
 

Take the running example. The training text says:
 
> *The cat didn't cross the street because it was too* **tired**
 
Here is what happens in one training step:
 
1. 🙈 **Hide the answer.** The model only sees the words *before* "tired".
2. 🎲 **Predict.** It gives a probability to every possible next word (*tired*, *scared*, *wide*, *busy*, ...).
3. 🔍 **Check the real answer.** We look at just one number: the probability the model gave to the word that really came next, **"tired"**.
4. 📏 **Measure the loss.** The loss is how *surprised* the model was. Little probability on the right word means a big loss.
5. 🔧 **Nudge the weights.** They are adjusted slightly so that next time "tired" gets a higher probability in this context. A bigger loss means a bigger nudge.
 
Three possible outcomes for step 3:
 
| Probability the model gave to "tired" | How the model "felt" | Loss (about) | Size of the nudge |
|---|---|---|---|
| **0.80** | Confident, and right | 0.22 (low 🙂) | Tiny, it was nearly right |
| **0.40** | Unsure | 0.92 (medium 😐) | Moderate |
| **0.02** | Surprised, it had almost ruled "tired" out | 3.91 (high 😬) | Big, it was badly wrong |
 
> 💡 **Rule of thumb:** the lower the probability on the *correct* word, the higher the loss. You don't need to compute it.
 
{{% callout note %}}
Even a well-trained model won't put all its probability on one word here, because *scared*, *wide* and *busy* are plausible too. That is why the odds in the pipeline picture are spread out, and why sampling settings like temperature matter.
{{% /callout %}}
 
Repeat that across billions of examples and the weights gradually encode grammar, facts and skills.
 
###### Training vs Inference
 
| | **Training** (and fine-tuning) | **Inference** (normal use) |
|---|---|---|
| **Weights** | **Adjusted** 🔥 | **Frozen** ❄️ (only read) |
| **Goal** | Reduce the loss | Produce an answer |
| **Cost** | High, needs lots of memory and compute | Much lower |
| **Who does it** | Provider (pretraining), or you (fine-tuning) | Everyone |
 
###### The life of a Model 
 
A model you chat with has usually been through several training stages. Fine-tuning is **one more stage on the end**:
 
```mermaid
graph LR
    A["1. Pretraining<br/>learn language from huge raw text"] --> B["2. Instruction tuning<br/>learn to follow requests"]
    B --> C["3. Preference tuning<br/>learn which answers people prefer"]
    C --> D["4. Your fine-tuning<br/>learn your task and style"]
```
 
| Stage | Data | Result |
|---|---|---|
| **Pretraining** | Huge amounts of raw text | A **base model** that completes text but doesn't follow instructions well |
| **Instruction tuning** (supervised fine-tuning) | Instruction and response examples | An **instruct or chat model** |
| **Preference tuning** (for example RLHF or DPO) | Better vs worse response comparisons | More helpful, safer behavior |
| **Your fine-tuning** | Your curated examples | A specialist for your task |
 
> 💡 **Transfer learning:** fine-tuning works because the model already knows language. You aren't teaching it English, only your specific job, which is why a few hundred good examples can be enough.
 
{{< accordion "Why is training so much more expensive than using a model?" >}}
During inference the GPU only needs to **hold the weights**. A 7B-parameter model at 2 bytes per weight is about **14 GB**.
 
During training it must also hold:
 
- **Gradients:** one per weight
- **Optimizer states:** extra bookkeeping per weight
- **Intermediate results** for the examples in the batch
 
That adds up to **several times** the size of the model itself. This is the main reason full fine-tuning of large models is costly, and the reason techniques like **LoRA** exist.
{{< /accordion >}}
 
---
 
## 🎛️ Fine-tuning 

What you tune and how?
 
###### 1. Which model do you fine-tune?
 
The `Family of Three` decides the job:
 
| Family | Output | Fine-tune it for... |
|---|---|---|
| ✍️ **Decoder-only** (Llama, Mistral, GPT-style chat models) | Next token (text) | Tone, format, chat and writing behavior, code, structured output |
| 📖 **Encoder-only / bidirectional** (BERT-style, embedding models) | Meaning vectors | Classification (a small "head" is added on top that outputs labels), domain-specific search and embeddings |
| 🔁 **Encoder + decoder** (T5) | Text from text | Translation, summarization |
 
###### 2. Types of customization
 
{{< tabs name="Customization types" >}}
{{% tab name="Supervised fine-tuning" %}}
Train on **labeled input and output pairs** showing exactly what a great response looks like.
 
- **Teaches:** tone, structure, task behavior
- **Data:** hundreds to a few thousand curated examples
- **Example:** support replies in your brand voice that always return valid JSON

  ```json
  {"prompt": "What is the meaning of life?", "completion": "The meaning of life is 42."}
  {"prompt": "Who was the best Dr. Who?", "completion": "Matt Smith in Series 5 was the best, and anyone who says otherwise is wrong."}
  {"prompt": "Is Dr. Who better than Star Trek?", "completion": "Blasphemer! Star Trek changed the world like no other science fiction has."}
  ```

{{% /tab %}}
{{% tab name="Continued pre-training" %}}
Keep training on **raw, unlabeled domain text** so the model absorbs the vocabulary and style of a field.
 
- **Teaches:** domain language (legal, medical, internal jargon)
- **Data:** lots of unlabeled text
- **Not for:** teaching specific task behavior, and not a freshness fix

  ```json
  {"input": "Pitch is how high or low a sound seems, and it is determined by the frequency of the vibration, measured in hertz (Hz). Western music names pitches with the first seven letters of the alphabet, A B C D E F G, and then the letters repeat. The distance between one note and the next note with the same letter name is an octave, and moving up an octave doubles the frequency. Standard concert pitch tunes the A above middle C (A4) to 440 Hz, so the A one octave lower is 220 Hz and the A one octave higher is 880 Hz."}
  {"input": "A semitone, also called a half step, is the smallest interval in common Western tuning. On a piano it is the distance between any two adjacent keys, black or white. A whole tone, or whole step, equals two semitones. An octave contains 12 semitones. Because there is no black key between E and F or between B and C, those two pairs of white keys are natural half steps."}
  {"input": "Accidentals change the pitch of a written note. A sharp raises a note by one semitone, a flat lowers it by one semitone, and a natural cancels an earlier sharp or flat. A double sharp raises a note by two semitones and a double flat lowers it by two. Notes that sound the same but have different names, such as C# and Db, are called enharmonic equivalents in equal temperament, and the correct spelling depends on the key and the harmony."}
  ```

{{% /tab %}}
{{% tab name="Preference tuning" %}}
Train on pairs of **better vs worse responses** (methods such as DPO) so the model leans toward the preferred style.
 
- **Teaches:** which kind of answer people prefer
- **Data:** a prompt with a chosen and a rejected response
{{% /tab %}}
{{% tab name="Reinforcement fine-tuning" %}}
Instead of labeled pairs, you define **reward functions** that score response quality, and the model learns from that feedback.
 
- **Teaches:** behavior judged by a score (correct, helpful, within rules)
- **Fits when:** you have clear success criteria but limited labeled data
{{% /tab %}}
{{% tab name="Distillation" %}}
A large **teacher** model generates high-quality responses for your prompts, and a smaller **student** model is fine-tuned on them.
 
- **Teaches:** the student to approach the teacher's quality on *your* task
- **Win:** a smaller, faster, cheaper model for production
{{% /tab %}}
{{< /tabs >}}
  
###### 3. Full vs parameter-efficient fine-tuning
 
As explained earlier `Fine-Tuning` involves updating every weight, gradients and optimizer states in memory, and produces a full new copy of the model.
 
| | **Full fine-tuning** | **Parameter-efficient (PEFT)** |
|---|---|---|
| **Trains** | All weights | A small add-on |
| **Memory and cost** | High 🔥 | Much lower |
| **Output** | A full new model copy | A small adapter |
| **Typical data size** | Larger datasets | Smaller datasets |
| **Best for** | Deep changes, lots of data | Most task and style tuning |
 
###### 4. LoRA (Low-Rank Adaptation)
 
**Freeze** the original weights and train a **tiny add-on** instead.
 
> 📘 The model is a printed textbook. Full fine-tuning is **reprinting the book**. LoRA is **sticky notes** on the pages.
 
```mermaid
graph LR
    X["Input"] --> W["❄️ Original weights W<br/>frozen, never changed"]
    X --> A["🔥 Adapter A<br/>squeeze down to r"]
    A --> B["🔥 Adapter B<br/>expand back up"]
    W --> P["Add together"]
    B --> P
    P --> Y["Output"]
```
 
The input takes **two paths**. The original path is untouched, the small adapter path learns the adjustment, and the results are added.
 
Inside a Transformer, many weights are big grids of numbers (matrices), such as the attention matrices from section 2. Say one is **4096 × 4096**, about **16.8 million** numbers. LoRA bets that the useful change is simple, so it learns **two skinny matrices** instead:
 
| | Shape | Numbers |
|---|---|---|
| Original matrix **W** (frozen) | 4096 × 4096 | 16,777,216 ❄️ |
| Adapter **A** | 4096 × **8** | 32,768 🔥 |
| Adapter **B** | **8** × 4096 | 32,768 🔥 |
| **Total trained** | | **65,536 (about 0.4%)** |
 
That **8** is the **rank** (`r`), the "low rank" in the name. It sets how complex a change the adapter can learn.
 
{{< accordion "What does 'low rank' mean?" >}}
A **low-rank** grid follows a simple pattern, so it can be rebuilt from a short column and a short row:
 
```text
   column × row  =  full grid
 
   [1]                  [ 4   5   6 ]
   [2]  ×  [4 5 6]  =   [ 8  10  12 ]
   [3]                  [12  15  18 ]
 
   6 numbers describe all 9 cells
```
 
Scale that up to 4096 × 4096 and the savings are huge.
 
- `r = 4` or `8`: small, cheap, often enough
- `r = 64` or higher: more capacity, more to train and store
 
Training usually starts with the adapter's output at **zero**, so on day one the model behaves *exactly* like the base model and only gradually shifts as it learns.
{{< /accordion >}}
 
###### Why teams like LoRA
 
- 💾 **Small output:** adapters are megabytes, not a full 14 GB copy (for a 7B model)
- 🔁 **Swappable:** one frozen base model with many adapters (support tone, legal tone, marketing voice)
- 🧬 **Mergeable:** an adapter can be merged into the base afterward, so there is no extra work at inference
- 🔗 **Tied to one base:** an adapter only works with the base model it was trained on
 
```mermaid
graph LR
    BASE["❄️ One frozen base model"] --> S["Support-reply adapter"]
    BASE --> L["Legal-tone adapter"]
    BASE --> M["Marketing-voice adapter"]
```
 
---
 
## ☁️ On AWS
 
###### Amazon Bedrock: managed customization
 
Fully managed. You supply data in S3, choose a supported model, and run a customization job. No servers to size.
 
| Method | Data | Notes |
|---|---|---|
| **Supervised fine-tuning** | Labeled prompt and response pairs | The classic option |
| **Continued pre-training** | Unlabeled domain text | For selected models |
| **Reinforcement fine-tuning** | Reward functions rather than labeled pairs | For selected models |
| **Distillation** | Your prompts, with a teacher model generating responses | Student model gets fine-tuned |
 
- 💰 **Training cost:** based on the tokens in your training data × the number of epochs, plus a monthly **storage** charge per custom model.
- ⚡ **Running a customized model requires Provisioned Throughput.**
- 🔒 AWS states that your training data isn't used to improve services and isn't shared with third-party model providers.
- 🧩 Supported methods and models vary by Region. Amazon Nova, for example, offers supervised fine-tuning in Bedrock, with additional methods (continued pre-training, reinforcement fine-tuning, distillation, PEFT or full options) available through SageMaker.
 
###### Amazon SageMaker: full control
 
You pick instances, bring your own training code and containers, and control hyperparameters.
 
- 🪶 Use **LoRA/PEFT** with your own code (for example the open-source Hugging Face PEFT library)
- 📦 **JumpStart:** catalog of pretrained models to deploy or fine-tune
- 🧱 **HyperPod:** resilient clusters for large-scale training
- ⚙️ **Trainium** chips for training (needs the Neuron SDK, no CUDA code)
- 🔁 **Pipelines + Model Registry:** automate, version and approve models
 
{{% callout warning %}}
**Don't assume details, check the docs for your model:**
 
- Don't assume a given Bedrock job uses LoRA internally.
- **Custom Model Import** supports limited architectures and formats. Check whether a LoRA adapter must be merged first.
- Training format, availability, evaluation, deployment options and cost all depend on the selected model and Region.
{{% /callout %}}
 
###### Bedrock vs SageMaker for fine-tuning
 
| | **Bedrock** | **SageMaker** |
|---|---|---|
| Effort | Low, managed jobs | Higher, you write and run training |
| Control | Limited to offered methods and settings | Full (algorithms, instances, code) |
| Infrastructure | Serverless | You choose instances |
| Pricing | Tokens × epochs, plus storage; Provisioned Throughput to run | Per instance hour |
| Pick it when | The model and method you need are offered | You need a model Bedrock lacks, or deeper control |
 
> **Rule of thumb:** **start with Bedrock.** Move to SageMaker when you need unsupported models, deeper customization, or control over hosting.
 
> **Exam-style shortcuts:**
> - *Teach tone, format or task behavior* → **fine-tuning**
> - *Needs current or private facts* → **RAG**
> - *Fine-tuning data is* **labeled** (input + output); *continued pre-training data is* **unlabeled**
> - *Run a customized Bedrock model* → **Provisioned Throughput**
> - *Cheap fine-tuning without retraining all weights* → **LoRA / PEFT**
> - *Smaller, cheaper model that mimics a bigger one* → **distillation**
> - *Understand or search text, embeddings* → **encoder-style**; *generate text* → **decoder-style**
> - *Create labeled datasets* → **SageMaker Ground Truth**
> - *MLOps and versioning* → **SageMaker Pipelines + Model Registry**
 
---
 
## 🔚 Summary
 
```mermaid
graph TD
    Start["What do you need?"] --> Q1{"Current or private<br/>facts?"}
    Q1 -- Yes --> RAG["RAG<br/>Bedrock Knowledge Bases"]
    Q1 -- No --> Q2{"Tone, format or<br/>task behavior?"}
    Q2 -- Yes --> Q3{"Need full control<br/>or an unsupported model?"}
    Q3 -- No --> BR["Bedrock fine-tuning<br/>then Provisioned Throughput"]
    Q3 -- Yes --> SM["SageMaker<br/>LoRA / PEFT or full"]
    Q2 -- No --> Q4{"Cheaper smaller model?"}
    Q4 -- Yes --> DIS["Distillation"]
    Q4 -- No --> CPT["Prompting first,<br/>then continued pre-training"]
```
 
---
 
## ⚡ Quick reference
 
| Term | One-liner |
|---|---|
| **Token** | A small chunk of text (about ¾ of a word) |
| **Embedding** | A list of numbers capturing a token's meaning |
| **Transformer** | A stack of blocks using attention |
| **Self-attention** | Words look at other words in the same text |
| **Multi-head** | Several attention passes in parallel, each learning a different pattern |
| **Encoder** | Sees everything, outputs meaning |
| **Decoder** | Sees only the past, outputs the next token |
| **Bidirectional** | Uses left **and** right context |
| **BERT** | Bidirectional encoder trained by filling masked words |
| **Weights** | The model's learned numbers, where its knowledge lives |
| **Loss** | How wrong a prediction was |
| **Pretraining** | Provider trains a model on a huge dataset, expensive and done once |
| **Instruction tuning** | Supervised training that teaches a model to follow requests |
| **Fine-tuning** | Further training on your examples, so the model's behavior is adjusted |
| **Continued pre-training** | More training on raw, unlabeled domain text |
| **Reinforcement fine-tuning** | Learning from reward scores instead of labeled pairs |
| **Distillation** | Teacher model generates data, student model learns from it |
| **PEFT** | Train only a small part (parameter-efficient fine-tuning) |
| **LoRA** | Frozen weights plus small low-rank adapters |
| **Rank (`r`)** | How much capacity the adapter has |
| **Quantization** | Storing weights with fewer bits to save memory |
| **QLoRA** | LoRA on a quantized (compressed) base model |
| **Epoch** | One full pass over the training data |
| **Overfitting** | Memorizes training examples, fails on new ones |
| **Catastrophic forgetting** | Loses general abilities after tuning |
| **Held-out test set** | Data never used in training, for an honest score |
| **Provisioned Throughput** | Reserved capacity, required to run a customized Bedrock model |
 
## ✅ Remember
 
- [x] **Transformer** = stack of blocks, each with **attention** + a **thinking step**
- [x] **Multi-head** attention = many viewpoints in parallel, **learned** not assigned
- [x] **Encoder** = reads everything → **meaning vectors**. **Decoder** = sees only the past → **next token**
- [x] Weights are **adjusted** in training and **frozen** at inference
- [x] Fine-tuning changes **behavior** (tone, format, task), not **fresh facts**
- [x] Try **prompting → RAG → fine-tuning**, in that order
- [x] **Quality of data** matters more than quantity
- [x] Always **split** data and keep a **held-out test set**
- [x] Beat a **well-prompted base model**, or don't bother
- [x] **LoRA** trains small adapters and leaves the base weights frozen
- [x] Watch **validation loss** to catch overfitting
- [x] **Validate outputs** in your app, since tuning guarantees nothing
- [ ] Fine-tune to keep facts up to date (use RAG!)
- [ ] Skip the baseline and the test set
- [ ] Expect a bidirectional encoder to write long text
 
---
 
## 📖 Last-Minute Flashcards
 
<details>
<summary>What's the "self" in self-attention?</summary>
Words attend to other words within the same text, rather than to a different text.
</details>
 
<details>
<summary>Why use multiple attention heads?</summary>
A sentence has many kinds of relationships at once. Several heads track different patterns in parallel, then combine them.
</details>
 
<details>
<summary>What is the only structural difference between encoder and decoder attention?</summary>
The decoder masks the future. Each token can only look at earlier tokens, while an encoder token can look at all of them.
</details>
 
<details>
<summary>What does "bidirectional" mean in BERT?</summary>
Each word is understood using the words on its left and its right, inside a single Transformer with no mask.
</details>
 
<details>
<summary>Why can't an encoder-only model write a long essay?</summary>
Encoders produce meaning (vectors) rather than running a next-token prediction loop. They are built to understand text, not continue it.
</details>
 
<details>
<summary>Does temperature affect an embedding model?</summary>
No. Temperature changes how the next token is sampled, and embedding models don't sample tokens.
</details>
 
<details>
<summary>Why is pretraining "self-supervised"?</summary>
The right answer (the next or masked word) comes from the text itself, so no human labels are needed.
</details>
 
<details>
<summary>Does fine-tuning change a model's weights?</summary>
Yes. Full fine-tuning adjusts them, while LoRA freezes the originals and trains small adapter weights.
</details>
 
<details>
<summary>Fine-tuning or RAG for answering questions about last week's policy change?</summary>
RAG. Fine-tuning isn't a dependable way to keep frequently changing facts current.
</details>
 
<details>
<summary>What data does supervised fine-tuning need versus continued pre-training?</summary>
Fine-tuning needs labeled input and output examples. Continued pre-training uses unlabeled domain text.
</details>
 
<details>
<summary>Why is LoRA cheaper than full fine-tuning?</summary>
It trains only a tiny fraction of the parameters, so it needs less GPU memory, and each task produces a small adapter instead of a full model copy.
</details>
 
<details>
<summary>What does "rank" control in LoRA?</summary>
The adapter's size and capacity. Higher rank can learn more complex changes but costs more to train and store.
</details>
 
<details>
<summary>What is QLoRA?</summary>
LoRA applied to a base model that has been quantized (compressed to fewer bits) to use less memory, lowering the hardware needed even further.
</details>
 
<details>
<summary>Training loss keeps falling but validation loss rises. What's happening?</summary>
Overfitting. The model is memorizing training examples. Fix with fewer epochs, more varied data, or a lower rank.
</details>
 
<details>
<summary>What is catastrophic forgetting?</summary>
The model loses general abilities it had before fine-tuning. Lower learning rates and PEFT methods help, and regression tests catch it.
</details>
 
<details>
<summary>Why compare against a well-prompted base model?</summary>
If a better prompt gives the same result, fine-tuning adds cost and maintenance without benefit.
</details>
 
<details>
<summary>What do you need to run a customized Bedrock model?</summary>
Provisioned Throughput.
</details>
 
<details>
<summary>How is Bedrock fine-tuning training charged?</summary>
By tokens in the training data multiplied by epochs, plus monthly storage per custom model.
</details>
 
<details>
<summary>What is distillation?</summary>
A larger teacher model generates responses to your prompts, and a smaller student model is fine-tuned on them, giving a cheaper, faster model for your task.
</details>
 
<details>
<summary>Does fine-tuning guarantee valid JSON or correct answers?</summary>
No. It encourages a format or tone, so validate outputs in your application.
</details>
 
