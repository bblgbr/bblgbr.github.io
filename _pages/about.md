---
permalink: /
title: ""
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

# 👨 About Me

I am a first-year Ph.D. student at the Hong Kong University of Science and Technology (HKUST) under the joint supervision of [Prof. Yike Guo](https://facultyprofiles.hkust.edu.hk/profiles.php?profile=yike-guo-yikeguo) and [Prof. Pan Wang](https://www.tudelft.nl/en/ide/about-ide/people/wang-p). I received my M.Eng. degree (2026) and B.Eng. degree (2023) from MC2 Lab at [Beihang University](https://www.buaa.edu.cn/), supervised by [Prof. Shengxi Li](https://scholar.google.com/citations?user=GNxRL-gAAAAJ&hl=zh-CN) and [Prof. Mai Xu](https://scholar.google.com/citations?user=JdhDuXAAAAAJ&hl=en). My research interests lie in computer vision and generative AI, with a particular focus on:
* **Embodied Intelligence**
* **Brain-Computer Interface**
* **Generative Image/Video Compression**
* **Image/Video Coding for Machines**

[Email](mailto:zifuzhang531@gmail.com) / [GitHub](https://github.com/bblgbr) / [CV]({{ site.baseurl }}/assets/ZZF_CV.pdf)

<br>

# 💻 Experience

- **09/2026 ~ Present**, Phd at the Hong Kong University of Science and Technology (HKUST) under the joint supervision of [Prof. Yike Guo](https://facultyprofiles.hkust.edu.hk/profiles.php?profile=yike-guo-yikeguo) and [Prof. Pan Wang](https://www.tudelft.nl/en/ide/about-ide/people/wang-p).
- **12/2025 ~ 08/2026**, Research Intern at Multimedia Lab, Taobao, Alibaba Group, supervised by [Dr. Ying Chen](https://scholar.google.com/citations?user=NpTmcKEAAAAJ&hl=en).
- **05/2025 ~ 12/2025**, Research Assistant at Tsinghua University, supervised by [Dr. Tongda Xu](https://scholar.google.com/citations?user=LO8GS7sAAAAJ&hl=en) and [Prof. Yan Wang](https://yanwang202199.github.io/).
- **09/2023 ~ 01/2026**, Earned Master's degree in School of Electronics and Information Engineering at Beihang University, supervised by [Prof. Shengxi Li](https://scholar.google.com/citations?user=GNxRL-gAAAAJ&hl=zh-CN) and [Prof. Mai Xu](https://scholar.google.com/citations?user=JdhDuXAAAAAJ&hl=en).
- **09/2019 ~ 06/2023**, Earned Bachelor's degree in School of Electronic Information Engineering at Beihang University.

<br>

# 🏆 Honors and Awards

- **China National Scholarship**, 2025.
- **BYD Inc. Scholarship**, 2025.
- **Outstanding Graduate of Beijing**, 2025.
- **Beihang Outstanding Master Dissertation Award**, 2025.
- **Multiple Merit Scholarships, Beihang University**, 2019-2025.

<br>

# 📚 Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='{{ site.baseurl }}/images/icml2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<a href="https://arxiv.org/abs/2512.20901" style="font-size: 22px; color: #483D8B; text-decoration: none">**Benchmarking and Enhancing VLM for Compressed Image Understanding**</a><br>
<span style="font-size: 18px;">**Zifu Zhang**, Tongda Xu†, Siqi Li, Shengxi Li†, Yue Zhang, Mai Xu, Yan Wang†</span><br>
<span style="font-size: 18px;">[**Paper**](https://arxiv.org/abs/2512.20901)   [**Code**](https://github.com/bblgbr/CompressVLMBench)</span>

<span style="font-size: 16px;"> We present a comprehensive benchmark designed to evaluate the ability of VLMs to understand and process compressed images. Based on this, we propose a lightweight VLM adaptor that enhances VLM performance on compressed images across diverse codecs and bitrate levels.</span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TIP 2026</div><img src='{{ site.baseurl }}/images/tip2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<a href="https://arxiv.org/abs/2511.08915" style="font-size: 22px; color: #483D8B; text-decoration: none">**Machines Serve Human: A Novel Variable Human-machine Collaborative Compression Framework**</a><br>
<span style="font-size: 18px;">**Zifu Zhang**, Shengxi Li†, Xiancheng Sun, Mai Xu, Zhengyuan Liu, Jingyuan Xia</span><br>
<span style="font-size: 18px;">[**Paper**](https://arxiv.org/abs/2511.08915)   [**Code**](https://github.com/bblgbr/Diff-FCHM)</span>

<span style="font-size: 16px;"> We propose the first successful attempt by a novel collaborative compression method based on the machine-vision-oriented compression, named as diffusion-prior based feature compression for human and machine visions (Diff-FCHM).</span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TIP 2025</div><img src='{{ site.baseurl }}/images/tip2025.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11202356" style="font-size: 22px; color: #483D8B; text-decoration: none">**Hierarchical Semantic Compression for Consistent Image Semantic Restoration**</a><br>
<span style="font-size: 18px;">Shengxi Li (Supervisor), **Zifu Zhang**, Mai Xu, Lai Jiang, Yufan Liu, Ce Zhu</span><br>
<span style="font-size: 18px;">[**Paper**](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11202356)   [**Code**](https://github.com/bblgbr/HSC-TIP2025)</span>

<span style="font-size: 16px;"> We propose a novel hierarchical semantic compression (HSC) framework that purely operates within intrinsic semantic spaces from generative models, which is able to achieve efficient compression for consistent semantic restoration. </span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2026 Oral</div><img src='{{ site.baseurl }}/images/icassp2026.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<a href="https://ieeexplore.ieee.org/document/11461422/" style="font-size: 22px; color: #483D8B; text-decoration: none">**FC-FORMER: Efficient Feature Coding for Machines via a Hybrid CNN-Transformer Architecture**</a><br>
<span style="font-size: 18px;">Zhengyuan Liu\*, **Zifu Zhang\***, Shengxi Li†, Tao Xu, Mai Xu, Xin Deng</span><br>
<span style="font-size: 18px;">[**Paper**](https://ieeexplore.ieee.org/document/11461422/)</span>

<span style="font-size: 16px;"> We propose in this paper a novel feature compression architecture based on a hybrid of Transformer and convolutional neural network (CNN) architectures, thus named as FC-Former that enhances the capability of feature extraction, achieving the state-of-the-art performances.</span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">SPL 2025</div><img src='{{ site.baseurl }}/images/spl2025.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11059865" style="font-size: 22px; color: #483D8B; text-decoration: none">**Continuous Patch Stitching for Block-wise Image Compression**</a><br>
<span style="font-size: 18px;">**Zifu Zhang**, Shengxi Li†, Henan Liu, Mai Xu, Ce Zhu</span><br>
<span style="font-size: 18px;">[**Paper**](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11059865)   [**Code**](https://github.com/bblgbr/SPL-CPS)</span>

<span style="font-size: 16px;"> We propose a novel continuous patch stitching (CPS) framework for block-wise image compression that is able to achieve seamlessly patch stitching and mathematically eliminate block artefact, thus capable of significantly reducing the required computing resources when compressing images. </span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICIP 2024 Oral</div><img src='{{ site.baseurl }}/images/icip2024.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<a href="https://ieeexplore.ieee.org/document/10647629/" style="font-size: 22px; color: #483D8B; text-decoration: none">**Hybrid Single Input and Multiple Output Method For Compressing Features Towards Machine Vision Tasks**</a><br>
<span style="font-size: 18px;">**Zifu Zhang**, Shengxi Li, Tie Liu, Mai Xu, Tao Xu, Zhenyu Guan</span><br>
<span style="font-size: 18px;">[**Paper**](https://ieeexplore.ieee.org/document/10647629/)   [**Code**](https://github.com/bblgbr/VCM-SIMO)</span>

<span style="font-size: 16px;"> This paper introduces a simple yet effective architecture called hybrid single input and multiple output (H-SIMO) for VCM, which can significantly reduce the redundancy across scales of features. </span>

</div>
</div>

# 📑 Preprints

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='{{ site.baseurl }}/images/VideoCompress.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<a href="https://arxiv.org/pdf/2611.13620" style="font-size: 22px; color: #483D8B; text-decoration: none">**When to Start Denoising? Adaptive Denoising Entry for Generative Video Compression**</a><br>
<span style="font-size: 18px;">**Zifu Zhang**, Yuqiao Li, Ding Ding, Shengxi Li†, Mai Xu, Daowen Li, Kai Li, Ying Chen†</span><br>
<span style="font-size: 18px;">[**Paper**](https://arxiv.org/pdf/2611.13620)</span>

<span style="font-size: 18px;">  We propose a novel adaptive diffusion entry method for generative video compression (ADE-GVC), the first timestep-aware generative video compression framework, featuring a lightweight predictor that estimates an adaptive denoising start point from the compressed latent. </span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='{{ site.baseurl }}/images/BCI.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

<a href="https://arxiv.org/pdf/2611.35423" style="font-size: 22px; color: #483D8B; text-decoration: none">**Beyond Reconstruction: Probing Visual Semantics in fMRI through Editing**</a><br>
<span style="font-size: 18px;">**Zifu Zhang**, Xun Zhang, Wei Xue, Yike Guo, Alessandro Bozzon, Pan Wang†</span><br>
<span style="font-size: 18px;">[**Paper**](https://arxiv.org/pdf/2611.35423)</span>

<span style="font-size: 18px;">  We conduct a systematic study of semantic editing in fMRI-derived representations across multiple visual decoding frameworks, examining the consistency of concept-associated interventions.</span>

</div>
</div>
