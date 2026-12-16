---
title: "Curriculum-Based Noise Adaptation for Phoneme-to-Text Reconstruction in Visual Speech Recognition"
collection: publications
category: preprints
featured: true
badge: "arXiv Preprint · 2026"
highlight: "LRS2: 22.0% · LRS3: 29.7% WER · 0× Inference Overhead"
authors: "<strong>Matthew Kit Khinn Teng</strong>, Haibo Zhang, Takeshi Saitoh"
teaser: "publications/pect-nllb.png"
teaser_caption: "Overview of PECT: two-phase curriculum progressing from synthetic phoneme perturbations (Phase 1) to 5-fold out-of-fold LRS2+LRS3 pseudo-label adaptation (Phase 2) for NLLB-1.3B."
permalink: /publication/2026-10-01-curriculum-noise-adaptation-phoneme-to-text-vsr
excerpt: 'A progressive error curriculum training strategy for robust phoneme-to-text sequence reconstruction in visual speech recognition.'
date: 2026-10-01
venue: 'arXiv preprint arXiv:2609.20839'
paperurl: 'https://arxiv.org/pdf/2609.20839'
citation: 'Teng, M. K. K., Zhang, H., &amp; Saitoh, T. (2026). &quot;Curriculum-Based Noise Adaptation for Phoneme-to-Text Reconstruction in Visual Speech Recognition.&quot; <i>arXiv preprint arXiv:2609.20839</i>.'
---

Preprint available on [arXiv:2609.20839](https://arxiv.org/abs/2609.20839).

In two-stage phoneme-centric visual speech recognition, language models trained on clean phoneme transcriptions or simple heuristic noise often fail to handle realistic, visually confusable phoneme errors produced by the visual frontend at test time. This paper proposes **Progressive Error Curriculum Training (PECT)**, a two-phase adaptation strategy for **NLLB-1.3B** phoneme-to-text reconstruction that keeps the Stage 1 visual frontend fixed and adds zero inference latency overhead. **Phase 1** trains the reconstruction model on controlled synthetic phoneme perturbations (20% random insertions, deletions, and substitutions), and **Phase 2** adapts the model on pooled 5-fold out-of-fold recognizer-generated pseudo-labels from LRS2 and LRS3. Across six distinct Stage 1 VSR frontends (V-ASR, PV-ASR, and HP-VSR variants), PECT consistently lowers WER—reducing WER from **23.3% to 22.0%** on LRS2 (HP-VSR-FiLMFuse L4) and from **30.3% to 29.7%** on LRS3 (HP-VSR-ResFiLM)—with paired bootstrap significance tests and granular error analyses confirming fewer word substitutions and hallucinated insertions.
