---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

## Education
* **Ph.D. Candidate**, Graduate School of Computer Science and Systems Engineering — *Kyushu Institute of Technology (Kyutech)*, Fukuoka, Japan
  * Research Focus: Visual Speech Recognition (Automated Lip-Reading), Multimodal Deep Learning, Pose-Aware Feature Modulation, and LLM-Based Phoneme-to-Text Reconstruction
* **M.Eng.**, Graduate School of Computer Science and Systems Engineering — *Kyushu Institute of Technology (Kyutech)*, Fukuoka, Japan
  * Research Focus: Facial Micro- and Macro-Expression Spotting using Motion History Images (MHI)
* **B.Eng. (Hons.) in Electronics Engineering (Robotics and Automation)** — *Multimedia University (MMU)*, Malaysia

## Research & Project Experience
* **Doctoral Researcher — Visual Speech Recognition (VSR)**, *Kyushu Institute of Technology*
  * Designed phoneme-centric two-stage VSR frameworks combining visual encoders (3D CNN, ResNet-18, Conformer) with geometric cues (ST-GCN lip landmarks, 3-DoF head-pose FiLM / dynamic FiLM modulation).
  * Developed **PECT**, a two-phase curriculum learning framework adapting NLLB-1.3B to realistic VSR phoneme errors across LRS2 and LRS3.
* **Media Research Collaboration — NHK TV (*Butterfly Effect*)**
  * Developed deep-learning German visual speech recognition models trained on German Parliament footage to transcribe silent, low-resolution archival footage under severe head-pose variation and occlusion.
* **Master's Researcher — Micro-Expression Spotting**, *Kyushu Institute of Technology*
  * Proposed **LGNMNet-RF**, combining Motion History Images (MHI), MobileNetV3 with MagFace loss, and Random Forest classification for subtle facial expression interval detection on CAS(ME)² and SAMM-LV.

## Technical Skills
* **Deep Learning & Architectures:** PyTorch, Multimodal Fusion, Conformers, Vision Transformers, ResNet, ST-GCN, Feature-wise Linear Modulation (FiLM), Hybrid CTC/Attention
* **Language Models & Speech:** Encoder–Decoder LLMs (NLLB-1.3B, BART, Flan-T5), Curriculum Learning, ARPAbet G2P (NVIDIA NeMo, SoundChoice), Visual Speech Recognition (LRS2, LRS3, LRW)
* **Computer Vision:** Facial Landmark & Head-Pose Estimation (MediaPipe, RetinaFace, 6DRepNet), Motion History Images (MHI), Optical Flow & Optical Strain, OpenCV, Scikit-learn
* **Languages:** English, Bahasa Malaysia, Mandarin, Japanese

## Publications
{% for category in site.publication_category %}
  {% assign cat_posts = site.publications | where: "category", category[0] | sort: "date" | reverse %}
  {% if cat_posts.size > 0 %}
### {{ category[1].title }}
<ul>
{% for post in cat_posts %}
  <li>
    <strong><a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a></strong><br/>
    <span class="cv-pub-citation">{{ post.citation }}</span>
  </li>
{% endfor %}
</ul>
  {% endif %}
{% endfor %}

## Leadership, Awards & Community
* **Kyutech Festival (KITFES)** — Top Sales Award (2024, 2025, 2026); managed multicultural cuisine stalls
* **Kyutech Foreign Student Association (KITFSA)** — Representative (2023–2025)
* **Cheers Club (Foreign Student Society)** — President (2023–2024)
* **Fukuoka 25th StarCup Badminton Tournament** — D-Class Champion
* **Community & Volunteer Service** — Kumamoto Disaster Relief Volunteer (2026), Iizuka Yamakasa Member (2026), Iizuka City Hall English & Japanese Speech Contest MC & Participant (2024), Kaho High School English Culture Presentation (2023–2024), Iizuka Foodbank Volunteer (2023), Fukuoka & Kitakyushu Catholic Church Youth
