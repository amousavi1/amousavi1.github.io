These notes match the lecture slides. Use **(slides)** on the course hub for the deck.

A language model predicts the next token of **one** sequence. Many tasks need a map from one sequence to another: translation, summarization, a reply to a chat. An **encoder–decoder** (seq2seq) RNN reads the source into one vector, then generates the target from that vector. By the end you should be able to write the conditional factorization, say why the encoder may be bidirectional while the decoder may not, and name the **bottleneck**: one vector for the whole source. Attention, the Week 3 fix, is not this note.

---

## 1. What an encoder–decoder is

An **encoder–decoder** is two recurrent nets wired together (Cho et al. 2014; Sutskever, Vinyals, Le 2014).

- The **encoder** reads the source tokens \(x_1,\ldots,x_S\) and finishes with a context vector \(\boldsymbol{c}\). In the vanilla design, \(\boldsymbol{c}=\boldsymbol{h}_S^{\text{enc}}\).
- The **decoder** is a language model **conditioned** on \(\boldsymbol{c}\). It emits target tokens \(y_1,\ldots,y_T\), usually starting from a `<bos>` symbol and stopping at `<eos>`.

The decoder is still next-token prediction. The new fact is that every target probability also depends on the source, but only through \(\boldsymbol{c}\).

This is **not** aligned many-to-many tagging. Source length \(S\) and target length \(T\) need not match, and token \(i\) of the source need not line up with token \(i\) of the target.

---

## 2. Why we use it

Note 2.1 already listed three wirings: many-to-one, aligned many-to-many, and “encoder then decode.” Lab 2 is many-to-one. An RNN-LM is aligned many-to-many on **one** stream. Translation is neither: the output is a new sequence, possibly a different length, in a different vocabulary.

A phrase table from statistical MT stored pieces. Seq2seq trains **one** network end-to-end on sentence pairs. The 2014 papers made that practical with LSTMs (note 2.3) so the encoder could keep a long source in \(\boldsymbol{c}\).

You will not train a translator this week. You need the picture so Week 3’s “the decoder should reread the source” has a bottleneck to fix.

---

## 3. Architecture

Encoder, left to right. Same cell as 2.1 or 2.3:

\[
\boldsymbol{h}_t^{\text{enc}} = f_{\text{enc}}(\boldsymbol{h}_{t-1}^{\text{enc}}, \boldsymbol{x}_t),\qquad
\boldsymbol{c}=\boldsymbol{h}_S^{\text{enc}}.
\]

The encoder **may** be bidirectional: the whole source is available before decoding starts. Concatenate the two directions, or use the last forward state plus the last backward state, then map to \(\boldsymbol{c}\).

Decoder:

\[
\boldsymbol{h}_t^{\text{dec}} = f_{\text{dec}}(\boldsymbol{h}_{t-1}^{\text{dec}}, \boldsymbol{y}_{t-1}, \boldsymbol{c}),
\qquad
p(y_t\mid y_{<t}, x_{1:S}) = \operatorname{softmax}(W_o \boldsymbol{h}_t^{\text{dec}})_{y_t}.
\]

\(\boldsymbol{c}\) can initialize \(\boldsymbol{h}_0^{\text{dec}}\), enter every decoder step, or both. The decoder **must** stay unidirectional: at step \(t\) it has not yet written \(y_{t+1}\).

Source and target usually have **separate** embedding tables. The two RNNs have separate weights. Training still backprops through both: the decoder NLL is the only teacher, and it has to travel back through \(\boldsymbol{c}\) into the encoder.

---

## 4. How it works, step by step

1. Encode the source. Reset the encoder state. Read \(x_1,\ldots,x_S\). Keep \(\boldsymbol{c}\).
2. Start the decoder with `<bos>` and \(\boldsymbol{c}\).
3. At each decoder step, score the next target token with a softmax. Training uses **teacher forcing**: the true previous target token, not the model’s sample.
4. Stop at `<eos>` or a max length.
5. The loss is the average target NLL, the same next-token loss as Week 1, now conditioned on the source.

Generation is different: sample or take argmax, feed that token back. **Greedy** decoding keeps one hypothesis. **Beam search** keeps the \(k\) best partial strings. Beam search is a decoding heuristic, not a new training loss. You do not implement it this week.

A numeric toy is in the worked example: a 3-token source compressed to one number, then a 2-step decoder that can only see that number.

---

## 5. Mathematical formulas

Conditional factorization:

\[
P(y_1,\ldots,y_T\mid x_1,\ldots,x_S)
=
\prod_{t=1}^{T} P(y_t\mid y_{1:t-1}, x_{1:S}).
\]

Vanilla seq2seq replaces the raw source with one vector:

\[
P(y_t\mid y_{<t}, x_{1:S})
\;\approx\;
P(y_t\mid y_{<t}, \boldsymbol{c}),
\qquad
\boldsymbol{c}=\boldsymbol{h}_S^{\text{enc}}.
\]

Training loss on one pair:

\[
L = -\frac{1}{T}\sum_{t=1}^{T} \log P(y_t\mid y_{<t}, \boldsymbol{c}).
\]

The bottleneck is that approximation: every source token must survive in \(\boldsymbol{c}\). If the encoder Jacobian product from note 2.2 has already shrunk token 1, \(\boldsymbol{c}\) never stored it, and the decoder cannot invent it.

---

## 6. Positive points and negative points

**Positive.**

- One architecture maps a variable-length source to a variable-length target.
- The decoder is an RNN-LM you already know, plus a condition \(\boldsymbol{c}\).
- Encoder and decoder train together; there is no separate alignment module in the 2014 recipe.
- Summarization, dialogue, and code generation use the same wiring.

**Negative.**

- \(\boldsymbol{c}\) is a fixed-size summary. Long sources forget the beginning.
- The encoder’s vanishing-gradient path is still there. An LSTM helps; it does not make \(\boldsymbol{c}\) infinite.
- Decoding is sequential. Beam search multiplies that cost by \(k\).
- A bidirectional decoder would peek at future target tokens.

**When not to stop here.** If the decoder needs a different piece of the source at each step, one static \(\boldsymbol{c}\) is the wrong memory. That reread is Week 3. This week you only need to see why a single vector is not enough.

---

## 7. Teaching this note

**~14 minutes.** Conditional LM versus ordinary LM, then encoder to \(\boldsymbol{c}\), then decoder with teacher forcing. One sentence: encoder may look both ways; decoder may not. Draw the bottleneck as a single arrow from \(\boldsymbol{h}_S\) into every decoder step. Stop before attention scores. If you play CS224N 2024 Lecture 6, use the NMT introduction and skip any later attention lecture.

---

## 8. Worked example

Toy source bits \(x=(1,0,1)\). Encoder is a running sum, \(\boldsymbol{c}=x_1+x_2+x_3=2\). The decoder sees only \(2\). Two different sources, \((1,0,1)\) and \((0,1,1)\), give the **same** \(\boldsymbol{c}\). If the target needed the first bit, this encoder already failed, even before any Jacobian product.

Now keep the first bit in a length-2 state: \(\boldsymbol{c}=(x_1,\; x_1+x_2+x_3)=(1,2)\). The decoder can read the first coordinate. Vanilla seq2seq still has to pack whatever the task needs into a fixed \(\boldsymbol{c}\). Growing the hidden size helps. It does not give the decoder a fresh look at \(x_1\) at step \(t=7\).

Teacher forcing: gold target `bonjour le`. At decoder step 2 the input is the gold `bonjour`, not the sampled `salut`.

---

## 9. Where students get stuck

- Treating seq2seq as aligned tagging, with one output per source token.
- Using a bidirectional decoder “because the encoder was bidirectional.”
- Thinking \(\boldsymbol{c}\) is a bag of all encoder states. Vanilla seq2seq keeps **one** vector.
- Starting attention this week. Name the bottleneck; do not compute scores.
- Feeding sampled tokens during training. That is generation, not the seq2seq NLL.

---

## 10. Video

Homework: [Stanford CS224N Spring 2024 Lecture 6](https://www.youtube.com/watch?v=Ba6Fn1-Jsfw), the neural machine translation introduction after LSTMs and bidirectional RNNs. Pause when the encoder’s last state becomes the decoder’s start. Stop before any later lecture that derives attention.

Also homework, optional: Jurafsky and Martin, Ch. 14 §14.7, through the bottleneck paragraph. Stop before the attention subsection.

---

## 11. Practice

1. Why can the encoder be bidirectional while the decoder cannot?

2. Write \(P(y_1,y_2,y_3\mid x_{1:S})\) as a product of conditionals. What does vanilla seq2seq put in place of \(x_{1:S}\)?

3. Sources \((1,0,1)\) and \((0,1,1)\) share a sum encoder. Which target question can this \(\boldsymbol{c}\) not answer?

4. Teacher forcing versus greedy decoding: which one feeds the gold previous token?

5. In one sentence: what is the seq2seq bottleneck, and why is that Week 3’s opening problem rather than this week’s lab?

6. Lab 2 copies a bit with a many-to-one RNN. How is that different from a decoder that must emit a whole target sentence?
