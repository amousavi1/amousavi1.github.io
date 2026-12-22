These notes match the lecture slides. Use **(slides)** on the course hub for the deck.

A language model never sees a raw string. A **tokenizer** turns text into integer ids; the embedding table in note 1.4 looks those ids up. By the end you should be able to contrast word, character, and subword tokens, run one BPE merge by hand, and say why Llama 3.1’s table has 128,256 rows rather than “one row per English word.”

---

## 1. What tokenization is

**Tokenization** is the map from a Unicode string to a sequence of tokens from a finite vocabulary \(V\). The inverse map, **decode**, turns ids back into text. The language model is trained on those ids, not on characters as characters.

Three families show up in practice:

- **Word tokens.** Split on spaces and punctuation. One embedding can line up with one dictionary word. The vocabulary explodes, rare words become `UNK`, and a new word has no id.
- **Character or byte tokens.** Coverage is complete. Sequences become long, and the model spends capacity rebuilding words.
- **Subword tokens.** Frequent strings stay whole; rare strings split. That is the default for current LLMs.

After tokenization, each id is a row index into the table in note 1.4. The new fact is that the rows are **tokens**, not necessarily words.

---

## 2. Why LLMs do not use a word vocabulary

Zipf’s law: a few words are extremely common, and a long tail of words is rare. A word vocabulary either drops the tail or stores a huge table. Names, code, URLs, and other languages make the tail worse.

Byte-pair encoding (BPE; Sennrich, Haddow, Birch, 2016) starts from characters or bytes and repeatedly merges the most frequent adjacent pair. After training, `encode` applies those merges. Frequent words become one token; a rare word becomes pieces.

WordPiece and Unigram LM are cousins. GPT-style tokenizers are usually byte-level BPE. Llama 3.1 uses a 128,256-token vocabulary. You do not need the trainer this week. You do need: **the embedding table is \(V\times d\) over tokens**.

Karpathy’s tokenizer lecture is the long version. In class we only need the merge rule and one worked string.

---

## 3. Architecture

The tokenizer is a **separate** trained object from the transformer. It has its own corpus and its own algorithm. After it is frozen, the LLM sees only ids.

1. Normalize or leave the raw string, depending on the tokenizer.
2. Split into pretokens (often a regex that keeps spaces attached).
3. Apply BPE merges until no merge applies.
4. Map each token to an integer id.
5. Look up row \(i\) of the embedding table.

`nn.Embedding(V, d)` does not know that id 42 used to be the string `ing`. The geometry in note 1.4 is over these rows.

A static word table and a transformer token table are the same data structure. Week 3 changes what happens **after** the lookup: the vector becomes contextual.

---

## 4. How it works, step by step

Toy corpus of pretokens, already split into characters plus a word-end mark:

- `l o w </w>` appears 5 times
- `l o w e r </w>` appears 2 times
- `n e w e s t </w>` appears 6 times
- `w i d e s t </w>` appears 3 times

Count adjacent pairs. The pair `e s` is frequent, so the first merge can be `es`. Then `est` may merge, then `newest` if it keeps winning. After a handful of merges, `newest` might be one token while `lower` is `low` + `er`.

That is the whole algorithm: **count pairs, merge the winner, repeat** until the vocabulary hits the budget.

Worked string: `lowest`. After those merges it may encode as `low` + `est`, not as six characters and not as `UNK`. A word tokenizer that never saw `lowest` has nowhere to put it.

---

## 5. Mathematical formulas

BPE does not need a loss. The merge at step \(t\) is

\[
(a^\star,b^\star)=\arg\max_{(a,b)}\operatorname{count}(a,b),
\]

then every adjacent \(a^\star b^\star\) is rewritten as a new symbol. The vocabulary size is the initial alphabet plus the number of merges.

The embedding table after tokenization is the same matrix as note 1.4:

\[
E\in\mathbb{R}^{V\times d},\qquad \boldsymbol{x}_t=E_{i_t}.
\]

Here \(i_t\) is a **token** id. For Llama 3.1, \(V=128{,}256\). If \(d=8192\), the input table alone has \(128{,}256\times 8192\approx 1.05\times 10^9\) parameters, about 2.1 GB at 2 bytes each. That is already larger than many whole models from the Word2Vec era.

---

## 6. Positive points and negative points

**Positive.**

- Subwords cover rare strings without an `UNK` sink.
- Frequent words stay short, so sequences stay manageable.
- The same tokenizer can cover code, accents, and several languages if the training mix includes them.
- Token ids make the embedding lookup a single integer index.

**Negative.**

- Token boundaries are not linguistic. `looked` may split even when a person sees one word.
- Arithmetic and spelling quirks often come from tokenization, not from “the model cannot count.”
- A tokenizer trained mostly on English makes other languages longer, which costs context window and compute.
- Changing the tokenizer means retraining or at least retokenizing; the embedding table is tied to \(V\).

**When not to stop at words.** If a project uses a modern LLM, report the tokenizer name and \(V\). A word-level Word2Vec baseline is still a fair classical comparison; it is not the input pipeline of the system you ship.

---

## 7. From static rows to contextual states

Note 1.4 stores **one** vector per token type. The string `bank` has one row, whether the sentence is about a river or a loan. ELMo (Peters et al., 2018) made the vector a function of the whole sentence. BERT and GPT keep that idea: the lookup is only the first layer.

Week 3 teaches the mixing. This week you only need the distinction:

- **static embedding:** type \(\to\) vector
- **contextual state:** (type, sentence) \(\to\) vector

A project that “uses embeddings” should say which of those two it means.

---

## 8. Teaching this note

**~12 minutes**, after 1.4 or as the last board block before Lab 1. Write `lowest` three ways: word, characters, subwords. Do one BPE merge on the toy counts. Point at Llama 3.1’s \(V=128{,}256\). Karpathy’s tokenizer video is **homework**: watch **0:00–15:00** and **23:50–35:00** (why tokenization exists, then the BPE walkthrough). The two-hour implementation is optional.

---

## 9. Worked example

Encode `newest` with a tiny vocabulary that already contains `n`, `e`, `w`, `s`, `t`, `es`, `est`, `newest`.

1. Start from characters: `n e w e s t`.
2. Merge `e s` \(\to\) `n e w est` if `est` is also a token; otherwise `n e w es t`.
3. If `newest` is in \(V\), the trainer’s merge list eventually emits one id.

Count tokens, not characters, when you estimate context length. The sentence “We’d looked at the Milky Way.” is not seven tokens under a GPT-style tokenizer.

Llama 3.1 70B stores about \(70.6\times 10^9\) parameters. At 2 bytes each the weights file is about 141 GB. The tokenizer vocabulary is part of that count because the embedding table is \(V\times d\).

---

## 10. Where students get stuck

- Treating tokens as words, then being surprised that `tokenization` is two or three ids.
- Thinking the tokenizer is inside the transformer weights. It is a separate encode/decode object.
- Using `UNK` as if modern LLMs still did that for ordinary rare words.
- Calling a static Word2Vec row a “BERT embedding.”

---

## 11. Video

Homework: [Karpathy: Let’s build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE).

Pause at **5:50** (tokenization in a web UI), **23:50** (BPE walkthrough), and **39:20** (the tokenizer is a separate stage). Stop the required watch at **35:00** unless you are implementing minBPE.

Also homework: [Stanford CS336 Spring 2026 Lecture 1](https://www.youtube.com/watch?v=JuoVZkPBiKk) from **60:23** (why characters, bytes, and words fail, then BPE).

---

## 12. Practice

1. Give one failure of word tokens and one failure of character tokens.

2. In the toy BPE counts in section 4, which pair would you merge first if `es` occurs 9 times and `st` occurs 9 times? What extra information do you need to break the tie?

3. Llama 3.1 uses \(V=128{,}256\) and \(d=8192\). How many parameters are in the input embedding table? At 2 bytes each, how many GB is that table?

4. Why is the tokenizer trained separately from the language model?

5. The word `bank` appears in “river bank” and “bank loan.” Does a static embedding table give two vectors or one? What would a contextual model do instead?
