---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}

<p class="intro-lead">
  I am a final-year Ph.D. candidate in the Graduate School of Computer Science and Systems Engineering at <strong>Kyushu Institute of Technology (Kyutech)</strong>, Japan. My research focuses on <strong>Visual Speech Recognition (VSR)</strong>—automated lip-reading across <strong>English, German, and Mandarin</strong>—designing pose-aware multimodal deep learning architectures and curriculum-adapted language models that decode spoken language purely from visual lip movements.
</p>

<div class="skill-tags" aria-label="Core technical areas">
  <span class="skill-tag">Visual Speech Recognition (VSR)</span>
  <span class="skill-tag">Multimodal Deep Learning</span>
  <span class="skill-tag">PyTorch</span>
  <span class="skill-tag">Conformers &amp; Transformers</span>
  <span class="skill-tag">LLM Reconstruction (NLLB)</span>
  <span class="skill-tag">Head-Pose FiLM Modulation</span>
  <span class="skill-tag">ST-GCN</span>
  <span class="skill-tag">Micro-Expression Spotting</span>
  <span class="skill-tag">EN · JA · ZH · MS</span>
</div>

<div class="home-section-header">
  <h2>Selected Publications</h2>
  <a class="home-section-link" href="{{ base_path }}/publications/">View all {{ site.publications.size }} publications &rarr;</a>
</div>

{% assign featured_pubs = site.publications | where: "featured", true | sort: "date" | reverse %}
{% for post in featured_pubs %}
{% include publication-card.html compact=true %}
{% endfor %}

<div class="home-section-header">
  <h2>Research &amp; Featured Projects</h2>
</div>

<div class="info-card-grid">
<div class="info-card">
  <span class="info-card__eyebrow">Ph.D. Research</span>
  <h3 class="info-card__title">Visual Speech Recognition (Automated Lip-Reading)</h3>
  <p>My doctoral work tackles lip-reading under real-world visual and acoustic challenges—including silent-speech interfaces, noisy environments, and unconstrained non-frontal head poses across <strong>English, German, and Mandarin</strong>. I develop two-stage phoneme-centric frameworks combining spatiotemporal visual encoders, dense lip-landmark graphs (ST-GCN), head-pose-conditioned FiLM modulation, and progressive error curriculum training (PECT) for NLLB-based sentence reconstruction.</p>
</div>
<div class="info-card info-card--accent">
  <span class="info-card__eyebrow">Media &amp; Industry Collaboration</span>
  <h3 class="info-card__title">NHK TV Program Collaboration — <em>Butterfly Effect</em></h3>
  <p>Collaborated with the <strong>NHK TV <em>Butterfly Effect</em></strong> production team to apply deep-learning visual speech recognition to silent historical German speech footage (Hitler's speech scenes). Trained models on German Parliament speech data to handle extreme real-world constraints including missing audio, low archival video resolution, large head-pose shifts, and frequent partial facial occlusion.</p>
</div>
<div class="info-card">
  <span class="info-card__eyebrow">Master's Research</span>
  <h3 class="info-card__title">Facial Micro- and Macro-Expression Spotting</h3>
  <p>Prior to my Ph.D., I investigated detecting brief, involuntary facial micro-expressions (&lt;0.5s) in long video recordings to support non-verbal communication for ALS patients. I proposed <strong>LGNMNet-RF</strong>, leveraging Motion History Images (MHI), MobileNetV3 with MagFace loss, and Random Forest classification—building strong foundations in fine-grained facial spatio-temporal modeling.</p>
</div>
</div>

<div class="home-section-header">
  <h2>Education</h2>
  <a class="home-section-link" href="{{ base_path }}/cv/">Full CV &rarr;</a>
</div>

<ul class="edu-list">
  <li class="edu-item">
    <span class="edu-item__degree">Ph.D. Candidate in Computer Science and Systems Engineering</span>
    <span class="edu-item__school">Kyushu Institute of Technology (Kyutech), Fukuoka, Japan</span>
  </li>
  <li class="edu-item">
    <span class="edu-item__degree">M.Eng. in Computer Science and Systems Engineering</span>
    <span class="edu-item__school">Kyushu Institute of Technology (Kyutech), Fukuoka, Japan</span>
  </li>
  <li class="edu-item">
    <span class="edu-item__degree">B.Eng. (Hons.) in Electronics Engineering (Robotics and Automation)</span>
    <span class="edu-item__school">Multimedia University (MMU), Malaysia</span>
  </li>
</ul>

<div class="home-section-header">
  <h2>Leadership &amp; Community</h2>
</div>

<div class="info-card-grid info-card-grid--two">
<div class="info-card">
  <h3 class="info-card__title">Campus Leadership &amp; Awards</h3>
  <ul>
    <li><strong>Kyutech Festival (KITFES)</strong> (2023–2026): Managed multicultural food stalls — <strong>Top Sales Award (2024, 2025 &amp; 2026)</strong></li>
    <li><strong>Kyutech Foreign Student Association (KITFSA)</strong>: Representative (2023–2025)</li>
    <li><strong>Cheers Club (Foreign Student Society)</strong>: President (2023–2024)</li>
  </ul>
</div>
<div class="info-card">
  <h3 class="info-card__title">Volunteer &amp; Cultural Exchange</h3>
  <ul>
    <li>Kumamoto Disaster Relief Volunteer (2026) &amp; Iizuka Yamakasa Member (2026)</li>
    <li>Iizuka City Hall English &amp; Japanese Speech Contest — MC &amp; Participant (2024)</li>
    <li>Kaho High School English Culture Presentation (2023–2024) &amp; Iizuka Foodbank Volunteer (2023)</li>
    <li>Fukuoka &amp; Kitakyushu Catholic Church Youth</li>
  </ul>
</div>
</div>

<div class="home-section-header">
  <h2>Beyond Research</h2>
</div>

<div class="info-card-grid info-card-grid--two">
<div class="info-card">
  <h3 class="info-card__title">Badminton</h3>
  <p>Avid competitive player and <strong>Fukuoka 25th StarCup D-Class Champion</strong>. Go-to all-around racket: <strong>Yonex Arcsaber 11 Pro</strong>, paired with the <strong>Li-Ning Axforce 90 Tiger</strong> for singles.</p>
</div>
<div class="info-card">
  <h3 class="info-card__title">Languages, Music &amp; Travel</h3>
  <p>I speak <strong>English, Bahasa Malaysia, Mandarin, and Japanese</strong> (and hope to learn Korean next). I enjoy J-Pop/J-Rock and pop-rock (<strong>RADWIMPS</strong>, <strong>Tani Yuuki</strong>, <strong>Coldplay</strong>, <strong>OneRepublic</strong>) and have traveled across Malaysia, Japan, Korea, Spain, China, Thailand, and the Philippines.</p>
</div>
</div>
