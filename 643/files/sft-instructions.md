These notes match the lecture slides. Use **(slides)** on the course hub for the deck.

Pretraining teaches **next token on the web**. **Supervised fine-tuning (SFT)** teaches a model to follow **instructions**: a user message, a demonstration of a good reply. Same transformer, different data.

---

## 1. What supervised fine-tuning (SFT) is

The pretrained decoder already assigns probability to every continuation. It does not, by default, answer as an assistant, refuse a harmful ask, or stay in a JSON schema. **Supervised fine-tuning (SFT)** continues maximum-likelihood training, but now each example is a **prompt \(\to\) response** pair and you typically supervise only the response tokens (mask the prompt in the loss).

Pretrain already speaks. SFT teaches **format**: follow the user, answer as an assistant. A row is not a Wikipedia paragraph. It is a task plus an answer you are willing to imitate:

- user: “Summarize this abstract in two sentences.”
- assistant: the two sentences.

Instruction fine-tuning is the **first** stage of the InstructGPT / ChatGPT stack. Preference methods (Week 9) sit **on top of** an SFT policy; they are not a substitute for a coherent instruction distribution. Alpaca and Vicuna are this stage with public data.

If the concatenated string has \(T_p\) prompt tokens and \(T_r\) response tokens, the SFT loss averages over \(T_r\) positions, not \(T_p+T_r\). Otherwise the model spends gradient on imitating the user.

---

## 2. Why we use it

A base LM completes text; it does not reliably follow “Write a bullet list.” You need a behavior change—assistant turns, schemas, a house style—without inventing a new architecture. SFT is the cheap way to copy demonstrations you trust.

Preferences (Week 9) come after this. SFT can overfit to a style; it cannot invent a reward for “humans prefer B over A.” That is why the stack is pretrain \(\to\) SFT \(\to\) preferences, not “skip SFT and run RLHF on a base model.”

Quality beats volume once you have a few thousand clean pairs. Noisy scraped “instructions” teach the noise. If you mix many tasks, you still risk **forgetting** the pretrain distribution (note **8.2**). Token accounting belongs in the same paragraph as “why”: if you report “2,000 SFT rows” without \(T_r\), you have not said how much supervision you ran. Ten-token answers and 400-token answers are different datasets.

**FLAN** (Wei et al., 2021) is the multi-task version: take many NLP datasets, rewrite each row as a natural-language instruction, fine-tune, then test on **unseen** task types. The lecture claim is generalization across instructions, not a new architecture. **LIMA** (Zhou et al., 2023) is the other extreme: 1,000 carefully curated prompt–response pairs, SFT only, no preference stage. The paper’s superficial-alignment claim is that pretraining already stored the knowledge; SFT mostly teaches the format. **Self-Instruct** (Wang et al., 2022) is the public recipe that writes new pairs with a model, then fine-tunes on them. CS336 2026 L15 walks the open-data progression: FLAN, Self-Instruct, Alpaca, ShareGPT, then later tool-use rows. A production **midtraining** mix folds a little instruction data into a continued pretrain so a later short SFT does not have to overwrite the base in one jump (note **8.2**).

---

## 3. Architecture

Same transformer. The causal mask is unchanged. What changes is the **dataset** and the **label mask**.

Each training row is a concatenated prompt and answer. Prompt positions are marked \(-100\) / ignored so they do not enter the mean loss. You still **forward** the prompt: the model must condition on it. You just zero those positions in the loss. That is a compute choice as well as a learning choice.

![Pretraining then instruction SFT](files/graphics/8.1-sft-instructions/sft.png)

![An instruction paired with a demonstration](files/graphics/8.1-sft-instructions/pair.png)

![Loss mask on the response tokens](files/graphics/8.1-sft-instructions/sft-mask.png)

System prompts, few-shot exemplars, and tool schemas are part of the **prompt design**, not a separate model. Wording changes the SFT target: “be brief” and “write a memo” are different labels. Write the template you used (roles, delimiters, whether you included chain-of-thought). Evaluate with the same template. A project that “just fine-tuned LLaMA” without showing the instruction mix is incomplete.

---

## 4. How it works, step by step

1. **Collect or write pairs.** A pair must include a **prompt that looks like test time** and a **demonstration you would accept**. A pretraining document has neither role.
2. **Concatenate** prompt and answer. Build a 0/1 mask that is zero on the user side and one on the assistant side.
3. **Train a few epochs** of next-token loss on the masked positions. Too many epochs: forget the base (note **8.2**).
4. **Filter volume.** Batch of two: one 80-token medical pair (all response tokens clean), one 800-token forum thread with a junk target. Uniform average over tokens \(\Rightarrow\) the forum dominates 10:1. That is why 80 perfect pairs should lead the first SFT run, and the 80,000 threads should be filtered or down-weighted.
5. **Keep the template.** If you include chain-of-thought in SFT, the demonstration **is** the trace plus the answer. At eval you must ask for the same format or you are measuring a different target. SFT with `### Instruction:` and eval with ChatML roles is that bug.

Chalk the mask as a 0/1 vector under the tokens. Gradient hits only the response positions. The causal LM still predicts every next token; the loss does not.

---

## 5. Mathematical formulas

SFT is next-token training restricted to answer tokens:

\[
\mathcal{L}=-\sum_{t\in\mathrm{answer}}\log p_\theta(y_t\mid y_{<t},\text{prompt}).
\]

If every sequence in a batch of size \(B\) has prompt length \(T_p\) and response length \(T_r\), the number of positions that enter the mean is \(B T_r\), not \(B(T_p+T_r)\). The fraction of the concat that is supervised is \(T_r/(T_p+T_r)\).

The pretrained objective was the same product of conditionals without the mask. SFT did not add a new head. It changed which tokens count.

---

## 6. Positive points and negative points

**Positive.**

- Fast behavior change on the same transformer: assistant turns, schemas, and house style without a new net.
- Masking the prompt keeps gradient on the demonstration you actually want copied.
- A few thousand clean pairs often beat a huge noisy scrape.
- Preference methods (Week 9) have a coherent instruction policy to sit on top of.

**Negative.**

- SFT copies answers, including bad ones. Noisy instruction data is method, not a footnote.
- Too many epochs on a narrow mix forgets the base (note **8.2**).
- It is not a preference model. It cannot say “B is better than A” unless B was the demonstration.
- Uniform token averaging lets long junk threads dominate short clean pairs.
- A template mismatch (train one format, eval another) makes a fine loss look like a failed demo.

**When not to.** Do not use SFT as a substitute for a reward or a preference loop. Do not dump the whole web forum into the first run when you already have 80 trusted pairs.

---

## 7. Teaching this note

About **30–35 minutes** at the board: pretrain vs SFT on one toy string, mask the prompt, then a good pair vs a noisy scrape. Play Karpathy **14:14–21:05** (finetuning into an assistant, ~7 min), then CME 295 Autumn 2026 L3 **31:47–40:15** for the SFT stretch. Stop before preference tuning at **46:37**. Lab 8 is LoRA/forgetting, not an instruction dump.

Chalk the mask as a 0/1 vector under the tokens. If nobody can say why the zeros sit on the user side, replay that minute before the video.

---

## 8. Worked example

Token ids, cartoon: prompt `[user] List two colors.` is 6 tokens; response ` red blue` is 3 tokens (including a leading space, say). The causal LM still predicts every next token, but the **loss mask** is \(0,0,0,0,0,0,1,1,1\). Gradient hits only the three response positions.

Batch of two: one 80-token medical pair (all response tokens clean), one 800-token forum thread with a junk target. Uniform average over tokens \(\Rightarrow\) the forum dominates 10:1. That is why 80 perfect pairs should lead the first SFT run, and the 80,000 threads should be filtered or down-weighted.

A pair must include a **prompt that looks like test time** and a **demonstration you would accept**. A pretraining document has neither role.

If you include chain-of-thought in SFT, the demonstration **is** the trace plus the answer. At eval you must ask for the same format or you are measuring a different target. That is prompt design as method, not a style footnote.

---

## 9. Where students get stuck

- Training on the whole concat equally, so the model learns to mimic the user.
- Equating “more rows” with “better SFT” when most rows are noisy.
- Thinking SFT is RLHF. SFT copies answers; preferences come in Week 9.

---

## 10. Video

In class: [Karpathy — Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g), **14:14–21:05**. Pause when he contrasts the base model with the assistant: that is SFT. RLHF in the appendix (**21:05+**) waits for Week 9. Then [Stanford CME 295 Autumn 2026 Lecture 3](https://www.youtube.com/watch?v=S3bCDcJhz4s), **31:47–40:15** (SFT). Stop before preference tuning at **46:37**.

Homework: [Stanford CS336 Spring 2026 Lecture 15](https://www.youtube.com/watch?v=2oH6PWPrYFo) (~80 min). Watch the SFT half: instruction-data progression, quality versus volume, and midtraining without catastrophic forgetting. Stop when the lecture switches to RLHF/PPO/DPO. [Stanford CS224N Spring 2024 Lecture 10](https://www.youtube.com/watch?v=35X6zlhoCy4) (~80 min) is the previous year’s post-training lecture: watch the instruction-finetuning stretch, then stop before RLHF/DPO. Optional: [Karpathy — Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) **1:01:06–1:20:32** (post-training conversations / SFT). RLHF at **2:48:26** is Week 9. [Stanford CME 295 Autumn 2025 Lecture 4](https://www.youtube.com/watch?v=VlA_jt_3Qc4) **1:02:31–1:37:53** is the previous year’s SFT and instruction-tuning stretch; LoRA starts at **1:37:53** (note **8.3**).

---

## 11. Practice

1. Why mask the prompt tokens in the SFT loss instead of training next-token on the whole concatenated string equally?

2. You have 80 perfect medical instruction pairs and 80,000 noisy forum threads. Which set should dominate the first SFT run, and why?

3. Name one thing a good SFT pair must include that a pretraining document does not.

4. Prompt length 40, response length 10, batch 4 sequences (all the same lengths). How many token positions enter the SFT mean? What fraction of the concat is that?

5. You SFT with the template `### Instruction:` but eval with ChatML roles. Why can the loss look fine while the demo fails?
