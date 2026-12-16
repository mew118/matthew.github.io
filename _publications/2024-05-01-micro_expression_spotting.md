---
title: "LGNMNet-RF: Micro-Expression Detection Using Motion History Images"
collection: publications
category: manuscripts
featured: true
badge: "MDPI Algorithms · 2024"
highlight: "CAS(ME)²: 0.3019 · SAMM-LV: 0.3604 ME F1"
authors: "<strong>Matthew Teng Kit Khinn</strong>, Haibo Zhang, Takeshi Saitoh"
teaser: "publications/lgnmnet-rf.png"
teaser_caption: "Overall architecture of LGNMNet-RF: XDoG-filtered MHI pre-processing, MobileNetV3 + MagFace feature extraction, Random Forest classification, and Savitzky–Golay / pair-merge post-processing."
permalink: /publication/2024-11-01-lgnmnet-rf-micro-expression-detection
excerpt: 'We propose LGNMNet-RF, a lightweight network combining Motion History Images and receptive field enhancements for facial micro-expression detection.'
date: 2024-11-01
venue: 'Algorithms'
paperurl: 'https://www.mdpi.com/1999-4893/17/11/491'
citation: 'Teng, M. K. K., Zhang, H., &amp; Saitoh, T. (2024). &quot;LGNMNet-RF: Micro-Expression Detection Using Motion History Images.&quot; <i>Algorithms</i>, 17(11), 491.'
---

Published in ***Algorithms*** (MDPI, Vol. 17, Issue 11, Article 491, November 2024 — Open Access).

Facial micro-expressions (MEs) are brief, involuntary movements lasting under 0.5 seconds that are challenging to spot in long videos alongside longer macro-expressions (MaEs). Conventional optical flow approaches only capture pixel differences between two consecutive frames. This paper proposes **LGNMNet-RF**, which encodes multi-frame facial motion into XDoG-filtered **Motion History Images (MHI)** and extracts discriminative features using a lightweight **MobileNetV3** backbone trained with combined cross-entropy and **MagFace** loss. To match the temporal decay characteristics of MHI, we introduce temporally extended Intersection-over-Minimum (IML) pseudo-labeling, pair the embeddings with a **Random Forest** classifier for robustness on small imbalanced datasets, and apply Savitzky–Golay smoothing with pair-merge post-processing. Evaluated via Leave-One-Subject-Out (LOSO) cross-validation under the MEGC2021 protocol, LGNMNet-RF achieves micro-expression F1-scores of **0.3019** on CAS(ME)² (0.3594 overall) and **0.3604** on SAMM-LV (0.4118 overall), outperforming optical-flow-based baselines.