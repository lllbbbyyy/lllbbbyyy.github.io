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

# 🧍‍♂️ Biography
I received the B.E. degree in Computer Science and Technology from [Tongji University](https://www.tongji.edu.cn/), Shanghai, China, in 2022. I am currently working toward the Eng.D. degree in Computer Science and Technology, [University of Science and Technology of China](https://www.ustc.edu.cn/), Suzhou, Jiangsu, China.

I was the recipient of the National Scholarship for Postgraduate at University of Science and Technology of China in 2023 and hold 1 Chinese invention patents.

My research interests include:  
- **[AI Accelerators](https://scholar.google.com/scholar?q=AI+accelerators)**
- **[AI Compilers](https://scholar.google.com/scholar?q=AI+compilers)**
- **[Agents for Systems](https://scholar.google.com/scholar?q=LLM+agents+for+computer+systems)**

You can view my Chinese resume here: [Resume](./_pages/resume-boyuli.pdf)


# 🔥 News

- *2026.12*: &nbsp;🎉🎉 A paper is accepted by the the Forty-First AAAI Conference on Artificial Intelligence (AAAI). _(CCF A)_
- *2026.11*: &nbsp;🎉🎉 A paper is accepted by the IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD). _(CCF A)_
- *2026.09*: &nbsp;🎉🎉 A paper is accepted by the Fortieth Annual Conference on Neural Information Processing Systems (NeurIPS). _(CCF A)_
- *2026.02*: &nbsp;🎉🎉 A paper is accepted by the Proceedings of the 63st ACM/IEEE Design Automation Conference (DAC). _(CCF A)_
- *2026.02*: &nbsp;🎉🎉 A paper is accepted by the IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD). _(CCF A)_
- *2025.11*: &nbsp;🎉🎉 A paper is accepted by the the Fortieth AAAI Conference on Artificial Intelligence (AAAI). _(CCF A)_
- *2025.10*: &nbsp;🎉🎉 A paper is accepted by the IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD). _(CCF A)_
- *2025.01*: &nbsp;🎉🎉 A paper is accepted by the IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD). _(CCF A)_
- *2024.07*: &nbsp;🎉🎉 A paper is accepted by the IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD). _(CCF A)_
- *2024.02*: &nbsp;🎉🎉 A paper is accepted by the Proceedings of the 61st ACM/IEEE Design Automation Conference (DAC). _(CCF A)_
- *2023.11*: &nbsp;🎉🎉 A paper is accepted by the IEEE Transactions on Vehicular Technology (TVT).
- *2023.10*: &nbsp;🎉🎉 Received the National Scholarship for Postgraduate.

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Compass</div><a href="images/Compass.png" class="image-popup"><img src="images/Compass.png" alt="Compass 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[Compass: Co-Exploration of Mapping and Hardware for Heterogeneous Multi-Chiplet Accelerators Targeting LLM Inference Service Workloads](https://ieeexplore.ieee.org/document/11793209). TCAD 2026.

**Boyu Li**, Zongwei Zhu*, et al. 

**Keywords**
- Chiplet
- LLM Inference Service
- Design Space Exploration
- Mapping Hardware Co-optimization

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Magnifier</div><a href="images/Magnifier.png" class="image-popup"><img src="images/Magnifier.png" alt="Magnifier 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[Magnifier: A Chiplet Feature-Aware Test Case Generation Method for Deep Learning Accelerators](https://ieeexplore.ieee.org/document/10836817). TCAD 2025.

**Boyu Li**, Zongwei Zhu*, et al. 

**Keywords**
- Dataflow Optimization
- Generative Adversarial Network (GAN)
- Multichiplet Accelerators
- Test Case Generation

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MultiRuler</div><a href="images/MultiRuler.png" class="image-popup"><img src="images/MultiRuler.png" alt="MultiRuler 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[MultiRuler: A Multi-Dimensional Resource Modeling Method for Embedded Intelligent Systems of Autonomous Driving](https://ieeexplore.ieee.org/document/10354401). TVT 2024.

Youqing Xu, **Boyu Li**(co-first author), Zongwei Zhu*, et al.

**Keywords**
- Autonomous Driving
- Resource Modeling
- Embedded Intelligent Devices
- Artificial Intelligence
- Computing Performance
- Memory Usage
- Power Consumption


</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Arch2End</div><a href="images/Arch2end.png" class="image-popup"><img src="images/Arch2end.png" alt="Arch2End 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[Arch2End: Two-Stage Unified System-Level Modeling for Heterogeneous Intelligent Devices](https://ieeexplore.ieee.org/document/10745851). TCAD 2025.

Weihong Liu, Zongwei Zhu*, **Boyu Li**, et al.

**Keywords**
- Device Grouping
- Distributed Embedded System (DES)
- End-to-end Inference
- Hardware Architecture
- Heterogeneous Device Modeling
- Latency Prediction
- Scheduling

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MP3</div><a href="images/MP3.png" class="image-popup"><img src="images/MP3.png" alt="MP3 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[MP3: Mixed-Precision Pipeline Parallelism Framework for Heterogeneous Edge Devices](https://ieeexplore.ieee.org/abstract/document/11389853). TCAD 2026.

Yi Xiong, Weihong Liu, **Boyu Li**, et al. 

**Keywords**
- Edge Computing
- Pipeline Parallelism
- Post Training Quantization
- Latency Modeling
- Accuracy Proxy

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">BP-FedPEFT</div><a href="images/BP-FedPEFT.png" class="image-popup"><img src="images/BP-FedPEFT.png" alt="BP-FedPEFT 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[Memory-Efficient Federated Fine-Tuning of LLMs via Block-wise Progressive Training](https://neurips.cc/Conferences/2026/Schedule?showEvent=149884). NeurIPS 2026.

Qianyue Cao, Zongwei Zhu*, **Boyu Li**, et al.

**Keywords**
- Federated Fine-Tuning
- Memory-efficient computing
- Progressive training

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">BitLens-QAT</div><a href="images/BitLens-QAT.png" class="image-popup"><img src="images/BitLens-QAT.png" alt="BitLens-QAT 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[BitLens-QAT: Aligning Data, Block Grouping, and Objectives with Quantization-Induced Errors for Efficient Sub-4-Bit QAT](). AAAI 2027.

Qianyue Cao, Zirui Lian*, Jing Cao, **Boyu Li**, et al.

**Keywords**
- Quantization-aware Training
- Sub-4-bit Compression

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">PPFL</div><a href="images/PPFL.png" class="image-popup"><img src="images/PPFL.png" alt="PPFL 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[PPFL: A Parameter Behavior-Driven Plug-in Personalization Engine for Federated Learning](https://ojs.aaai.org/index.php/AAAI/article/view/39073). AAAI 2026.

Qianyue Cao, Zongwei Zhu*, Zirui Lian, Rui Zhang, **Boyu Li**, et al.

**Keywords**
- Personalized Federated Learning
- Non-iid
- Model Decoupling

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AsyncGrid</div><a href="images/AsyncGrid.png" class="image-popup"><img src="images/AsyncGrid.png" alt="AsyncGrid 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[AsyncGrid: An Intra- and Inter-Layer Asynchronous Hybrid Parallelism System for Responsive Edge LLM Inference](https://ieeexplore.ieee.org/abstract/document/11389853). TCAD 2026.

Yi Xiong, Rui Zhang, Yulong Zu, Weihong Liu, Zongwei Zhu*, Jiawei Geng, **Boyu Li**, et al. 

**Keywords**
- LLM Inference
- Edge Computing
- Model Parallelism
- Response Latency

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">eLLM</div><a href="images/eLLM.png" class="image-popup"><img src="images/eLLM.png" alt="eLLM 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[eLLM: Elastic Memory Management Framework for Efficient LLM Serving](https://dl.acm.org/doi/10.1145/3770743.3804144). DAC 2026.

Jiale Xu, Yi Xiong, Rui Zhang, Cong Guo, Zihan Liu, Yangjie Zhou, Weiming Hu, Hao Wu, **Boyu Li**, et al. 

**Keywords**
- LLM Serving
- Memory Management
- Memory Virtualization

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">PowerLens</div><a href="images/PowerLens.png" class="image-popup"><img src="images/PowerLens.png" alt="PowerLens 方法框架" width="100%"></a></div></div>
<div class='paper-box-text' markdown="1">

[PowerLens: An Adaptive DVFS Framework for Optimizing Energy Efficiency in Deep Neural Networks](https://dl.acm.org/doi/abs/10.1145/3649329.3655956). DAC 2024.

Jiawei Geng, Zongwei Zhu*, Weihong Liu, Xuehai Zhou, **Boyu Li**

**Keywords**
- DNNs
- Energy Efficiency
- Adaptive DVFS
- Power Characterization

</div>
</div>


# 🎖 Honors and Awards
- *2025.03*  Suzhou Industrial Park Scholarship.
- *2023.10*  **National Scholarship**.
- *2022.11*  ICPC Asia Regional Contest, Bronze Medal.
- *2021.08*  National Finals of the National College IoT Design Competition, First Prize.
- *2021.05*  China Collegiate Programming Contest - Team Ladder Tournament, Second Prize (Individual).
- *2021.04*  ICPC Asia Regional Contest, Bronze Medal.
- *2021.03*  National College Student Innovation Training Program Project, Outstanding Completion.
- *2020.10*  National Endeavor Scholarship.
- *2020.10*  CCF Collegiate Computer Systems and Programming Competition (East China Region), Bronze Medal.
- *2020.09*  CCF-CSP Computer Software Proficiency Certification, Score of 340 (Top 1.5%).

# 📖 Educations
- *2022.09 - 2027.06*, Eng.D. University of Science and Technology of China, Computer Science and Technology. 
- *2018.09 - 2022.06*, B.E. Tongji University, Computer Science and Technology.

