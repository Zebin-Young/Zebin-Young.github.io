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

Zebin Yang is a Ph.D. student at the School of Integrated Circuits, Peking University, advised by [Prof. Meng Li](https://www.ai.pku.edu.cn/info/1158/2309.htm), and holds a B.S. (with Honors) from the School of EECS, Peking University. His current research interest lies in **real-time VLA inference, agentic Robot Policy, and steady robot control**. He has published 6 first-author papers, including **EagleVLA (CoRL’26 Spotlight, Top 4.4%)**. **EagleVLA-Edge** has been deployed on robot platforms of PrimeBot, PsiBot, and X Square Robot, supporting 40+ task types. He has received National Scholarship, PKU Merit Student award (3 times) and PKU Outstanding Graduate.

Curriculum vitae · [中文](/files/CV_Zebin_Yang_CN.pdf) · [English](/files/Clean_Resume_YZB.pdf)


# 📖 Educations
- [2024.06-Now] PH.D., School of Integrated Circuits,  Peking University (PKU)
- [2020.09-2024.06] B.S., School of Electronic Engineering and Computer Science, Peking University (PKU) **(with Honors)**


<span class='anchor' id='internships'></span>

# 🤝 Internships & Industry Collaboration

## PrimeBot, Beijing, China

*Feb. 2026 – Sept. 2026*

**Research output:** EagleVLA (CoRL’26 Spotlight, Top 4.4%, first author); EagleVLA-Edge (open-source, real-time on-device deployment)

### EagleVLA: perception–execution alignment via future environment prediction (System 1)

Advised by Jiafeng Xu and Hao Dong.

- **Key challenge:** asynchronous inference overlaps VLA inference with action execution to raise the control frequency, but the world changes during inference, so observations are refreshed later than actions are executed. This brings perception–execution misalignment and long reaction time, leading to task failure, especially under long inference latency.
- **Method:** a lightweight correction module of about 40M parameters (about 1% of the full model) predicts future environment states from the current observation and the committed action chunk, so the action expert plans on “future environment states”; the VLA observation refresh is scheduled adaptively by prediction confidence.
- **Results:** on LIBERO under long latency, average success rate improves by 7.0% over RTC and 14.8% over VLASH; end-to-end reaction time drops from 162.9 ms to 51.7 ms; deployed end-to-end on real robots at PrimeBot (cloth folding), PsiBot (40+ general task types per unit) and X Square Robot (block stacking and other long-horizon tasks).

### EagleVLA-Edge: VLA inference engine and on-device deployment (System 1)

- **Key challenge:** VLA deployment relies on PyTorch/JAX and CUDA server stacks; operator coverage on Jetson Orin/Thor, desktop CPUs and domestic NPUs is incomplete, and memory and power are constrained on edge devices. The official OpenPI engine exceeds 1 s of inference latency on Orin, making it hard to reach closed-loop control frequency.
- **Method:** we built an VLA inference engine on top of llama.cpp with unified GPU/CPU/NPU backends; graph reuse and GPU-resident buffers remove per-step graph rebuilding and host–device copies; multi-step denoising-flow unrolling lowers graph-rebuild cost; low-bit weight loading is supported.
- **Results:** control frequency rises from 0.70 to 10.30 Hz on Jetson Orin (14.7×), 2.18 to 16.37 Hz on Jetson Thor (7.5×), and 6.14 to 40.48 Hz on RTX 4090 (6.6×); on a 500 Wh battery, endurance extends from 1.5 h to 11.4 h; deployed at PrimeBot, PsiBot (40+ general task types per unit) and X Square Robot, with success rate of Orin-side deployment matching RTX 4090.

## Shenzhen Institute of Artificial Intelligence and Robotics for Society, Shenzhen, China

*Sept. 2024 – Sept. 2025*

**Research output:** EfficientNav (NeurIPS’25, CCF-A, first author); KEEP (DAC’26, CCF-A, first author)

### EfficientNav / KEEP: agentic robot policy for long-horizon tasks (System 2)

Advised by Bo Yu.

- **Key challenge:** long-horizon household tasks face dynamic, complex scenes, and an embodied agent must repeatedly retrieve past observations, spatial structure and task progress, which creates long contexts and long latency. Memory also changes easily in dynamic environments and triggers frequent replanning. And a single VLM handles poorly on fine operation that demands physical-world interaction.
- **Method:** we built a storage–retrieval–update framework for embodied memory on vLLM, organizing episodic memory, spatial maps and task progress hierarchically. It separates key memory from other memories by access frequency, and stores memories with KV-cache; a System 2 / System 1 architecture lets the agent call low-level skills for fine operation.
- **Results:** with a 34B model, success rate improves by 11.1% over GPT-based baselines, real-time latency drops by 6.7× and end-to-end latency by 4.7×.

## X Square Robot, Shenzhen, China

*Sept. 2026 – Dec. 2026*

**Research output:** F2S-VLA (first author, under review)

### F2S-VLA: steady robot control for fast VLA inference (robot control)

Advised by Lufang Chen.

- **Key challenge:** tasks like logistics sorting needs fast reactions, so the VLA infers continuously and switches action chunks more often; poor continuity at chunk boundaries causes jitter, failing grasps and placements and stalling long-horizon tasks.
- **Method:** decouples trajectory discontinuity into an observation-driven and a noise-induced component; use their relative magnitude and directional consistency to smoothly interpolate new predictions into the anchor trajectory; controller-side interpolation aligns the timing of trajectories with sub-2 ms error.
- **Results:** deployed on 10 advanced VLA inference engines, improving accuracy by 8.3% on RoboCasa; reaches 93.9% long-horizon real-robot success rate, with smooth trajectories in block stacking and table tidying, validated over long real-robot runs.

# 🔥 News
- 🎉 [2026.9] I was awarded the National Scholarship (Ph.D Students)!
- 🎉 [2026.9.5] Our paper EagleVLA is accepted by CoRL 2026 (**Spotlight**, Top 4.4%)!
- 🎉 [2026.2.23] Our paper KEEP is accepted by DAC 2026!
- 🎉 [2026.2.23] Our paper DySL-VLA is accepted by DAC 2026!
- 🎉 [2025.9.18] Our paper EfficientNav is accepted by NeurIPS 2025!


# 📝 Publications
- <span style="color:red">EagleVLA: Towards Onboard Real-Time Robot Control via Foresight-Aligned Asynchronous Inference</span> \
  **Zebin Yang**, Qi Wang, Yunhe Wang, Xiurui Guo, Bo Yu, Shaoshan Liu, Jiafeng Xu, Hao Dong, Meng Li \
  <span style="color:red">CoRL 2026 (**Spotlight**, Top 4.4%)</span>, [[Paper](https://arxiv.org/abs/2607.12659)] [[Code](https://github.com/PKU-SEC-Lab/EagleVLA)] [[Edge Runtime](https://github.com/PKU-SEC-Lab/EagleVLA-Edge)]
- KEEP: A KV-Cache-Centric Memory Management System for Efficient Embodied Planning \
  **Zebin Yang**, Tong Xie, Baotong Lu, Bo Yu, Shaoshan Liu, Meng Li \
  DAC 2026, CCF-A, [[Paper](https://arxiv.org/abs/2602.23592)] [[Github](https://github.com/PKU-SECLab/KEEP_Embodied_Memory)]
- DySL-VLA: Efficient Vision-Language-Action Model Inference via Dynamic-Static Layer-Skipping for Robot Manipulation \
  **Zebin Yang**, Yijiahao Qi, Tong Xie, Bo Yu, Shaoshan Liu, Meng Li \
  DAC 2026, CCF-A, [[Paper](https://arxiv.org/abs/2602.22896)] [[Github](https://github.com/PKU-SEC-Lab/DYSL_VLA)]
- EfficientNav: Towards On-Device Object-Goal Navigation with Navigation Map Caching and Retrieval \
  **Zebin Yang**, Sunjian Zheng, Tong Xie, Tianshi Xu, Bo Yu, Fan Wang, Jie Tang, Shaoshan Liu, Meng Li \
  NeurIPS 2025, CCF-A, [[Paper](https://arxiv.org/abs/2510.18546)] [[Github](https://github.com/PKU-SEC-Lab/EfficientNav)]
- MCUBERT: Memory-efficient BERT inference on commodity microcontrollers \
  **Zebin Yang\***, Renze Chen\*, Taiqiang Wu, Ngai Wong, Yun Liang, Runsheng Wang, Ru Huang, Meng Li \
  ICCAD 2024, CCF-B, [[Paper](https://arxiv.org/abs/2410.17957)]
- FastQuery: Communication-efficient Embedding Table Query for Private LLMs inference \
  Chenqi Lin\*, Tianshi Xu\*, **Zebin Yang\***, Runsheng Wang, Ru Huang, Meng Li \
  DAC 2024, CCF-A, [[Paper](https://arxiv.org/abs/2405.16241)]
- Propd: Dynamic token tree pruning and generation for llm parallel decoding \
  Shuzhang Zhong, **Zebin Yang**, Ruihao Gong, Runsheng Wang, Ru Huang, Meng Li \
  ICCAD 2024, CCF-B, [[Paper](https://arxiv.org/abs/2402.13485)]
- Lightmamba: Efficient mamba acceleration on fpga with quantization and hardware co-design \
  Renjie Wei\*, Songqiang Xu\*, Linfeng Zhong\*, **Zebin Yang**, Qingyu Guo, Yuan Wang, Runsheng Wang, Meng Li \
  DATE 2024, CCF-B, [[Paper](https://arxiv.org/abs/2502.15260)] [[Github](https://github.com/PKU-SEC-Lab/LightMamba)]




# 🎖 Honors and Awards
- <span style="color:red">[2026.09] National Scholarship (Ph.D Students)</span>
- [2026.09] Merit Student
- [2024.07] Outstanding Graduates at Peking University
- [2023.09] Merit Student
- [2023.12] UBIQUANT scholarship
- [2022.09] Merit Student
- [2022.12] Lee Wai Wing scholarship

# 🏆 Competition Awards
- [2022] First Prize, The 13th Chinese Mathematics Competitions (CMC)
- [2022] Second Prize, 2022 Contemporary Undergraduate Mathematical Contest in Modeling (CUMCM) (Higher Education Press Cup)
- [2022] Second Prize, The 38th National Regions Physics Competition
- [2021] Second Prize, 2021 Asia and Pacific Mathematical Contest in Modeling (APMCM)
