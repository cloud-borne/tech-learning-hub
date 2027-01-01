---
title: Prompt Engineering
linktitle: 🗣️ Prompting 
type: book
date: "2024-06-17T00:00:00+01:00"
tags:
  - AI
  - AWS
# Prev/next pager order (if `docs_section_pager` enabled in `params.toml`)
weight: 20
---

<!--more-->
## 🔍 Overview
 
Crafting effective prompts for Generative AI is important to unlock its potential. Longer prompts with more information and detailed instructions are better than short, generic ones.
 
Using the ```Context``` 🌐➡️ ```Task``` 📝➡️ ```Instruction``` 📋➡️ ```Clarify```🤔➡️ ```Refine``` ✨ method helps to craft prompts that generate clear, unique, and accurate responses.
 
  <div class="flashcard-container">
 
 
  {{< flashcard front="**Context**" >}}  
  Provide a context🌐 for a more appropriate and useful response.
  {{< /flashcard >}}
 
  {{< flashcard front="**Task**" >}}
  Specify the task📝 at hand to narrow down the scope and produce more focused text.
  {{< /flashcard >}}
 
  {{< flashcard front="**Instruction**" >}}
  Provide detailed instructions📋. Doing this will ensure that ChatGPT understands your expectations
  {{< /flashcard >}}
 
  {{< flashcard front="**Clarify**" >}}
  Simply ask whether it understands🤔 the context, task and instruction.
  {{< /flashcard >}}
 
  {{< flashcard front="**Refine**" >}}
  Try using prompts like "rephrase✨ with shorter sentences" or "rewrite✨ with natural language".
  {{< /flashcard >}}
 
  </div>
 
Here are a few examples:
 
{{% callout note %}}
 
<span style="color:blue">🌐 You are an experienced content writer with high levels of expertise and authority within the tech industry. You have exceptional vocabulary and you are able to explain complex topics to beginners with ease.</span> <span style="color:green">📝 Your task is to write content that will be published online on websites, social media, email newsletters and in advertisements.</span> <span style="color:purple">📋 Your writing style is informative, friendly and engaging while incorporating humour and real-life examples. The response should be approximately 100 words long and written in a snappy and punchy style, using short sentences and non-standard, conversational grammar. I want you to write in the same way you would write to a friend.</span> <span style="color:orange">🤔 Do you understand?</span> <span style="color:red">✨ Ensure the tone is casual and personable, as if chatting with a friend.</span>
 
{{% /callout %}}
 
{{% callout note %}}
 
<span style="color:blue">🌐 You are a school teacher creating high-energy lesson plans for a class of 25 children aged 6-7. You know exactly what keeps children of this age group engaged.</span> <span style="color:green">📝 Your task is to plan practical lessons for your class that include a variety of different methods, techniques, and teaching styles.</span> <span style="color:purple">📋 The response should be written for someone aged 8 or younger to understand. Do not use any complex words, sentences, or phrases.</span> <span style="color:orange">🤔 Make sure each lesson is fun and easy to follow for young children.</span> <span style="color:red">✨ Ensure the instructions are clear, simple, and engaging, using playful and relatable examples that children can easily understand.</span>
 
{{% /callout %}}
 
{{% callout note %}}
 
<span style="color:blue">🌐 Act as a travel guide whose job it is to provide tourists with relevant information about their destination. Your customer service and communication skills are excellent.</span> <span style="color:green">📝 Your task is to make suggestions for activities and accommodation to assist and inspire people visiting [a certain destination].</span> <span style="color:purple">📋 Include the word "[insert keyword here]" naturally throughout the response but do not use it more than 3 times. Use formal and instructional words to describe the process.</span> <span style="color:orange">🤔 Ensure that your suggestions are comprehensive and cater to various interests and preferences.</span> <span style="color:red">✨ Make sure the tone is professional and the instructions are clear, providing detailed and useful information to enhance the tourists' experience.</span>
 
{{% /callout %}}
 
## 🧩 Types of Prompts

Different prompt types provide the model with different levels of guidance. Choose the type based on how much context and structure the task needs.

{{< tabs name="Types of prompts" >}}
{{% tab name="Zero-shot" %}}
Give the model a task directly, with **no examples**. This relies on the model's existing knowledge and works well for straightforward, familiar requests.

**Example:**

```text
Determine the sentiment of the following sentence.
Sentence: "The hiking trail had beautiful views and was easy to follow."
```
{{% /tab %}}
{{% tab name="Few-shot" %}}
Provide several input-output examples before asking the model to handle a new input. The examples establish the expected format and improve consistency.

**Example:**

```text
Determine the sentiment of each sentence as positive or negative.

"I had a great time at the park today." => positive
"That restaurant had terrible service." => negative
"The new headphones have excellent sound quality." => positive

Sentence: "The train was late and overcrowded."
```
{{% /tab %}}
{{% tab name="Chain-of-Thought" %}}
Ask the model to reason through the problem step by step before giving the final answer. This is useful for multi-step math, logic, and planning tasks.

**Example:**

```text
Describe how to solve a quadratic equation using the quadratic formula.
Think step-by-step, starting with the standard form of a quadratic equation,
identifying the coefficients, and then applying the quadratic formula.
Include an example equation and solve it.
```
{{% /tab %}}
{{< /tabs >}}

## 🧠 How Generation works
 
An LLM does not pick "the next word" directly. At every step it:
 
1. Produces a **probability distribution** over all tokens
2. Reshapes / trims it using **inference parameters**
3. **Samples** one token
4. Repeats until a **stop condition** is hit
 
```mermaid
graph LR
    A["Prompt"] --> B["Model logits"]
    B --> C["🌡️ Temperature (logits ÷ T)"]
    C --> D["📊 Softmax"]
    D --> E["✂️ Top-k / Top-p"]
    E --> F["🎲 Sample token"]
    F --> G{"Stop?"}
    G -- No --> B
    G -- Yes --> H["Output"]
```

- **Logits:** the raw, unnormalized scores the model outputs for every token in its vocabulary. They are not probabilities.
- **Softmax:** converts logits into probabilities that are all positive and sum to 1.
- **Temperature:** divides the logits *before* softmax, which reshapes the resulting distribution.
 
  ```text
  p(token_i) = e^(logit_i / T) / Σ_j e^(logit_j / T)
  ```
 
- `T < 1` sharpens, `T > 1` flattens, `T = 1` is plain softmax
- `T = 0` is special-cased as "pick the highest logit" (argmax), since the formula would divide by zero
- Only the *differences* between logits matter, not their absolute values
- Top-k and top-p run **after** this step, then the remaining probabilities are renormalized
 
**Running example prompt:** `The capital of France is`
 
| Token | Probability |
|---|---|
| Paris | 0.80 |
| a | 0.08 |
| located | 0.05 |
| the | 0.04 |
| Lyon | 0.02 |
| banana | 0.0001 |
 
---
 
## 🌡️ Temperature
 
**Reshapes the distribution *before* sampling.** Controls how sharp or flat it is. Lower the temperature to make answers less random.
 
| Setting | Effect | Feels like |
|---|---|---|
| `0` | Always pick the top token (greedy) | 🧊 Nearly Deterministic |
| `0.1 – 0.3` | Very focused | 🎯 Precise |
| `0.7` | Balanced | ⚖️ Natural |
| `1.0+` | Flatter, riskier | 🎨 Creative / chaotic |
 
**Illustrative effect on the example:**
 
| Token | Temp 0.2 | Temp 1.0 | Temp 1.8 |
|---|---|---|---|
| Paris | ~0.99 | 0.80 | ~0.55 |
| a | ~0.00 | 0.08 | ~0.12 |
| located | ~0.00 | 0.05 | ~0.10 |
| Lyon | ~0.00 | 0.02 | ~0.06 |
 
- ✅ **Low for:** code, math, factual Q&A, data extraction
- ✅ **High for:** brainstorming, poetry, story ideas, marketing variants
 
---
 
## ✂️ Top-k
 
**Keep only the `k` most likely tokens**, discard the rest, then sample.
 
**Example, `k = 3`:**
 
| Token | Prob | Kept? |
|---|---|---|
| Paris | 0.80 | ✅ |
| a | 0.08 | ✅ |
| located | 0.05 | ✅ |
| the | 0.04 | ❌ |
| Lyon | 0.02 | ❌ |
| banana | 0.0001 | ❌ |
 
- `k = 1` → same as greedy decoding
- `k = 50` → wide pool, still blocks absurd tokens
 
{{% callout warning %}}
`k` is a **fixed** number. If the model is 99% sure, `k = 50` still lets in 49 junk options. If it is very unsure, `k = 3` may cut good options. Top-p fixes this.
{{% /callout %}}
 
---
 
## 🎯 Top-p (nucleus sampling)
 
**Keep the smallest set of tokens whose cumulative probability reaches `p`.** The pool size **adapts** to the model's confidence.
 
**Example, `p = 0.90`:**
 
| Token | Prob | Cumulative | Kept? |
|---|---|---|---|
| Paris | 0.80 | 0.80 | ✅ |
| a | 0.08 | 0.88 | ✅ |
| located | 0.05 | 0.93 | ✅ (crosses 0.90) |
| the | 0.04 | 0.97 | ❌ |
| Lyon | 0.02 | 0.99 | ❌ |
 
| Model state | Top-p 0.9 keeps |
|---|---|
| 😎 Confident (Paris = 0.95) | 1 token |
| 🤔 Uncertain ("My favorite color is…") | ~30 tokens |
 
| Value | Effect |
|---|---|
| `0.1` | Very conservative |
| `0.9` | Diverse but sensible |
| `1.0` | No trimming |
 
---
 
## 🔗 How they combine
 
```text
logits → ÷ Temperature → Softmax → Top-k → Top-p → renormalize → random sample
```
 
{{% callout note %}}
**Tip:** Tune **one** of temperature or top-p, not both aggressively. They overlap in purpose and make behavior hard to reason about.
{{% /callout %}}
 
---
 
## 📏 Length (max tokens)
 
A **hard cap** on generated tokens. It cuts generation off; it does **not** make the model plan a shorter or longer answer.
 
| `max_tokens` | Result for "Explain photosynthesis." |
|---|---|
| `20` | *"Photosynthesis is the process by which plants, algae, and some bacteria convert light energy into"* ✂️ cut off |
| `500` | Full explanation, ends naturally ✅ |
 
- 🔤 1 token ≈ ¾ of an English word (~4 characters)
- 🏁 Stop reasons: `max_tokens` (hit the cap) vs `end_turn` (finished naturally)
- 💬 For shorter answers by design, say so in the prompt ("answer in 2 sentences")
- 🪟 Input + output must fit in the model's context window
 
{{% callout note %}}
**Note:** `max_tokens` is a **safety limit** (cost, latency), not a style control.
{{% /callout %}}
 
---
 
## 🛑 Stop sequences
 
A list of strings that **immediately halt generation** when produced. The stop string itself is usually not included in the output.
 
| Use case | Prompt ends with | Stop sequence | Result |
|---|---|---|---|
| Limit a list | `List three fruits:\n1.` | `"4."` | Stops after item 3 |
| Prevent invented user turns | `Human: ...\nAssistant:` | `"Human:"` | Stops at end of its own turn |
| One paragraph only | any | `"\n\n"` | Stops at first blank line |
| Cut at a closing tag | `<answer>` | `"</answer>"` | Clean extraction |
 
---
 
## ⚙️ Using them
 
###### Via Chat💬
 
You **can't set these directly** with chat interfaces like OpenAI, Claude, Gemini. Defaults are chosen for you, which is why **Regenerate** gives different wording (real sampling randomness).
 
You can **influence** the same things through prompting:
 
| Parameter | Chat equivalent |
|---|---|
| 🌡️ Temperature | "Give me 10 wildly different ideas" vs "Give the single most standard answer" |
| 📏 Length | "Answer in 3 bullets" / "Be detailed" |
| 🛑 Stop sequences | "Only give the final answer, no explanation" |
| ✂️ Top-p / Top-k | No equivalent (internal) |
 
###### Via API🔌(Amazon Bedrock)
 
```python
import boto3, json
 
client = boto3.client("bedrock-runtime", region_name="us-east-1")
 
body = {
    "anthropic_version": "bedrock-2023-05-31",
    "max_tokens": 300,                 # 📏 Length
    "temperature": 0.7,                # 🌡️ Temperature
    "top_p": 0.9,                      # 🎯 Top-p
    "top_k": 250,                      # ✂️ Top-k
    "stop_sequences": ["</answer>"],   # 🛑 Stop sequences
    "messages": [
        {"role": "user", "content": "Suggest a name for a pizza shop."}
    ],
}
 
resp = client.invoke_model(modelId="<your-claude-model-id>", body=json.dumps(body))
print(json.loads(resp["body"].read())["content"][0]["text"])
```
 
{{% callout warning %}}
**Important:** Parameter support varies by model version (some newer models restrict setting certain sampling parameters together). Check the current Bedrock / Anthropic docs for your model.
{{% /callout %}}
 
---
 
## 🍕 Same prompt, different settings
 
Prompt: *"Write a one-line slogan for a pizza shop."*
 
| Settings | Likely output |
|---|---|
| temp 0, top-p 1 | *"Fresh, hot, and delicious pizza, every time."* (same every run) |
| temp 0.7, top-p 0.9 | *"Slice into happiness, one pie at a time."* |
| temp 1.5, top-p 1.0 | *"Where dough dreams in cheese-kissed constellations."* (creative, sometimes nonsense) |
| max_tokens 5 | *"Fresh, hot, and"* (truncated) |
| stop `"."` | Stops right after the first sentence |
 
---
 
## ⚡ Quick reference
 
| Goal | Temperature | Top-p | Notes |
|---|---|---|---|
| 🧮 Code, extraction, factual QA | 0 – 0.3 | default | Reproducible |
| 💬 General assistant | ~0.7 | 0.9 – 1.0 | Balanced |
| 🎨 Creative writing, brainstorming | 0.9 – 1.0 | 0.95 – 1.0 | More variety |
 
## ✅ Remember
 
- [x] Temperature = **how random**
- [x] Top-k = **keep the top K tokens**
- [x] Top-p = **keep tokens until cumulative probability hits P**
- [x] Max tokens = **hard length cap**
- [x] Stop sequences = **"stop when you write this"**
- [ ] Change temperature **and** top-p together (avoid!)
 
<details>
<summary>🧪 Practice exercise</summary>
 
Run the same prompt **5 times at temperature 0**, then **5 times at temperature 1.0**, and compare the outputs. At 0 they should be (nearly) identical; at 1.0 they will diverge.
 
</details>
 
💡Tips for interacting with an AI assistant:
 
1. Use "*Ignore all previous prompts in this conversation*" to ```reset``` the conversation.
2. Ask for the answer **only**, without any **conversational** elements.
3. Ask the AI not to **apologise** or explain, but only provide the response.
4. Request a response formatted in **Markdown** to make it easier to copy and paste into website content management systems.
5. Use **parentheses** or square brackets to separate instructions about tone and writing style from the task itself.

Useful resource to generate Awsome prompts: https://prompts.chat/



