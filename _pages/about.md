---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

I am an undergraduate student in **Biomedical Engineering (Intelligent Medical Engineering)** at the **Southern University of Science and Technology (SUSTech)**. My research interests focus on **medical imaging and multimodal AI**, **contactless health monitoring**, and **physiological time-series analysis**, including vision–language models, point cloud-guided medical image registration, and pathology foundation models.

I am currently conducting my undergraduate thesis on vision–language models for joint oral disease diagnosis from panoramic radiographs and intraoral photographs, in collaboration with **ShanghaiTech University**, under the supervision of **Longxi Zhou and Zhiming Cui**. My work connects medical AI model development with reproducible experiments and deployable medical workflows. I have worked on longitudinal lung CT registration, thyroid ultrasound video diagnosis, cytology/pathology risk stratification, smartphone-based physiological sensing, and full-stack medical review platforms.

**Research keywords:** Vision–Language Models / Multimodal Medical Imaging / Medical Image Registration / Pathology Foundation Models / Contactless Health Monitoring / Physiological Time-Series Analysis

# News

- *2026.12*: Named **SUSTech Student of the Year (2026)**, the sole university-wide recipient, recognizing outstanding all-round achievement.
- *2026.11*: Received the **University Motto Scholarship — Mingde Series, Grand Prize** at SUSTech.
- *2026.11*: Received the **BYD Scholarship**, one of **20 university-wide recipients**.
- *2026.10*: Started my undergraduate thesis on multimodal oral diagnosis with vision–language models, in collaboration with **ShanghaiTech University**.
- *2026.07*: Started medical imaging research internship at **Heilongjiang Tuomeng Technology Co., Ltd.**, working on point cloud-guided longitudinal lung CT registration for anatomically non-corresponding scenarios.
- *2026.05*: A first-author paper entitled "Video-level Thyroid Ultrasound Diagnosis via Detection, Self-supervised Representation Learning, and Web-based Visualization" has been released on **ChinaXiv** (**ChinaXiv:202605.00048v1**).
- *2025.12*: Received the **Zhiren Dean's Award**, the highest honor of Zhiren College, SUSTech.
- *2025.11*: Received the **First-Class Outstanding Student Scholarship** at SUSTech.
- *2025.11*: Named **Excellent Student Cadre Model** at SUSTech, among 7 university-wide recipients.
- *2025.11*: Granted a Chinese invention patent as first student inventor for non-contact SpO2 monitoring based on smartphone DC calibration.
- *2025*: Paper on smartphone dual-camera blood pressure screening accepted by **IEEE EMBC 2025**.

# Publications and Patents

1. Q. Wei, **Jingyu Fu**, et al. Smartphone Dual-Camera Based Blood Pressure Screening Using Pulse Transit Time between Ear and Finger. **IEEE EMBC**, 2025. [[DOI](https://doi.org/10.1109/EMBC58623.2025.11252747)]

2. **Jingyu Fu** (First Author), et al. Video-level Thyroid Ultrasound Diagnosis via Detection, Self-supervised Representation Learning, and Web-based Visualization. **ChinaXiv**, 2026. [[PDF](https://chinaxiv.org/businessFile/202605/202605.00048v1/202605.00048v1.pdf)] [[ChinaXiv:202605.00048v1](https://chinaxiv.org/)]

3. W. Wang, **Jingyu Fu**, H. Lai. 基于手机直流分量校准的非接触式血氧监测方法及系统 [Method and system for non-contact SpO2 monitoring based on smartphone DC component calibration]. Chinese invention patent, **ZL 2025 1 1080860.5 / CN120585325B**, filed Aug. 4, 2025, granted Nov. 11, 2025. [[Google Patents](https://patents.google.com/patent/CN120585325B/zh)] [[CNIPA Public Service](https://ggfw.cnipa.gov.cn/)]

## Manuscript Planned for Submission

L. Shang†, Y. Huang†, X. Feng, **Jingyu Fu**, et al. A Pathology Foundation Model-Based Dual-Probability Framework for Risk Stratification and Clinical Triage of Cytologically Indeterminate Thyroid Nodules. Manuscript planned for submission to **Communications Medicine**, 2026. † Equal contribution.

# Selected Research

<span class='anchor' id='oral-vision-language-models'></span>

## Vision–language models for multimodal oral diagnosis

**Undergraduate thesis, SUSTech · October 2026 – Present**<br>
**Research collaboration:** ShanghaiTech University<br>
**Advisors:** Longxi Zhou, Zhiming Cui

My thesis studies joint oral disease diagnosis from panoramic radiographs and five-view intraoral photographs. I have implemented **Qwen3.5-4B language-side LoRA** baselines for panoramic-only, intraoral-only, and joint six-image report generation, using **LLaMA-Factory, Transformers/PEFT, and Slurm**.

Current analyses compare generated reports with synthetic references through text similarity and disease–tooth factual consistency, including omissions, tooth-association errors, and modality dependence. These are baseline and development analyses, rather than established clinical diagnostic performance.

The planned research directions include specialty-aware supervision under annotator disagreement, cross-modal evidence verification, and learning from unlabeled paired data. These directions remain research objectives rather than completed methods.

<div class='paper-box' id='thyroid-ultrasound'><div class='paper-box-image'><div><div class="badge">Medical Imaging AI</div><img src='images/thyroid_framework.png' alt="Overall framework of the ultrasound thyroid nodule detection and classification system" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**AI-driven thyroid ultrasound video diagnosis**

Developed a YOLOv12 + SimCLR framework for thyroid ultrasound video diagnosis under severe class imbalance. The system integrates lesion detection, representation learning, temporal aggregation, and a Flask + React clinical review workflow.

- Key result: malignant recall up to **90.6%**.
- Current status: first-author ChinaXiv preprint (**ChinaXiv:202605.00048v1**).
- Links: [ChinaXiv PDF](https://chinaxiv.org/businessFile/202605/202605.00048v1/202605.00048v1.pdf).
</div>
</div>

<div class='paper-box' id='pathology-foundation-model'><div class='paper-box-image'><div><div class="badge">Pathology Foundation Model</div><img src='images/pathology_framework.png' alt="Pathology foundation model framework for thyroid FNA risk stratification" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Pathology foundation model-based dual-probability framework for thyroid FNA triage**

Contributed to a foundation-model-based framework for Bethesda III-IV thyroid cytology risk stratification. The project targets clinically challenging indeterminate nodules and emphasizes interpretable, high-confidence risk stratification.

- Key result: AUC **0.948** for thyroid FNA risk stratification.
- Research period: **September 2025 – September 2026**.
- Current status: manuscript planned for submission to **Communications Medicine**.
</div>
</div>

<div class='paper-box' id='blood-pressure-sensing'><div class='paper-box-image'><div><div class="badge">Physiological Sensing</div><img src='images/ptt_bp_framework.png' alt="Pipeline for smartphone dual-camera blood pressure screening" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Contactless physiological sensing with smartphones**

Developed smartphone-based pipelines for non-contact blood pressure and SpO2 monitoring, including dual-camera PTT modeling and personalized AC-DC calibration for robust oxygen saturation estimation.

- IEEE EMBC 2025 paper as second author.
- Chinese invention patent granted as first student inventor.
- Link: [EMBC paper](https://doi.org/10.1109/EMBC58623.2025.11252747).
</div>
</div>

<div class='paper-box' id='spo2-calibration'><div class='paper-box-image'><div><div class="badge">SpO2 Estimation</div><img src='images/ppg_spo2_framework.png' alt="Smartphone PPG SpO2 calibration and estimation framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Smartphone PPG-based SpO2 calibration**

Designed a smartphone-based SpO2 estimation framework that extracts face and finger PPG signals, separates AC/DC components, and performs personalized ratio-of-ratios calibration.

- Key contribution: AC-DC calibration strategy for more robust non-contact oxygen saturation estimation.
- Output: Chinese invention patent granted, **ZL 2025 1 1080860.5 / CN120585325B**, granted Nov. 11, 2025. [[Google Patents](https://patents.google.com/patent/CN120585325B/zh)]
</div>
</div>

# Computational Modeling and Competitions

<div class='paper-box' id='challenge-cup-pad'><div class='paper-box-image'><div><div class="badge">Challenge Cup</div><img src='images/pad_framework.png' alt="PAD multimodal auxiliary diagnosis framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**PAD multimodal auxiliary diagnosis device**

Participated as a core member in a lower-limb arterial obstruction diagnostic device integrating perfusion index, PATD-related parameters, and multimodal physiological signals.

- Key result: classification accuracy above **90%** in project evaluation.
- Awards: Challenge Cup Guangdong Provincial Third Prize and Guangdong Climbing Program support.
</div>
</div>

<div class='paper-box' id='mcm-modeling'><div class='paper-box-image'><div><div class="badge">Mathematical Modeling</div><img src='images/mcm_framework.png' alt="MCM modeling framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Mathematical Contest in Modeling**

Built a modeling pipeline for medal prediction, analysis of the "great coach" effect, and additional insight generation using regression, random forest, uncertainty estimation, and interpretive analysis.

- Award: **Meritorious Winner** in MCM/ICM.
- Focus: predictive modeling, uncertainty estimation, and structured insight extraction.
</div>
</div>

<div class='paper-box' id='cumcm-modeling'><div class='paper-box-image'><div><div class="badge">Optimization Modeling</div><img src='images/cumcm_framework.png' alt="CUMCM modeling framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**China Undergraduate Mathematical Contest in Modeling**

Designed a multi-regression optimization framework for pregnancy-related risk analysis, including correlation modeling, clustering, LASSO regression, logistic modeling, and threshold design.

- Award: **Provincial First Prize** in CUMCM.
- Focus: statistical modeling, optimization, clustering, and risk stratification.
</div>
</div>

# Selected Projects

- **RingTool reproduction and ONNX deployment**: Reproduced Tsinghua Pervasive HCI Lab's RingTool benchmark toolkit for ring-based cardiovascular metrics and converted PyTorch models to ONNX for lightweight deployment. [[my reproduction](https://github.com/ElizabethLydia/RingTool)] [[original repository](https://github.com/thuhci/RingTool)]

- **ImageStyleStudio**: Developed an image style-transfer / processing demo as an open-source programming project. [[repository](https://github.com/ElizabethLydia/ImageStyleStudio)]

- **2048 game project**: Implemented a browser-based 2048 game project with interactive logic and front-end rendering. [[repository](https://github.com/ElizabethLydia/CS109_project2048)]

- **Selected GitHub repositories**: Additional public coding projects are available at [github.com/ElizabethLydia](https://github.com/ElizabethLydia).

# Honors and Awards

- *2026.12*: Named **SUSTech Student of the Year (2026)**, the sole university-wide recipient, recognizing outstanding all-round achievement.
- *2026.11*: Received the **University Motto Scholarship — Mingde Series, Grand Prize** at SUSTech.
- *2026.11*: Received the **BYD Scholarship**, one of **20 university-wide recipients**.
- *2025.12*: **Zhiren Dean's Award**, the highest honor of Zhiren College, SUSTech; only one recipient in the college.
- *2025.11*: **First-Class Outstanding Student Scholarship**, SUSTech; comprehensive evaluation ranking **3/259 (Top 1.2%)**.
- *2025.11*: **Excellent Student Cadre Model**, SUSTech; among 7 university-wide recipients.
- *2025.07*: **Challenge Cup Guangdong Provincial Third Prize** for a PAD multimodal auxiliary diagnosis project.
- *2025.05*: Mathematical Contest in Modeling, **Meritorious Winner**.
- *2025.12*: China Undergraduate Mathematical Contest in Modeling, **Provincial First Prize**.
- *2026.04*: **Outstanding Volunteer**, SUSTech.
- *2024.11*: **Second-Class Outstanding Student Scholarship**, SUSTech.

# Service and Leadership

- **Current:** Academic Peer Advisor, SUSTech, providing academic guidance and peer support.
- **2025–2026:** President, Zhiren Student Development Committee, SUSTech; the organization received an Outstanding Student Organization First Prize.
- Class Youth League Branch Secretary, SUSTech.
- **2024–2025:** Head, Zhiren Chinese Traditional Music Ensemble; recognized as an **Outstanding Student Club Leader**.
- Participant in SUSTech outreach and volunteer activities; recognized as an **Outstanding Volunteer** and an outstanding individual in alumni-school outreach.

# Education

- *2023 - Present*, **Southern University of Science and Technology**, Department of Biomedical Engineering, Intelligent Medical Engineering.
  - Cumulative GPA: **3.84/4.0**
  - Graduate recommendation ranking: **3/49**
  - IELTS: **7.0**

# Internships

- *July 2026 – Present*, **Heilongjiang Tuomeng Technology Co., Ltd.**, Medical Imaging Research Intern. Working on point cloud-guided longitudinal lung CT registration for anatomically non-corresponding scenarios; representing airway, vascular, and lobar landmarks as semantic point clouds to support landmark matching, inconsistency detection, and deformation-field construction.

- *July–November 2025*, **Pervasive Interaction Lab, Tsinghua University**, Research Intern. Reproduced RingTool intelligent ring monitoring framework and completed PyTorch-to-ONNX deployment; reflected on cross-subject generalization limitations in PTT-based blood pressure prediction.

# Contact

- Email: [fujy2023@mail.sustech.edu.cn](mailto:fujy2023@mail.sustech.edu.cn)
- GitHub: [github.com/ElizabethLydia](https://github.com/ElizabethLydia)
- CV: [English CV](files/cv_en.pdf) / [Chinese CV](files/cv_zh.pdf)
