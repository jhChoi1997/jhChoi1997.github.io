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
      <div class="edu-detail" markdown="span">Advisor: Prof. Jung-Woo Choi</div>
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
      <div class="edu-detail" markdown="span">Advisor: Prof. Jung-Woo Choi</div>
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
        <a class="pub-btn" href="https://arxiv.org/pdf/2610.31434" target="_blank" rel="noopener"><i class="ai ai-arxiv"></i> arXiv</a>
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
      <!-- <div class="pub-links">
        <a class="pub-btn" href="PDF_URL">PDF</a>
        <a class="pub-btn" href="DOI_URL">DOI</a>
        <a class="pub-btn" href="CODE_URL">Code</a>
      </div> -->
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-badge-col"><span class="pub-badge">INTER-NOISE</span></div>
    <div class="pub-body">
      <div class="pub-title">Prediction-segmentation tasks for self-supervision of anomaly detection networks under noisy conditions</div>
      <div class="pub-authors" markdown="span">**Jihoon Choi**, Gyouk Chu, Jung-Woo Choi</div>
      <div class="pub-venue">INTER-NOISE, 2023</div>
      <!-- <div class="pub-links">
        <a class="pub-btn" href="PDF_URL">PDF</a>
        <a class="pub-btn" href="DOI_URL">DOI</a>
        <a class="pub-btn" href="CODE_URL">Code</a>
      </div> -->
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-badge-col"><span class="pub-badge">MSSP</span></div>
    <div class="pub-body">
      <div class="pub-title">Noise-based self-supervised anomaly detection in washing machines using a deep neural network with operational information</div>
      <div class="pub-authors" markdown="span">Yusun Shul, Wonjun Yi, **Jihoon Choi**, Dong-Soo Kang, Jung-Woo Choi</div>
      <div class="pub-venue">Mechanical Systems and Signal Processing (MSSP), 2023</div>
      <div class="pub-links">
        <a class="pub-btn" href="https://www.sciencedirect.com/science/article/pii/S0888327023000092" target="_blank" rel="noopener"><i class="fas fa-file-alt"></i> Paper</a>
      </div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-badge-col"><span class="pub-badge">ICA</span></div>
    <div class="pub-body">
      <div class="pub-title">Multi-task learning for acoustic anomaly detection of machine sounds</div>
      <div class="pub-authors" markdown="span">**Jihoon Choi**, Jung-Woo Choi</div>
      <div class="pub-venue">24th International Congress on Acoustics (ICA), 2022</div>
      <!-- <div class="pub-links">
        <a class="pub-btn" href="PDF_URL">PDF</a>
        <a class="pub-btn" href="DOI_URL">DOI</a>
        <a class="pub-btn" href="CODE_URL">Code</a>
      </div> -->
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
      <div class="edu-head">
        <span class="edu-degree">Development of SoC and Ultrasound-Based AI High-Speed Gas Leak Detection Technology for Preventing Gas Explosions and Human Casualties</span>
        <span class="edu-date">2025 – present</span>
      </div>
      <div class="edu-school">SM Instruments</div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">Samsung</span></div>
    <div class="edu-body">
      <div class="edu-head">
        <span class="edu-degree">Development of active abnormality diagnosis AI technology</span>
        <span class="edu-date">2023 – 2024</span>
      </div>
      <div class="edu-school">Samsung Electronics</div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">LG</span></div>
    <div class="edu-body">
      <div class="edu-head">
        <span class="edu-degree">Noise-based anomaly detection in washing machines</span>
        <span class="edu-date">2021 – 2023</span>
      </div>
      <div class="edu-school">LG Electronics</div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">KAERI</span></div>
    <div class="edu-body">
      <div class="edu-head">
        <span class="edu-degree">Deep learning-based intellectual fault diagnosis and prediction on nuclear reactor pressure system</span>
        <span class="edu-date">2020 – 2022</span>
      </div>
      <div class="edu-school">Korea Atomic Energy Research Institute</div>
    </div>
  </div>

</div>



<!-- Awards: hidden for now. To show it, remove these comment marks and
     uncomment the "Awards" item in _data/navigation.yml.
# 🏆 Awards
- *2021.10* Award name, Organization
-->



# 🧿 Activities
<!-- Grouped by type: the group name sits in the left column, its entries stack on the right.
     To add an activity: copy one <div class="act-entry"> ... </div> into the right group.
     The house icon links to a website; delete the <a class="edu-icon-link"> part if there is none. -->
<div class="edu-list">

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">Organizing</span></div>
    <div class="edu-body">
      <div class="act-entry">
        <div class="edu-head">
          <span class="edu-degree">ICSV31 AI Challenge <a class="edu-icon-link" href="https://icsv31aichallenge.github.io/ICSV31-AI-Challenge" target="_blank" rel="noopener" aria-label="Website"><i class="fas fa-home"></i></a></span>
          <span class="edu-date">2025</span>
        </div>
        <div class="edu-school">Anomalous Sound Detection Challenge for Drone Fault Diagnosis in Noisy Environments</div>
      </div>
      <div class="act-entry">
        <div class="edu-head">
          <span class="edu-degree">1st KSNVE AI Challenge <a class="edu-icon-link" href="https://ksnve.notion.site/1st-KSNVE-2024-AI-Challenge-c60244cf31504144b85d73ad1b34e146" target="_blank" rel="noopener" aria-label="Website"><i class="fas fa-home"></i></a></span>
          <span class="edu-date">2024</span>
        </div>
        <div class="edu-school">Anomaly Detection Challenge Using Speed Variable Bearing Vibration Dataset</div>
      </div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">Reviewing</span></div>
    <div class="edu-body">
      <div class="act-entry">
        <div class="edu-head">
          <span class="edu-degree">Mechanical Systems and Signal Processing</span>
          <span class="edu-date">2023, 2026</span>
        </div>
        <div class="edu-school">Journal reviewer</div>
      </div>
      <div class="act-entry">
        <div class="edu-head">
          <span class="edu-degree">Neurocomputing</span>
          <span class="edu-date">2026</span>
        </div>
        <div class="edu-school">Journal reviewer</div>
      </div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">Presentation</span></div>
    <div class="edu-body">
      <div class="act-entry">
        <div class="edu-head">
          <span class="edu-degree">The 13th Machine Learning and Big Data Course (Basic and Practical)</span>
          <span class="edu-date">Jun 2023</span>
        </div>
        <div class="edu-school">Seongnam-KAIST Next Generation ICT Research Center, Seongnam, Korea</div>
      </div>
      <div class="act-entry">
        <div class="edu-head">
          <span class="edu-degree">Artificial Intelligence Training Session</span>
          <span class="edu-date">Aug 2022</span>
        </div>
        <div class="edu-school">The Korean Society for Noise and Vibration Engineering AI Innovation Committee, Seoul, Korea</div>
      </div>
    </div>
  </div>

</div>



# 📚 Teaching
<!-- Course code badge on the left; one <div class="edu-row"> per role (role | semesters).
     To add a course: copy one <div class="edu-item"> ... </div> block. -->
<div class="edu-list">

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">EE488</span></div>
    <div class="edu-body">
      <div class="edu-degree">Special Topics in Electrical Engineering – AI Convergence Capstone Design</div>
      <div class="edu-row"><span>Head Teaching Assistant</span><span>Spring 2022, Spring 2023</span></div>
    </div>
  </div>

  <div class="edu-item">
    <div class="edu-logo"><span class="pub-badge">EE202</span></div>
    <div class="edu-body">
      <div class="edu-degree">Signals and Systems</div>
      <div class="edu-row"><span>Head Teaching Assistant</span><span>Fall 2022</span></div>
      <div class="edu-row"><span>Teaching Assistant</span><span>Spring 2022, Fall 2023, Winter 2023</span></div>
    </div>
  </div>

</div>



# 🛠 Skills
<!-- - **Programming**: Python, PyTorch, MATLAB -->


<!-- # 💬 Invited Talks -->
<!-- - *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
<!-- - *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->