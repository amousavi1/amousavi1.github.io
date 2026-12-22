---
name: course-materials-orchestrator
description: Orchestrates DATA 443/643 weekly updates from video, university-course, and paper scouts. Use when editing a 643 week, broadening narrow notes, adding Most relevant papers, or keeping slides and materials in sync.
---

# Course materials orchestrator

Turn scout reports into a broader, current DATA 443/643 week. Keep the existing pattern: notes, slides, labs, videos, readings, discussion.

## Course files

- Catalog: `website-only/scripts/data_643_catalog.py`
- Notes markdown: `643/files/*.md`
- Slides source: `website-only/scripts/export_643_slides_pdf.py`
- Build notes/PDFs: `website-only/scripts/build_data_643.py`
- Week pages: `643/data-643-week-N.html`
- Hub: `643/data-643.html`

## Edit rules

- Keep slides and lecture notes aligned. If notes change, update the matching slide deck and rebuild PDFs.
- Broaden a week that is too narrow. For Week 1 that means tokenization, GloVe/fastText, and a preview of contextual embeddings, without teaching attention.
- Add a **Most relevant papers** section with the five papers from the papers scout.
- Add a **Related university courses** section from the university scout.
- Refresh videos from the YouTube scout. Keep in-class vs homework labels.
- Update stale examples (model names, file sizes, course years).
- Never write that a paper was declined, rejected, or not accepted.
- After content edits, update `SITE_LAST_UPDATED` in `website-only/assets/js/site.js` and the footer `<time class="js-site-last-updated">` stamps on changed pages.
- Commit and push `origin main` and `origin main:master` unless the user said not to.

## Week 1 starting point

Topic: Neural networks, tokens, and word embeddings. Notes: 1.1–1.5 and Lab 1. Keep GloVe, BPE, and the five most relevant papers on the week page.

## Week 2 starting point

Topic: Sequence models, RNNs, BPTT, vanishing/exploding gradients, LSTMs, GRUs, and the seq2seq bottleneck. Notes: 2.1–2.4 and Lab 2. Do not teach attention this week. Keep the five most relevant papers on the week page.

## Week 3 starting point

Topic: Attention, self-attention QKV, the transformer block, GPT vs BERT. Notes: 3.1–3.4 and Lab 3. Do not steal Week 4 ViT or CLIP. Keep the five most relevant papers on the week page.

## Week 4 starting point

Topic: Multimodal jobs, joint vs coordinated towers, vision transformers on patches, contrastive InfoNCE, and zero-shot prompts. Notes: 4.1–4.3 and Lab 4. Week 5 owns the full CLIP and BLIP papers; this week is the loss, the patch recipe, and the five multimodal jobs. Keep the five most relevant papers on the week page.

## Week 5 starting point

Topic: Vision–language models, full CLIP, BLIP captioning, ITC/ITM/LM, retrieval metrics, bias probes, and robustness. Notes: 5.1–5.3 and Lab 5. Week 4 already taught the InfoNCE and zero-shot stretch; this week is the product, the decoder, and the probes. Week 6 owns audio, spectrograms, and Whisper as a speech model. Keep the five most relevant papers on the week page.
