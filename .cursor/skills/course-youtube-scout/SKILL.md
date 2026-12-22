---
name: course-youtube-scout
description: Finds and verifies YouTube lectures and explainers for a DATA 443/643 week. Use when updating course videos, searching for classroom clips, or when the user asks for YouTube videos on a weekly topic.
---

# Course YouTube scout

Find current, classroom-usable YouTube videos for one DATA 443/643 week.

## Rules

- Prefer university lectures, Karpathy, 3Blue1Brown, StatQuest, and paper-author talks.
- Keep a short in-class clip (about 10–20 minutes) plus homework videos.
- Verify each URL still resolves. Record title, channel, duration if known, and the watch segment.
- Do not invent video IDs. If a link cannot be verified, drop it.
- Match the week's topic. Do not steal Week 3 attention videos for Week 1.

## Output

Return 6–10 videos, each with:

- title and URL
- why it belongs this week
- in-class vs homework
- pause timestamps if useful
- any existing course video that is stale or too narrow

## Week 1 topic

Neural networks, gradient descent, word embeddings, tokenization, and the LLM stack.

## Week 2 topic

RNNs, vanishing gradients, LSTMs, GRUs, and seq2seq. Do not steal Week 3 attention videos. If a lecture mixes RNNs and attention, assign only the RNN portion.

## Week 3 topic

Attention, self-attention, transformers, GPT, and BERT. Do not steal Week 4 ViT or CLIP videos. If a lecture mixes RNNs and attention, assign only the attention portion.

## Week 4 topic

Multimodal foundations, vision transformers, contrastive learning, and zero-shot transfer. Do not steal Week 5 BLIP, captioning, or retrieval-bias videos. If a CLIP video covers the full paper, assign only the two-tower, InfoNCE, and zero-shot stretch.

## Week 5 topic

Vision–language models: full CLIP, BLIP and captioning, retrieval, bias, and robustness. Do not steal Week 4 patch/InfoNCE lectures or Week 6 audio/Whisper lectures. Whisper may appear only as a short encoder–decoder analog for captioning.
