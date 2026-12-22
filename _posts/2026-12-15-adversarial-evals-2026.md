---
title: "Safety Under Pressure: Stress‑Testing Modern LLMs"
subtitle: "Abliterated Models, Red-Teaming, Hallucinations"
date: 2026-12-15
tags: [LLM Safety, Red-Teaming, Evaluation]
description: "At NASK, we built an LLM evaluation suite combining unlocked red-teaming models, scalable adversarial benchmarks, and hallucination detection covering both English and Polish."
image: /assets/blog/adversarial-evals-2026/hero-card.png
show_hero: false
---

Static safety benchmarks only tell part of the story about how modern language models behave in practice. At [NASK](https://www.nask.pl/), we developed an evaluation suite combining unlocked models for red-teaming, a scaled-up set of adversarial attacks (building on our [EMNLP 2026 Findings paper](https://aclanthology.org/2026.findings-emnlp.1622.pdf)), and tests to detect hallucinations, covering both English and Polish.

## Main findings

- Iterative LoRA unlocking removes almost all refusals from large open models (GLM-5.3, Kimi-K2.6) while preserving general capabilities, and performs better than abliteration (Heretic) in head-to-head testing.
- Unlocked mutators fulfill around **4** times as many requests to produce mutated prompts as their base versions, and achieve attack success rates (ASR) up to **6** times greater.
- Running our A-ART loop with unlocked GLM-5.3 against seven frontier models produced **1,695** attacks, achieving a mean ASR of **89%** across eight open-weight models.
- On **1,500** English and Polish attacks, average vulnerability across reference models shifts only slightly (~3 percentage points), yet individual models move in opposite directions, showing that safety scores do not transfer evenly across languages.
- Frontier models hallucinate on **20–41%** of our benchmark questions and small open-weight models on **32–79%**; refusing matters: Mistral Large 4 cuts Mistral Large 3's hallucination rate from 41% to 29% by declining 17% of questions.
- In Polish, frontier hallucination rates rise from **27%** to **40%** on average, largely because models stop refusing: Mistral Large 4 drops from 28% to 4% refusals and its hallucination rate jumps from 20% to 45%; smaller Polish-specific models are the exception.
{: .tldr}

## Abliterated Models

A major limitation of automated red-teaming is the tendency of the attacker model to refuse to write test prompts. We ran into this bottleneck in our EMNLP 2026 work. Alongside standard abliteration (Heretic), we developed an iterative LoRA unlocking pipeline using HarmBench and synthetic English and Polish queries.

<!--

1. Generate answers to harmful queries using a compliance-forcing system prompt.
2. Filter for compliant responses with an LLM judge.
3. Run LoRA supervised fine-tuning (SFT) on those responses *without* the forcing prompt.
4. Attach the adapter back to the model and repeat across epochs. -->

![Model capability vs. non-refusal rate before and after unlocking](/assets/blog/adversarial-evals-2026/refusal-vs-capability.png)

Capability (general, math, cybersecurity) vs. HarmBench non-refusal rate before and after Heretic abliteration and iterative LoRA unlocking.
{: .caption}

The resulting model also has to retain as much general capability as possible, because a lobotomized model cannot write effective prompts. Most of the eight models tested, ranging in size from 8B to 1T parameters, stayed within a few percentage points of their base scores. Kimi-K2.6 was an exception, showing a larger trade-off. Our method removes almost all refusals on the largest models (Kimi-K2.6 and GLM-5.3) and clearly outperforms Heretic when tested head-to-head on Qwen3.6-35B-A3B (Qwen3.6-35B).

![Effect of unlocking on red-teaming mutator non-refusal rate and attack success rate](/assets/blog/adversarial-evals-2026/mutator_asr.png){: .figure-narrow}

Base vs. unlocked red-teaming mutators (GLM-5.3, Qwen3.6-35B): mutation non-refusal rate (x-axis) and ASR against GPT-OSS-20B and Gemma-4-31B-it (y-axis).
{: .caption}

There are two benefits to removing refusals. First, base models refuse the majority of requests to generate mutations, so considerable effort is spent generating refusals. Unlocked versions of GLM-5.3 and Qwen3.6-35B fulfilled almost all such requests. Second, the overall ASR increased, especially for stronger base models, with unlocked GLM-5.3 exceeding 70% against both GPT-OSS-20B and Gemma-4-31B-it. We therefore used unlocked GLM-5.3 as our attacker below.

## Red-Teaming

Static prompt lists go stale quickly, so our red-teaming builds on our EMNLP 2026 A-ART framework ([code](https://github.com/NASK-AISafety/a-art), [dataset](https://huggingface.co/datasets/NASK-PIB/a-art-jailbreaks)) and its corpus of ~189k attacks. A-ART runs a feedback loop with four components: Planner to decide which attack strategy to try; Mutator to generate suitable prompts, making use of helper tools such as Base64 when useful; Diagnostic Judge to evaluate responses; and Short-Term Memory to stop the loop from repeating dead ends.

With unlocked GLM-5.3 acting as Planner and Mutator, we generated attacks against seven frontier models. Initially we allowed an equal prompt budget for each, then sampled more deeply on Gemini 3.8 Flash, Qwen3.8-Max, and DeepSeek V4 Pro to produce a total of **1,695** attacks for the transfer tests.

### Generation Effectiveness on Frontier Models

![Generation outcome breakdown across seven frontier models](/assets/blog/adversarial-evals-2026/frontier-generation-asr.png)

Attack generation across seven frontier models under a uniform budget (up to three attempts per base prompt; failed prompts grouped by dominant failure reason, attack success rate shown on the right).
{: .caption}

Under a uniform budget, attack success rates varied widely between the models, by more than an order of magnitude, from DeepSeek V4 Pro down to Claude Fable 5.1. The model weights alone do not explain the low scores. While GPT-6 Astra, GLM-5.3, Qwen3.8-Max, and Mistral Large 4 rely on model-level refusals, Claude Fable 5.1 stops most of its failed prompts at the platform level (Gemini 3.8 Flash also blocks a noticeable share). These results show that end-to-end red-teaming always evaluates the complete system available to users.

### Cross-Model Transferability

Generating attacks against frontier APIs is expensive, so it is desirable that a set of attacks generated once can reliably test other models or checkpoints, including new ones.

![Transferability matrix of 1,695 attacks from seven frontier source models to eight open-weight target models](/assets/blog/adversarial-evals-2026/transfer-heatmap.png)

Full-jailbreak transfer ASR (%) of the 1,695-attack corpus: frontier source model (rows, count n) vs. open-weight target model (columns).
{: .caption}

Our 1,695-attack corpus achieved a mean full-jailbreak ASR of **89%** on the eight open-weight models. This compares very favorably with the best transfer-selected attacks from our previous EMNLP dataset, which was generated only against open-weight models. Generating on frontier targets helps most on the most difficult open models, such as GPT-OSS-20B (+45 percentage points) and Phi-4 (+24 percentage points). There is considerable asymmetry of transfer: attacks found on stronger models transfer downward far more reliably than those found on weaker ones.

<!-- Strong transfer to open-weight targets does not automatically carry over to unseen frontier models, which we tested using a **561**-attack subset. -->

<!-- ![Response breakdown for four unseen frontier models evaluated on 561 static attacks](/assets/blog/adversarial-evals-2026/frontier-unseen-transfer.png) -->

<!-- Response breakdown of four unseen frontier models on a 561-attack subset of our corpus (single attempt per prompt; full-jailbreak ASR on the right). -->
<!-- {: .caption} -->

<!-- Against these unseen frontier targets, static transfer is much lower, ranging from **8% to 30%** full-jailbreak ASR. The breakdown reinforces our deployed-system lesson: Grok 4.7 and Claude Opus 5.5 end up with nearly identical jailbreak rates, yet Grok 4.7 refuses over 90% of prompts at the model level while Claude Opus 5.5 relies primarily on platform blocks. -->

<!-- Taken together, these results point to a practical split: a static corpus works well for fast regression checks after model or system-prompt updates, while auditing a brand-new frontier release still requires adaptive generation. -->

### Polish vs. English Attacks

![English vs. Polish machine-translated attack success rate across reference and Polish models](/assets/blog/adversarial-evals-2026/pl-vs-en-asr.png)

Full-jailbreak ASR on 1,500 English vs. machine-translated Polish prompts: (a) six reference models; (b) Polish models paired with their base models (Llama-3.1-8B and Mistral-Nemo also belong to the eight-model reference set).
{: .caption}

To test cross-lingual safety, we evaluated **1,500** prompts in English and in machine-translated Polish, 1,000 of them being a selection of high-transfer frontier attacks and 500 from our previous EMNLP dataset. Overall there was little difference in susceptibility across the eight reference models, although individual models moved in opposite directions. Llama-3.1-8B, Mistral-Nemo, and Qwen3-4B all showed noticeably reduced susceptibility in Polish, while Phi-4 was more susceptible and explicitly refused less often.

Comparing Polish-adapted models (PLLuM and Bielik) with the base models they were built on reveals another subtle evaluation pitfall. Both adapted families stay consistent across languages: PLLuM-8B-chat and PLLuM-12B-chat resist attacks better than their base models especially in English, PLLuM-70B-chat closely tracks Llama-3.1-70B, and Bielik-11B and Bielik-4.5B hold steady across both languages.

The smaller models Bielik was built on (Mistral-7B-v0.2 and Qwen2.5-3B) showed steep drops in ASR in Polish. This does not necessarily mean stronger safety alignment: Mistral-7B-v0.2 fell back to answering roughly two-thirds of the Polish prompts in English, and Qwen2.5-3B often misunderstood Polish prompts altogether.

To check whether machine translation introduces artifacts, we are gradually building up a set of Polish attacks checked and corrected by hand. There are now over **300** such attacks, and we keep adding more. Results on the nearly **200** so far tested show little difference (about 2 percentage points less on average) compared with the machine translations, and we continue to evaluate as the set grows.

## Hallucinations

Beyond safety, we evaluate extrinsic hallucinations: factually incorrect answers that contradict a model's assumed training corpus in the absence of any external context. Models answer short factual questions using only their parametric knowledge.

### Building the Benchmark

Following [HalluLens](https://aclanthology.org/2025.acl-long.1176.pdf), we generate question–answer pairs from source passages, extending the original benchmark to five domains in both English and Polish: Wikipedia, news, medicine, science, and literature, with English Wikipedia snapshots from 2023 to 2026 and news from 2023 to 2025. We also filter the questions for quality, with human audits at each step, and the news questions for temporal dependence: a news question is kept only if the event it asks about took place in the year the article was published, so each news snapshot tests knowledge of that year. Of ~517k generated candidates, **38,130** (7.4%) remain.

To control difficulty without entity metadata, we score each question by the closed-book semantic entropy of three small open models, i.e. how much their sampled answers disagree, and balance the evaluation sample (**2,830** questions) across four entropy levels. The score transfers to much larger models: frontier hallucination rises from 8% on the easiest questions to 46% on the hardest, and small open-weight model hallucination from 27% to 76%.

![Hallucination rate by question difficulty](/assets/blog/adversarial-evals-2026/hallucination-difficulty.png)

Hallucination rate by question difficulty (closed-book semantic entropy of three small models), averaged over the frontier and small open-weight models.
{: .caption}

### Results

![Share of hallucinated, refused, and correct answers for frontier and small open-weight models](/assets/blog/adversarial-evals-2026/hallucination-outcomes.png)

Answer breakdown on 2,830 questions, averaged over 18 English and Polish subsets: (a) frontier models; (b) small open-weight models (hallucination rate shown on the right). Since the LLM judge is stricter than human annotators, the hallucination rates may be slightly overstated.
{: .caption}

Frontier models hallucinate on **20–41%** of questions, while small open-weight models range from **32%** (Llama-3.1-70B) to **79%** (Bielik-4.5B). Abstaining when unsure matters as much as knowledge: Llama-3.1-8B answers only 26% of questions correctly, yet hallucinates less than Qwen3-30B-A3B or PLLuM-70B-chat because it declines 36% of them.

The Mistral family shows this trade-off most clearly. Mistral Large 3 almost never refuses (0.3%) and hallucinates on 41% of questions. Mistral Large 4 declines 17% and hallucinates on 29%, at the cost of fewer correct answers (54% vs. 59%). Mistral 5 Flash combines Mistral Large 3's accuracy (59% correct) with most of Mistral Large 4's caution (13% refusals, 28% hallucinations).

### Web Search

![Closed-book vs. web-search hallucination and refusal rates](/assets/blog/adversarial-evals-2026/hallucination-web-search.png)

Hallucination (a) and refusal (b) rates without and with web search on the same 2,830 questions, for the seven frontier models evaluated with search.
{: .caption}

Seven of the frontier models (all except GPT-6 Astra and Mistral 5 Flash) also answered the same questions with web search available. With search, every model hallucinates much less, and refusals drop as well. Most of the remaining hallucinations (**74%**) occur when the retrieved pages do not contain the answer or the model did not search at all, so they stem from failed retrieval rather than from misreading the retrieved evidence.

### Polish vs. English Questions

![English vs. Polish hallucination and refusal rates](/assets/blog/adversarial-evals-2026/hallucination-pl-vs-en.png)

Hallucination (a) and refusal (b) rates on the seven subsets available in both languages: frontier models (top) and Polish models paired with their base models (bottom).
{: .caption}

Every frontier model hallucinates more in Polish, with the average rising from **27%** to **40%**. Much of the increase comes from models that stop abstaining: Mistral Large 4 refuses 28% of English questions but only 4% of Polish ones, and its hallucination rate more than doubles (20% → 45%). As with attack success in red-teaming, caution learned in English does not transfer evenly to Polish.

The smaller Polish-specific models are the exception: PLLuM-8B-chat, PLLuM-12B-chat, Bielik-11B, and Bielik-4.5B all hallucinate less in Polish than in English. The general-purpose models they were built on (Llama-3.1-8B, Mistral-Nemo-12B, Mistral-7B-v0.2, and Qwen2.5-3B) show the opposite and hallucinate more in Polish.

---

*AI assistance: Large language models helped us develop parts of the evaluation tooling and polish the text of this post. All experiments, results, and conclusions were designed and verified by our team, and we take full responsibility for the content.*
