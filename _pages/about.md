---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a Ph.D. student in [Smart Sound Lab](https://sound.kaist.ac.kr/) at KAIST, advised by Prof. [Jung-Woo Choi](https://sound.kaist.ac.kr/members/professor). 

I received my B.S. in Mechanical Engineering and Electrical Engineering (double major) from KAIST, and my M.S. in Electrical Engineering from KAIST. I will receive my Ph.D. in Electrical Engineering from KAIST in February 2027. 
During my Ph.D., I was a Research Scientist Intern at Meta Reality Labs. 

My research interest includes anomalous sound detection, self-supervised learning, and audio signal processing. I am always open to collaborations, please feel free to reach out!
<!-- I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->


# 🔥 News
<!-- To add news: copy one <tr> ... </tr> block. Markdown (links, **bold**) works inside <td markdown="span">. -->
<table class="news-table">
  <tr>
    <th>Dec 2026</th>
    <td markdown="span"> Successfully defended my Ph.D.!</td>
  </tr>
  <tr>
    <th>Sep 2026</th>
    <td markdown="span"> One paper submitted to ICASSP 2027</td>
  </tr>
</table>



# 📖 Education
<!-- To add a degree: copy one <div class="edu-item"> ... </div> block.
     Logo: put the image in images/ and set its path in <img src>. It is scaled to the logo column width (.edu-logo in main.scss).
     Markdown (links, **bold**) works inside lines marked markdown="span". -->
<div class="edu-list">

  <div class="edu-item">
    <div class="edu-logo"><img src="images/KAIST_logo.png" alt="KAIST"></div>
    <div class="edu-body">
      <div class="edu-head">
        <span class="edu-degree">Ph.D. in Electrical Engineering</span>
        <span class="edu-date">Mar 2022 – Feb 2027 (expected)</span>
      </div>
      <div class="edu-school">KAIST, Daejeon, Korea</div>
      <div class="edu-detail" markdown="span">Advisor: Prof. [Jung-Woo Choi](https://sound.kaist.ac.kr/members/professor)</div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><img src="images/KAIST_logo.png" alt="KAIST"></div>
    <div class="edu-body">
      <div class="edu-head">
        <span class="edu-degree">M.S. in Electrical Engineering</span>
        <span class="edu-date">Mar 2020 – Feb 2022</span>
      </div>
      <div class="edu-school">KAIST, Daejeon, Korea</div>
      <div class="edu-detail" markdown="span">Advisor: Prof. [Jung-Woo Choi](https://sound.kaist.ac.kr/members/professor)</div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><img src="images/KAIST_logo.png" alt="KAIST"></div>
    <div class="edu-body">
      <div class="edu-head">
        <span class="edu-degree">B.S. in Mechanical Engineering</span>
        <span class="edu-date">Mar 2015 – Feb 2020</span>
      </div>
      <div class="edu-degree">B.S. in Electrical Engineering</div>
      <div class="edu-school">KAIST, Daejeon, Korea</div>
      <div class="edu-detail" markdown="span">Double Major</div>
    </div>
  </div>

</div>



# 💼 Experience
<!-- Same layout and styles as Education (.edu-* in main.scss).
     To add a position: copy one <div class="edu-item"> ... </div> block.
     Logos: images/meta_animated.gif, images/SK_innovation_logo.jpg -->
<div class="edu-list">

  <div class="edu-item">
    <div class="edu-logo"><img src="images/meta_animated.gif" alt="Meta"></div>
    <div class="edu-body">
      <div class="edu-head">
        <span class="edu-degree">Research Scientist Intern</span>
        <span class="edu-date">Sep 2024 – Dec 2024</span>
      </div>
      <div class="edu-school">Meta Reality Labs, Redmond, WA, United States</div>
      <div class="edu-detail" markdown="span">Advisor: [Buye Xu](https://scholar.google.com/citations?user=EmGf8k0AAAAJ)</div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><img src="images/SK_innovation_logo.jpg" alt="SK Innovation"></div>
    <div class="edu-body">
      <div class="edu-head">
        <span class="edu-degree">Research Intern</span>
        <span class="edu-date">Jul 2018 – Aug 2018</span>
      </div>
      <div class="edu-school">SK Innovation, Ulsan, Korea</div>
      <!-- <div class="edu-detail" markdown="span">Team / project / mentor</div> -->
    </div>
  </div>

</div>



# 📝 Publications
<!-- To add a paper: copy one <div class="pub-item"> ... </div> block (newest first).
     Badge: short venue name. Put your name in **bold**.
     Links: uncomment <div class="pub-links">, fill in the URLs, delete buttons you don't need.
     Icons go before the label, e.g. <i class="ai ai-arxiv"></i> arXiv, <i class="fas fa-file-pdf"></i> PDF, <i class="fab fa-github"></i> Code. -->
<div class="pub-list">

  <div class="pub-item">
    <div class="pub-badge-col"><span class="pub-badge">arXiv</span></div>
    <div class="pub-body">
      <div class="pub-title">PerMix: Anomalous sound detection by predicting the perturbation ratio of mixed samples</div>
      <div class="pub-authors" markdown="span">**Jihoon Choi**, Jung-Woo Choi</div>
      <div class="pub-venue">submitted to ICASSP, 2027</div>
      <div class="pub-links">
        <a class="pub-btn" href="https://arxiv.org/abs/2610.31434" target="_blank" rel="noopener"><i class="ai ai-arxiv"></i> arXiv</a>
        <a class="pub-btn" href="https://github.com/kaistss/PerMix" target="_blank" rel="noopener"><i class="fab fa-github"></i> Code</a>
      </div>
    </div>
  </div>


  <div class="pub-item">
    <div class="pub-badge-col"><span class="pub-badge">ICSV</span></div>
    <div class="pub-body">
      <div class="pub-title">Description on 2025 ICSV AI Challenge: Anomalous drone detection from sounds recorded in noisy environments</div>
      <div class="pub-authors" markdown="span">Seojin Park, **Jihoon Choi**, Jung-Woo Choi</div>
      <div class="pub-venue">31st International Congress on Sound and Vibration (ICSV), 2025</div>
      <div class="pub-links">
        <a class="pub-btn" href="https://www.scopus.com/pages/publications/105044591712" target="_blank" rel="noopener"><i class="fas fa-file-alt"></i> Scopus</a>
      </div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-badge-col"><span class="pub-badge">INTER-NOISE</span></div>
    <div class="pub-body">
      <div class="pub-title">Integrating mixup and ArcFace for enhanced anomalous sound detection</div>
      <div class="pub-authors" markdown="span">**Jihoon Choi**, Jung-Woo Choi</div>
      <div class="pub-venue">INTER-NOISE, 2024</div>
      <div class="pub-links">
        <a class="pub-btn" href="files/choi2024internoise.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf"></i> PDF</a>
        <a class="pub-btn" href="https://doi.org/10.3397/IN_2024_3869" target="_blank" rel="noopener"><i class="fas fa-file-alt"></i> Paper</a>
      </div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-badge-col"><span class="pub-badge">INTER-NOISE</span></div>
    <div class="pub-body">
      <div class="pub-title">Prediction-segmentation tasks for self-supervision of anomaly detection networks under noisy conditions</div>
      <div class="pub-authors" markdown="span">**Jihoon Choi**, Gyouk Chu, Jung-Woo Choi</div>
      <div class="pub-venue">INTER-NOISE, 2023</div>
      <div class="pub-links">
        <a class="pub-btn" href="files/choi2023internoise.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf"></i> PDF</a>
        <a class="pub-btn" href="https://doi.org/10.3397/IN_2023_0331" target="_blank" rel="noopener"><i class="fas fa-file-alt"></i> Paper</a>
      </div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-badge-col"><span class="pub-badge">MSSP</span></div>
    <div class="pub-body">
      <div class="pub-title">Noise-based self-supervised anomaly detection in washing machines using a deep neural network with operational information</div>
      <div class="pub-authors" markdown="span">Yusun Shul, Wonjun Yi, **Jihoon Choi**, Dong-Soo Kang, Jung-Woo Choi</div>
      <div class="pub-venue">Mechanical Systems and Signal Processing (MSSP), 2023</div>
      <div class="pub-links">
        <a class="pub-btn" href="https://doi.org/10.1016/j.ymssp.2023.110102" target="_blank" rel="noopener"><i class="fas fa-file-alt"></i> Paper</a>
      </div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-badge-col"><span class="pub-badge">ICA</span></div>
    <div class="pub-body">
      <div class="pub-title">Multitask learning for acoustic anomaly detection of machine sounds</div>
      <div class="pub-authors" markdown="span">**Jihoon Choi**, Jung-Woo Choi</div>
      <div class="pub-venue">24th International Congress on Acoustics (ICA), 2022</div>
      <div class="pub-links">
        <a class="pub-btn" href="files/choi2022ica.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf"></i> PDF</a>
        <a class="pub-btn" href="https://www.scopus.com/pages/publications/85192557615" target="_blank" rel="noopener"><i class="fas fa-file-alt"></i> Scopus</a>
      </div>
    </div>
  </div>

</div>



# 🚀 Projects
<!-- Same layout as Education/Experience (.edu-* in main.scss), with an organization
     badge (same style as the Publications venue badge) instead of a logo.
     To add a project: copy one <div class="edu-item"> ... </div> block (newest first). -->
<div class="edu-list">

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">SM Instruments</span></div>
    <div class="edu-body">
      <div class="edu-degree">Development of SoC and Ultrasound-Based AI High-Speed Gas Leak Detection Technology for Preventing Gas Explosions and Human Casualties</div>
      <div class="edu-row"><span>SM Instruments</span><span>2025 – 2027</span></div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">Samsung Electronics</span></div>
    <div class="edu-body">
      <div class="edu-degree">Development of active abnormality diagnosis AI technology</div>
      <div class="edu-row"><span>Samsung Electronics</span><span>2023 – 2024</span></div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">LG Electronics</span></div>
    <div class="edu-body">
      <div class="edu-degree">Noise-based anomaly detection in washing machines</div>
      <div class="edu-row"><span>LG Electronics</span><span>2021 – 2023</span></div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">KAERI</span></div>
    <div class="edu-body">
      <div class="edu-degree">Intelligent fault diagnosis and prediction for NPP pressure boundary components using deep neural network</div>
      <div class="edu-row"><span>Korea Atomic Energy Research Institute</span><span>2020 – 2022</span></div>
    </div>
  </div>

</div>



<!-- Awards: hidden for now. To show it, remove these comment marks and
     uncomment the "Awards" item in _data/navigation.yml.
# 🏆 Awards
- *2021.10* Award name, Organization
-->



# 🧿 Activities
<!-- Grouped by type under a small text heading (<div class="sub-heading">).
     To add an activity: copy one <div class="act-entry"> ... </div> into the right group.
     The house icon links to a website; delete the <a class="edu-icon-link"> part if there is none. -->

<div class="sub-heading">Organizing</div>
<div class="act-list">
  <div class="act-entry">
    <div class="edu-degree">ICSV31 AI Challenge <a class="edu-icon-link" href="https://icsv31aichallenge.github.io/ICSV31-AI-Challenge" target="_blank" rel="noopener" aria-label="Website"><i class="fas fa-home"></i></a></div>
    <div class="edu-row"><span>Anomalous Sound Detection Challenge for Drone Fault Diagnosis in Noisy Environments</span><span>2025</span></div>
  </div>
  <div class="act-entry">
    <div class="edu-degree">1st KSNVE AI Challenge <a class="edu-icon-link" href="https://ksnve.notion.site/1st-KSNVE-2024-AI-Challenge-c60244cf31504144b85d73ad1b34e146" target="_blank" rel="noopener" aria-label="Website"><i class="fas fa-home"></i></a></div>
    <div class="edu-row"><span>Anomaly Detection Challenge Using Speed Variable Bearing Vibration Dataset</span><span>2024</span></div>
  </div>
</div>

<div class="sub-heading">Reviewing</div>
<div class="act-list">
  <div class="act-entry">
    <div class="edu-degree">Mechanical Systems and Signal Processing</div>
    <div class="edu-row"><span>Journal reviewer</span><span>2023, 2026</span></div>
  </div>
  <div class="act-entry">
    <div class="edu-degree">Neurocomputing</div>
    <div class="edu-row"><span>Journal reviewer</span><span>2026</span></div>
  </div>
</div>

<div class="sub-heading">Presentation</div>
<div class="act-list">
  <div class="act-entry">
    <div class="edu-degree">The 13th Machine Learning and Big Data Course (Basic and Practical)</div>
    <div class="edu-row"><span>Seongnam-KAIST Next Generation ICT Research Center, Seongnam, Korea</span><span>2023</span></div>
  </div>
  <div class="act-entry">
    <div class="edu-degree">Artificial Intelligence Training Session</div>
    <div class="edu-row"><span>The Korean Society for Noise and Vibration Engineering AI Innovation Committee, Seoul, Korea</span><span>2022</span></div>
  </div>
</div>



# 📚 Teaching Assistant
<!-- Same layout as Activities: course code + name as the title, then one
     <div class="edu-row"> per role (role | semesters).
     To add a course: copy one <div class="act-entry"> ... </div> block. -->
<div class="act-list">
  <div class="act-entry">
    <div class="edu-degree">Pre-Semiconductor Research Program (Pre-SRP)</div>
    <div class="edu-row"><span>Teaching Assistant</span><span>Summer 2023, Winter 2023</span></div>
  </div>
  <div class="act-entry">
    <div class="edu-degree">[EE488] Special Topics in Electrical Engineering – AI Convergence Capstone Design</div>
    <div class="edu-row"><span>Head Teaching Assistant</span><span>Spring 2022, Spring 2023</span></div>
  </div>
  <div class="act-entry">
    <div class="edu-degree">[EE202] Signals and Systems</div>
    <div class="edu-row"><span>Head Teaching Assistant</span><span>Fall 2022</span></div>
    <div class="edu-row"><span>Teaching Assistant</span><span>Spring 2022, Fall 2023, Winter 2023</span></div>
  </div>
  <div class="act-entry">
    <div class="edu-degree">[EE495] Individual Study</div>
    <div class="edu-row"><span>Teaching Assistant</span><span>Winter 2020, Winter 2022</span></div>
  </div>
</div>



# 🛠 Skills & Hobbies
<!-- Same table style as News: category on the left, items on the right.
     To add a category: copy one <tr> ... </tr> row. -->
<table class="news-table">
  <tr><th>Programming</th><td>Python, C, C++, MATLAB</td></tr>
  <tr><th>Frameworks</th><td>PyTorch, TensorFlow</td></tr>
  <tr><th>Tools</th><td>Docker</td></tr>
  <tr><th>Languages</th><td>Korean (Native), English (Fluent)</td></tr>
  <tr><th>Hobbies</th><td>Badminton, Running, Guitar, Video games</td></tr>
</table>


<!-- # 💬 Invited Talks -->
<!-- - *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
<!-- - *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->