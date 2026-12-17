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

I am a Ph.D. student in [Smart Sound Lab](https://sound.kaist.ac.kr/) at KAIST, advised by [Prof. Jung-Woo Choi](https://sound.kaist.ac.kr/members/professor). 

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
      <div class="edu-school">Meta Reality Labs, WA, United States</div>
      <!-- <div class="edu-detail" markdown="span">Team / project / mentor</div> -->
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

<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2016</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Deep Residual Learning for Image Recognition](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf)

**Kaiming He**, Xiangyu Zhang, Shaoqing Ren, Jian Sun -->



</div>
</div>

Integrating mixup and ArcFace for enhanced anomalous sound detection

**Jihoon Choi**, Jung-Woo Choi

INTER-NOISE, 2024



</div>
</div>

Prediction-segmentation tasks for self-supervision of anomaly detection networks under noisy conditions

**Jihoon Choi**, Gyouk Chu, Jung-Woo Choi

INTER-NOISE, 2023




</div>
</div>

Noise-based self-supervised anomaly detection in washing machines using a deep neural network with operational information

Yusun Shul, Wonjun Yi, **Jihoon Choi**, Dong-Soo Kang, Jung-Woo Choi

Mechanical Systems and Signal Processing (MSSP), 2023


</div>
</div>


Multi-task learning for acoustic anomaly detection of machine sounds

**Jihoon Choi**, Jung-Woo Choi

24th International Congress on Acoustics (ICA), 2022



# 🚀 Projects
<!-- Template example (hidden):
[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.
- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020**
-->



# 🏆 Awards
<!-- - *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. -->



# 🧿 Activities
<!-- - *2025*, Reviewer, ICASSP -->



# 📚 Teaching
<!-- - *2023 Spring*, Teaching Assistant, EE000 Course Name, KAIST -->



# 🛠 Skills
<!-- - **Programming**: Python, PyTorch, MATLAB -->


<!-- # 💬 Invited Talks -->
<!-- - *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
<!-- - *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->