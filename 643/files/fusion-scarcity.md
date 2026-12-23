These notes match the lecture slides. Use **(slides)** on the course hub for the deck.

**Fusion** is when you combine streams. **Scarcity** is why you often cannot train the fused model the way you trained CLIP: paired audio–video–text is rarer than text alone. Note **4.1** introduced joint versus coordinated. This note is **fusion**: early, late, and cross-attention, then **unified embeddings**, then the data pyramid. Lab 6 will concat versus add two vectors so you feel the shape change.

---

## 1. What fusion and data scarcity are

**Fusion** is how modalities meet. **Scarcity** is that paired audio/text/video is smaller than text.

**Early:** concatenate (or add) raw features, then one backbone. Cheap at inference if every modality is always there. Missing a stream at test time hurts, unless you trained dropouts.

**Late:** a model per modality, combine decisions (average logits, a small MLP on the scores). Each expert can train on its own data. You lose fine alignment (which word went with which beep).

**Cross-attention (hybrid):** queries from one stream, keys and values from another. Whisper’s decoder already does this for audio \(\to\) text. A video LM does it for frames \(\to\) tokens. This is the default when you want alignment, not just a bag of scores.

![Early, late, and cross-attention fusion](files/graphics/6.3-fusion-scarcity/fusion.png)

CLIP-style **two towers** are a late/coordinated baseline: you never concatenate pixels with token ids; you compare two vectors. Naming “multimodal” does not name the fusion. Write early, late, or cross-attention, and which loss sees both streams.

**MulT** (Tsai et al., 2019) is the assigned cross-attention paper for unaligned streams. Audio, vision, and language arrive at different rates. Directional cross-modal attention lets one stream query another without first forcing every beep onto a word boundary. Cosine still does not do that.

**ImageBind** (Girdhar et al., 2023) is the unified-embedding paper. Six modalities share one space. Training uses image-paired data only: image–text, image–audio, image–depth, and so on. Alignment between audio and text can **emerge** even without audio–text pairs, because both were bound to images. That is a scarcity trick, not a new fusion operator. You still have coordinated towers; the image is the hub.

Plenty of **unpaired** text, plenty of unlabeled audio, fewer **paired** spectrogram–transcript rows, still fewer labeled tasks (emotion, medical, courtroom diarization). That mismatch is the scarcity half of the note. ImageBind and wav2vec 2.0 are two answers: bind through a thick modality, or pretrain the thin encoder on unlabeled hours.

---

## 2. Why we use it

Concat is the student default and grows width. Missing a modality at test time breaks naive concat. Add looks similar until the widths differ. Cross-attention is heavier and actually aligns tokens, which is what you want for captioning or transcription.

The data reason is the pyramid. Pretrain the towers where the data is thick; fuse or fine-tune where it is thin. Frozen CLIP or Whisper features plus a small fusion head is a legal project design. Training a new joint stack from 800 paired clips is usually not.

![More unpaired data than paired, than labeled tasks](files/graphics/6.3-fusion-scarcity/scarcity.png)

Co-learning (note **4.1**): the rich modality teaches the poor one. Write the counts in a report: unpaired hours, paired hours, labeled task rows. “We fused audio and video” without those numbers is incomplete.

A missing-modality plan is part of fusion, not an afterthought. Early concat with no dropout is a **joint** model that assumes every stream is present. Late towers can abstain: if audio is missing, skip that cosine. Cross-attention can mask a whole key set. Name which of those you trained.

---

## 3. Architecture

Draw two towers, then pick concat / add / cross-attention.

![Concat versus add](files/graphics/6.3-fusion-scarcity/concat-add.png)

Lab 6 will concat versus add two vectors so you feel the shape change. Concat grows \(d\); add needs a shared dimension and assumes the axes already mean the same thing.

- **Concat** \([u;v]\) is legal for any pair of widths. The next linear layer sees \(d_u+d_v\).
- **Add** \(u+v\) needs \(d_u=d_v\). If vision is 256-D and audio is 64-D, map vision first.
- **Late (CLIP-style)** keeps both vectors and compares each to a query. No concatenated blob.
- **Cross-attention** is a map over tokens, not one number. Cosine is not cross-attention. MulT is this picture when the streams are not already aligned.
- **Unified embedding (ImageBind)** keeps one vector per modality in a shared space, with images as the hub. Emergent audio–text retrieval is still a cosine, not a captioner.

The data pyramid sits under the picture: lots of unpaired text, less paired audio/video, least labeled task rows. Architecture choices that ignore the pyramid overfit the thin layer.

---

## 4. How it works, step by step

Lab 6: concat vs add on toy vectors. Project: name the fuse and what you do if audio is missing.

1. **Encode each stream** with its own tower (or a shared stem if you truly have early raw concat).
2. **Pick the fuse.** Concat or add at feature level; average logits at decision level; or let text queries attend to spectrogram keys.
3. **Name the missing-modality plan.** Replace a missing vector by 0 only if you trained that dropout. Otherwise skip the tower.
4. **Name the loss.** InfoNCE on tower outputs sees both streams **as vectors**. A captioning CE loss with cross-attention sees tokens aligned to frames. Averaging two classifiers’ logits sees neither alignment.
5. **Respect the pyramid.** Pretrain or freeze where hours are plentiful; train the small head where labels are scarce.

If the microphone dies, early fusion with no dropout has no legal input. Late fusion can still use the camera.

---

## 5. Mathematical formulas

Concat stacks features:

\[
[u;v]\in\mathbb{R}^{d_u+d_v}.
\]

Add needs matching width: \(u+v\) only if \(d_u=d_v\). Cross-attention from stream \(u\) into stream \(v\) is the usual scaled dot product:

\[
\operatorname{softmax}\bigl(Q_u K_v^{\top}/\sqrt{d}\bigr)V_v.
\]

Parameter check, ignore bias. Audio \(d_a=64\), vision \(d_v=256\):

- map vision into 64-D so you can **add**: \(W_v\in\mathbb{R}^{64\times 256}\) has \(16{,}384\) weights;
- **concat** then map to 64-D: \(W\in\mathbb{R}^{64\times 320}\) has \(20{,}480\) weights.

---

## 6. Positive points and negative points

**Positive.**

- Cross-attention can attend to a spectrogram while generating text (Whisper already does this).
- Late towers can train on each modality’s own data and abstain when a stream is missing.
- Frozen CLIP or Whisper plus a small fusion head is a legal design when paired rows are scarce.

**Negative.**

- Concat grows width and fails if a modality is missing and you never trained dropout.
- Add is illegal until the widths match; the axes still have to mean the same thing.
- Two-tower cosine is not cross-attention; you did not align a pixel with a spectrogram bin.
- Training early fusion on a tiny paired set because “multimodal needs joint data” usually destroys the pretrained towers.

**When not to.** If you only have late fusion, do not claim cross-modal alignment. If paired data is scarce, freeze the thick tower.

---

## 7. What to write in a report

Name the fusion, the missing-modality plan, and which loss sees both streams. If you only have late fusion, do not claim cross-modal alignment. If paired data is scarce, say so and justify freezing a tower.

Loss check: InfoNCE on tower outputs sees both streams **as vectors**. A captioning CE loss with cross-attention sees tokens aligned to frames. Averaging two classifiers’ logits sees neither alignment. Use the word that matches the loss.

---

## 8. Teaching this note

About **30 minutes** at the board: three fusion sketches, concat vs add with dimensions, ImageBind as a hub space, then the pyramid with made-up counts. Play the CMU 11-777 fusion lecture stretch in class (see Video). CLIP stays a named late baseline from Week 4–5; do not replay that video. Lab 6 section 3 is the tiny concat/add; do not turn this lecture into the lab.

Write \(128+128=256\) vs \(128+128\) illegal add. If the room cannot say which linear map you need to add a 256-D vision vector into 64-D audio, redo that minute.

---

## 9. Worked example

Audio encoder emits \(a\in\mathbb{R}^{128}\), image encoder emits \(v\in\mathbb{R}^{128}\).

- **Concat:** \([a;v]\in\mathbb{R}^{256}\). A linear head is \(W\in\mathbb{R}^{c\times 256}\). If the microphone dies you have no 256-vector unless you trained a missing-audio dropout (replace \(a\) by \(0\), or a learned mask token).
- **Add:** \(a+v\in\mathbb{R}^{128}\). Illegal if \(a\in\mathbb{R}^{128}\) and \(v\in\mathbb{R}^{256}\). You would first map \(v\) with \(W_v\in\mathbb{R}^{128\times 256}\).
- **Late (CLIP-style):** keep \(a\) and \(v\), score \(\cos(a,t)\) and \(\cos(v,t)\) against a text query, average the two scores. Each tower can have been pretrained on its own pairs. You did **not** align a pixel with a spectrogram bin.

Pyramid: 10{,}000 h unlabeled audio, 600 h paired transcripts (Whisper-scale is much larger; this is a seminar toy), 400 labeled emotion clips. Pretrain or freeze the audio tower on the 600 h; train the emotion head on 400. Do not train a from-scratch joint net on 400 rows.

CLIP as baseline: two towers, InfoNCE, no early concat. That is coordinated fusion with a **late** comparison. Cross-attention would be a decoder querying the other stream’s tokens. ImageBind would put audio, image, and text in one space with images as the hub. Three different pictures; one hour.

Parameter check, ignore bias. Audio \(d_a=64\), vision \(d_v=256\):

- map vision into 64-D so you can **add**: \(W_v\in\mathbb{R}^{64\times 256}\) has \(16{,}384\) weights;
- **concat** then map to 64-D: \(W\in\mathbb{R}^{64\times 320}\) has \(20{,}480\) weights.

---

## 10. Where students get stuck

- Saying “add is like concat” because both “combine.” Shapes and missing-modality behavior differ.
- Calling two-tower cosine **cross-attention**. Cosine is one number; cross-attention is a map over tokens.
- Planning to train early fusion on a tiny paired set because “multimodal needs joint data.” Freeze the thick tower.

---

## 11. Video

In class: [CMU 11-777 Fall 2023 Lecture 3.1: Multimodal Representation Fusion](https://www.youtube.com/watch?v=WL2AlMIupC4) (~71 min), about **3:25–20:00**. Pause on early versus late fusion, then on additive fusion. Week 4 already used Lecture 3.2 for coordination. Homework: [MIT Multimodal AI Spring 2026 Lecture 4](https://www.youtube.com/watch?v=0SOieOIe4HI) **1:57–10:21** (early and late fusion at **6:54**), and [ImageBind paper explained](https://www.youtube.com/watch?v=cfU_QPNcl2U) (~12 min); pause at **3:52** when six modalities share one space, and at **6:48** on InfoNCE. CLIP remains the named late baseline from earlier weeks. Early concat and cross-attention stay on the board.

---

## 12. Practice

1. Your app must work when the microphone fails but the camera works. Early fusion with no dropout, or late fusion? Why?

2. Why does add fusion require the same vector width, while concat does not?

3. Where on the pyramid would you pretrain Whisper, and where would you train a courtroom speaker-ID head?

4. Audio \(d_a=64\), vision \(d_v=256\). How many parameters is a linear map that **adds** them in 64-D (ignore bias)? How many is a concat then a map to 64-D?

5. You average CLIP-style cosines from audio and from video against one caption. Is that early, late, or cross-attention? What alignment did you **not** learn?

6. ImageBind never saw an audio–text pair. Why can audio still retrieve a caption, and why is that still not cross-attention?
