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
# ⛪ About me
I spend about half my time on **Computer Games** and the other half on **Computer Science**, and I am still not sure which half is the future life I envisioned. I am a postdoctoral researcher in the research group led by Prof. [Qian Zhang](https://www.cse.ust.hk/~qianzh/) at The Hong Kong University of Science and Technology. Previously, I obtained my Ph.D. degree in 2025 from Huazhong University of Science and Technology (HUST) under the supervision of Prof. [Wei Wang](https://cs.whu.edu.cn/info/1019/55961.htm) in [MetaIoT Lab](https://metaiot.group/).

My HUST email account has been revoked. Kindly use my Gmail address for future correspondence.

<span class="anchor" id="news"></span>
# 🔥 News
- *2026.12*: &nbsp;🎉🎉 Three backscatter papers were accepted by **IEEE Transactions on Mobile Computing (TMC)** — [TaiChi](https://doi.org/10.1109/TMC.2026.3767004) (programmable impedance), [LEOscatter](https://doi.org/10.1109/TMC.2026.3763215) (satellite-assisted localization), and [SecureTag](https://doi.org/10.1109/TMC.2026.3766485) (encrypted WiFi communication). I am the corresponding author of TaiChi.
- *2026.11*: &nbsp;🎉🎉 EarTymp was accepted at **ACM MobiCom 2027**.
- *2026.08*: &nbsp;🎉🎉 AmbientRider is accepted by MobiCom 2026. See you in Austin, TX!
- *2026.06*: &nbsp;🎉🎉 [VESTA](https://doi.org/10.1145/3831995) is accepted by UbiComp 2026, see you in Shanghai!
- *2026.03*: &nbsp;🎉🎉 I am excited that ACLGuard has been awarded the **Golden Prize** in the International Exhibition of Inventions Geneva!
- *2025.09*: &nbsp;🎉🎉 I am excited to be awarded the ACM SIGBED China Doctoral Dissertation Award (优博奖)!
- *2025.06*: &nbsp;🎉🎉 GPSoil is accepted by MobiCom 2025.
- *2025.03*: &nbsp;🎉🎉 Passed my Ph.D. defense at HUST!
- *2024.12*: &nbsp;🎉🎉 PassiveBLE is accepted by MobiCom 2025.
- *2024.11*: &nbsp;🎉🎉 TuniScatter is awarded as ''Best Paper'' in RFCom 2024.
- *2024.06*: &nbsp;🎉🎉 GPSense is accepted by MobiCom 2024.
- *2023.06*: &nbsp;🎉🎉 GPSMirror is accepted by MobiCom 2023.

<span class="anchor" id="publications"></span>
# 📝 Publications

<div class="publication-filters" role="group" aria-label="Publication selection">
  <button type="button" data-publication-filter="selected" aria-pressed="true">Selected Publications</button>
  <button type="button" data-publication-filter="all" aria-pressed="false">All Publications</button>
</div>
<p class="publication-note">Note: ‘*’ marks co-primary authors. “✉” marks corresponding authors.</p>

<div class="publication-list" id="publication-list" role="region" aria-label="Publications — scroll to view more" tabindex="0">
<div class="paper-box publication-entry" data-selected="true">
  <div class="paper-box-image"><span class="badge" title="CCF A in the 2026 catalogue. SCIE indexed and JCR Q1 in the 2026 release (2025 data).">IEEE TMC 2026 (CCF A, SCI Q1)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">TaiChi: A Software-Defined Backscatter Platform with Unified Impedance Programming</p>
    <p>Wei Wang, Lehuan Yang, <strong>Huixin Dong</strong><sup title="Corresponding author" aria-label="Corresponding author">✉</sup>, Qian Zhang</p>
    <p class="publication-note">IEEE Transactions on Mobile Computing</p>
    <p class="publication-links"><a href="https://doi.org/10.1109/TMC.2026.3767004">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="false" hidden>
  <div class="paper-box-image"><span class="badge" title="CCF A in the 2026 catalogue. SCIE indexed and JCR Q1 in the 2026 release (2025 data).">IEEE TMC 2026 (CCF A, SCI Q1)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">LEOscatter: LoRa Backscatter Localization with Low Earth Orbit Satellites</p>
    <p>Wei Wang, Kun Zhang, <strong>Huixin Dong</strong>, Shuo Ding, Fei Xiao, Liang Chen, Jiancheng Ye, Yue Cao, Zhiqing Luo, Xianan Zhang</p>
    <p class="publication-note">IEEE Transactions on Mobile Computing</p>
    <p class="publication-links"><a href="https://doi.org/10.1109/TMC.2026.3763215">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="false" hidden>
  <div class="paper-box-image"><span class="badge" title="CCF A in the 2026 catalogue. SCIE indexed and JCR Q1 in the 2026 release (2025 data).">IEEE TMC 2026 (CCF A, SCI Q1)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">SecureTag: WiFi Backscatter with Encryption</p>
    <p>Yijie Wu, Zhiqing Luo, <strong>Huixin Dong</strong>, Jiancheng Ye, Wei Wang<sup title="Corresponding author" aria-label="Corresponding author">✉</sup></p>
    <p class="publication-note">IEEE Transactions on Mobile Computing</p>
    <p class="publication-links"><a href="https://doi.org/10.1109/TMC.2026.3766485">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="true">
  <div class="paper-box-image"><span class="badge">MobiCom 2027 (CCF A)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">EarTymp: Tympanometry in an Earbud</p>
    <p>Jingqi Lin, <strong>Huixin Dong</strong>, Yizhen Zhang, Qian Zhang, Hua Zhang</p>
    <p class="publication-note">Accepted</p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="true">
  <div class="paper-box-image"><span class="badge">MobiCom 2026 (CCF A)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">AmbientRider: Towards Infrastructure-Independent Ambient LoRa Backscatter</p>
    <p><strong>Huixin Dong</strong>*, Lingyun Jin*, Renyi Zhi, Zhenkai Peng, Qian Zhang, Wei Wang</p>

    <p class="publication-links"><a href="https://doi.org/10.1145/3795866.3844473">Paper</a> · <a href="https://drive.google.com/file/d/1eZPYbVfQvK53UAK8T_noW9lRQZ_0R6lP/view">Video</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="true">
  <div class="paper-box-image"><span class="badge">MobiCom 2025 (CCF A)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">PassiveBLE: Towards Fully Commodity Compatible BLE Backscatter</p>
    <p><strong>Huixin Dong</strong>, Yijie Wu, Feiyu Li, Wei Kuang, Yuan He, Qian Zhang, Wei Wang</p>

    <p class="publication-links"><a href="https://dl.acm.org/doi/10.1145/3680207.3723465">Paper</a> · <a href="https://cdn.metaiot.group/files/slides/MobiCom2025_PassiveBLE_slides.pdf">Slides</a> · <a href="https://arxiv.org/pdf/2503.11490">PDF</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="true">
  <div class="paper-box-image"><span class="badge">MobiCom 2025 (CCF A)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">GPSoil: Towards low-cost soil moisture sensing using GNSS signals</p>
    <p><strong>Huixin Dong</strong>, Jingqi Lin, Minhao Cui, Serene Zhang, Lili Qiu, Jie Xiong, Wei Wang</p>

    <p class="publication-links"><a href="https://dl.acm.org/doi/10.1145/3680207.3765236">Paper</a> · <a href="https://cdn.metaiot.group/files/slides/MobiCom2025_GPSoil_slides.pdf">Slides</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="true">
  <div class="paper-box-image"><span class="badge">MobiCom 2024 (CCF A)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">GPSense: Passive Sensing with Pervasive GPS Signals</p>
    <p><strong>Huixin Dong</strong>*, Minhao Cui*, Ning Wang, Lili Qiu, Jie Xiong, Wei Wang</p>

    <p class="publication-links"><a href="https://dl.acm.org/doi/10.1145/3636534.3690674">Paper</a> · <a href="https://cdn.metaiot.group/files/video/Mobicom24Demo.mp4">Video</a> · <a href="https://cdn.metaiot.group/files/slides/MobiCom2024_GPSense_slides.pdf">Slides</a> · <a href="https://cdn.metaiot.group/files/paper/mobicom24-GPSense.pdf">PDF</a> · <a href="https://dl.acm.org/doi/10.1145/3636534.3698836">Demo</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="true">
  <div class="paper-box-image"><span class="badge">RFCom 2024 (SenSys Workshop)<br>(🏆 Best Paper)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">A Unified Tunnel-diode Based Low Power Signal Waveform Transform Hardware for RF Computing</p>
    <p><strong>Huixin Dong</strong>, Liu Yang, Lehuan Yang, Zhiqing Luo, Chunshen Li, Xianan Zhang, Wei Wang</p>

    <p class="publication-links"><a href="https://dl.acm.org/doi/10.1145/3698386.3699993">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="true">
  <div class="paper-box-image"><span class="badge">MobiCom 2023 (CCF A)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">GPSMirror: Expanding accurate GPS positioning to shadowed and indoor regions with backscatter</p>
    <p><strong>Huixin Dong</strong>, Yirong Xie, Xianan Zhang, Wei Wang, Xinyu Zhang, Jianhua He</p>

    <p class="publication-links"><a href="https://dl.acm.org/doi/10.1145/3570361.3592511">Paper</a> · <a href="https://cdn.metaiot.group/files/slides/DongGPSMirror.pdf">Slides</a> · <a href="https://arxiv.org/pdf/2304.07572">PDF</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="false" hidden>
  <div class="paper-box-image"><span class="badge" title="CCF A refers to UbiComp. JCR Q1 uses 2025 journal data for IMWUT, which is indexed in ESCI.">IMWUT 2026 / UbiComp 2026 (CCF A, JCR Q1)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">VESTA: In-Vehicle Sensing with GNSS Satellite Signals</p>
    <p>Ning Wang, <strong>Huixin Dong</strong>, Minhao Cui, Lili Qiu, Jie Xiong and Wei Wang</p>

    <p class="publication-links"><a href="https://doi.org/10.1145/3831995">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="false" hidden>
  <div class="paper-box-image"><span class="badge" title="CCF A refers to UbiComp. JCR Q1 uses 2025 journal data for IMWUT, which is indexed in ESCI.">IMWUT 2022 / UbiComp 2023 (CCF A, JCR Q1)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">C-Cube: Rethinking distributed beamforming for concurrent charging in backscatter networks</p>
    <p>Shiyue He, Wenyuan Ma, <strong>Huixin Dong</strong>, Lixia Xiao, Tao Jiang</p>

    <p class="publication-links"><a href="https://dl.acm.org/doi/10.1145/3570342">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="false" hidden>
  <div class="paper-box-image"><span class="badge" title="JCR quartile from the 2026 release (2025 data).">ACM TIOT 2026 (JCR Q2)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">Reliable Battery-free Backscatter Video Transmission for Ubiquitous Vision-based Sensing</p>
    <p><strong>Huixin Dong</strong>, Xinyi Wu, Liu Yang, Xianan Zhang, Guochao Song, Wei Wang</p>
    <p class="publication-note">ACM Transactions on Internet of Things · Just Accepted<br>Accepted July 5, 2026 · Accepted manuscript online August 10, 2026</p>
    <p class="publication-links"><a href="https://doi.org/10.1145/3837766">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="false" hidden>
  <div class="paper-box-image"><span class="badge" title="JCR quartile from the 2026 release (2025 data), as listed by IEEE in December 2026.">IEEE IoT-J 2025 (JCR Q1)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">Accurate Indoor Localization for Bluetooth Low Energy Backscatter</p>
    <p>Zhiqing Luo, Weiming Li, Yijie Wu, <strong>Huixin Dong</strong>, Luanjian Bian, Wei Wang</p>

    <p class="publication-links"><a href="https://ieeexplore.ieee.org/document/10695776">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="false" hidden>
  <div class="paper-box-image"><span class="badge" title="JCR quartile from the 2026 release (2025 data), as listed by IEEE in December 2026.">IEEE IoT-J 2020 (JCR Q1)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">FreeScatter: Enabling concurrent backscatter communication using antenna arrays</p>
    <p>Qianyi Huang, Guochao Song, Wei Wang, <strong>Huixin Dong</strong>, Jin Zhang, Qian Zhang</p>

    <p class="publication-links"><a href="https://ieeexplore.ieee.org/document/9052666">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="false" hidden>
  <div class="paper-box-image"><span class="badge" title="JCR quartile from the 2026 release (2025 data), as listed by IEEE in December 2026.">IEEE TVT 2023 (JCR Q1)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">WiSion: Bolstering MAV 3D indoor state estimation by embracing multipath of WiFi</p>
    <p>Fei Xiao, Shengkai Zhang, Sheyang Tang, Shaojie Shen, <strong>Huixin Dong</strong>, Yi Zhong</p>

    <p class="publication-links"><a href="https://ieeexplore.ieee.org/document/9887902">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="false" hidden>
  <div class="paper-box-image"><span class="badge" title="JCR Q2 uses 2024 data for FITEE.">FITEE 2022 (JCR Q2)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">Ultra-low-power backscatter-based software-defined radio for intelligent and simplified IoT network</p>
    <p><strong>Huixin Dong</strong>, Wei Kuang, Fei Xiao, Lihai Liu, Feng Xiang, Wei Wang, Jianhua He</p>
    <p class="publication-note">Frontiers of Information Technology &amp; Electronic Engineering 23 (1), 19–30</p>
    <p class="publication-links"><a href="https://doi.org/10.1631/FITEE.2100321">Paper</a></p>
  </div>
</div>

<div class="paper-box publication-entry" data-selected="false" hidden>
  <div class="paper-box-image"><span class="badge">MobiCom 2024 (Demo)</span></div>
  <div class="paper-box-text">
    <p class="publication-title">Real-time Respiration Sensing with Pervasive GPS Signals</p>
    <p>Ning Wang, <strong>Huixin Dong</strong>, Minhao Cui, Lili Qiu, Jie Xiong, Wei Wang</p>

    <p class="publication-links"><a href="https://dl.acm.org/doi/10.1145/3636534.3698836">Paper</a></p>
  </div>
</div>

</div>

<script src="/assets/js/publications.js" defer></script>
<noscript><style>.publication-entry[hidden] { display: flex !important; } .publication-filters { display: none; }</style></noscript>

<span class="anchor" id="awards"></span>
# 🎖 Honors and Awards
- *2026.03* Golden Prize, International Exhibition of Inventions Geneva (ACLGuard).
- *2025.09* ACM SIGBED China Doctoral Dissertation Award (优博奖).
- *2024.11* Best Paper Award in RFCom'24.
- *2024.10* ACM MobiCom Student Travel Grant.
- *2024.10* Second Prize in Ubiquitous Intelligent Sensing Technology Competition.
- *2024.09* Huawei Postgraduate Scholarship.
- *2024.09* "ZhiXing" Postgraduate Scholarship.
- *2024.01* Student Academic Rising Star in HUST, 2024.

<span class="anchor" id="services"></span>
# 📖 Academic Services

### Conference Committee Member
- Technical Program Committee (TPC) of IEEE ICPADS 2026
- Technical Program Committee (TPC) of ACM EWSN 2027
- Artifact Evaluation Committee of ACM MobiCom 2025, 2026
- Artifact Evaluation Committee of ACM MobiSys 2024, 2025
- Artifact Evaluation Committee of ACM SenSys 2024

### Journal Reviewer

<ul class="reviewer-list">
  <li><details><summary>IEEE Transactions on Mobile Computing (TMC)</summary><span class="reviewer-years">2024, 2025, 2026</span></details></li>
  <li><details><summary>IEEE Internet of Things Journal (IoT-J)</summary><span class="reviewer-years">2024, 2025</span></details></li>
  <li><details><summary>IEEE Transactions on Wireless Communications (TWC)</summary><span class="reviewer-years">2026</span></details></li>
  <li><details><summary>IEEE Transactions on Communications (TCOM)</summary><span class="reviewer-years">2026</span></details></li>
  <li><details><summary>ACM IMWUT</summary><span class="reviewer-years">2023, 2024, 2025, 2026</span></details></li>
  <li><details><summary>IEEE/ACM Transactions on Networking (ToN)</summary><span class="reviewer-years">2024, 2025</span></details></li>
  <li><details><summary>IEEE Journal of Radio Frequency Identification (JRFID)</summary><span class="reviewer-years">2026</span></details></li>
</ul>



<span class="anchor" id="talks"></span>
# 💬 Talks
- *2026.10*, Conference paper presentation (AmbientRider), ACM MobiCom 2026 in Austin, Texas, USA.
- *2025.11.30*, "Low-Power, High-Performance Backscatter for RF Computing", Rising Star & Best Dissertation Forum, [Embedded Intelligence Summit (EIS) 2025](https://www.embedded-ai.org/2025/index.html) in Zhengzhou, China. [Program](https://www.embedded-ai.org/2025/schedule.html).
- *2025.11*, Conference paper presentation (PassiveBLE and GPSoil), ACM MobiCom 2025 in Hong Kong, China.
- *2025.08.24*, "GPSense: Passive Sensing with Pervasive GPS Signals", [PCC Top Conference and Journal Paper Session](https://hhme.ccf.org.cn/history/2025/PCC_top_paper.html), HHME & HMCC 2025 in Dalian, China.
- *2024.11*, Conference paper presentation (GPSense), ACM MobiCom 2024 in Washington, D.C, USA.
- *2024.11*, Workshop paper presentation (TuniScatter), ACM SenSys workshop 2024 in Hangzhou, China.
- *2023.10*, Conference paper presentation (GPSMirror), ACM MobiCom 2023 in Madrid, Spain.

<span class="anchor" id="experience"></span>
# 💻 Experience
- *2025.08 - Present*, The Hong Kong University of Science and Technology, Postdoc, Hong Kong, China.
- *2025.03 - 2025.08*, Wuhan University, Research Assistant, Wuhan, China.
- *2020.05 - 2020.08*, Peng Cheng Laboratory, mentored by [Qianyi Huang](https://huangqy89.github.io/), Shenzhen, China.

# 🌍 Global Visitors Map

<div style="width: 33.33%; max-width: 100%;">
<script type="text/javascript" id="mapmyvisitors" src="//mapmyvisitors.com/map.js?d=otaumG6m98ukyWmMdrL50T7zsQ39RFF527f2J7usBxs&cl=ffffff&w=a"></script>
</div>

<small>Last updated: December 26, 2026.</small>

<small><a href="/LICENSE-MITNC-1.0.txt">MIT + NO CLAUDE (MITNC-1.0)</a> · Original site code only</small>
