<div align="center">

<h1>Towards Reliable Vision–Language–Action Models: A Survey of Failure Detection, Diagnosis, and Recovery</h1>
<h4>A curated collection of research on failure handling in VLA-controlled robotic systems</h4>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)](CONTRIBUTING.md)
[![References](https://img.shields.io/badge/References-108-informational.svg)](REFERENCES.md)

</div>

This repository accompanies our survey manuscript (not yet published):

> **Towards Reliable Vision–Language–Action Models: A Survey of Failure Detection, Diagnosis, and Recovery** \
> Chinthani Sugandhika<sup>1,2</sup>, Chen Li<sup>1,2</sup>, Eric Peh<sup>1,2</sup>, Yagueli Valenzuela Martinez<sup>1,2,3</sup>, Hong Yang<sup>1,2</sup>, Basura Fernando<sup>1,2,4</sup> \
> <sup>1</sup>Institute of Advanced Intelligence and Computing, Agency for Science and Technology Research, Singapore. \
> <sup>2</sup>Centre for Frontier AI Research, Agency for Science and Technology Research, Singapore. \
> <sup>3</sup>College of Engineering, Drexel University, United States. \
> <sup>4</sup>College of Computing and Data Science, Nanyang Technological University, Singapore.

<!-- Add the official paper link and arXiv badge when the manuscript is publicly available. -->

## Overview

Vision-language-action (VLA) models connect visual perception and language understanding with robot action generation. This survey examines failure handling through three complementary capabilities: **failure detection**, **failure diagnosis**, and **failure recovery**. It also reviews datasets, benchmarks, evaluation metrics, and future research directions.

<p align="center">
  <img src="assets/taxonomy.png" alt="Taxonomy of VLA failure handling: detection, diagnosis, and recovery" width="100%" /><br />
  <strong>Taxonomy of VLA failure handling (Figure 2 of the survey).</strong>
</p>

## Citation

The survey is not yet publicly available. The official paper link and publication details will be added when it is released. In the meantime, the manuscript can be identified by the following provisional citation:

```bibtex
@unpublished{sugandhika2026reliable,
  title  = {Towards Reliable Vision--Language--Action Models: A Survey of Failure Detection, Diagnosis, and Recovery},
  author = {Sugandhika, Chinthani and Li, Chen and Peh, Eric and Valenzuela Martinez, Yagueli and Yang, Hong and Fernando, Basura},
  year   = {2026},
  note   = {Survey manuscript}
}
```

---

> If you find this resource useful, please consider starring the repository and citing our survey.
>
> Suggestions, corrections, and new papers are welcome through GitHub pull requests. See [the contribution guide](CONTRIBUTING.md).

---

**How to read the tables:** The paper lists follow the first two levels of the survey's section structure, with finer taxonomy categories combined under their parent headings. Papers may appear in more than one category. Paper titles, authors, years, and publication links follow the survey bibliography. Where the bibliography provides no URL or arXiv identifier, the title is listed without a paper hyperlink. Existing GitHub and project links are separately sourced; missing links do not establish that code is unavailable.

## Quick Links

- [Introduction](#introduction)
- [Failure Detection](#failure-detection)
  - [Failure Evidence Sources](#failure-evidence-sources)
  - [Failure Evidence Acquisition](#failure-evidence-acquisition)
  - [Detection Methods](#detection-methods)
  - [Detection Timing](#detection-timing)
  - [Time-varying Detection Thresholds](#time-varying-detection-thresholds)
- [Failure Diagnosis](#failure-diagnosis)
  - [Diagnostic Types](#diagnostic-types)
  - [Failure Localization](#failure-localization)
  - [Diagnostic Methods](#diagnostic-methods)
  - [Failure Taxonomies in Existing Work](#failure-taxonomies-in-existing-work)
- [Failure Recovery](#failure-recovery)
  - [Corrective Guidance](#corrective-guidance)
  - [Recovery Coordination](#recovery-coordination)
  - [Recovery Methods](#recovery-methods)
  - [Recovery Mechanisms](#recovery-mechanisms)
  - [Recovery Targets](#recovery-targets)
- [Evaluation](#evaluation)
  - [Datasets and Benchmarks](#datasets-and-benchmarks)
  - [Metrics](#metrics)
  - [Fragmented Evaluation and Limited Comparability](#fragmented-evaluation-and-limited-comparability)
- [Future Directions](#future-directions)
  - [Failure-Aware Training and Continual Learning](#failure-aware-training-and-continual-learning)
  - [Sim-to-Real Transfer of Failure Handling](#sim-to-real-transfer-of-failure-handling)
  - [Failure Handling in Human-Robot Interaction](#failure-handling-in-human-robot-interaction)
  - [Failure Handling Across Robot Fleets](#failure-handling-across-robot-fleets)
  - [Standardized Evaluation for End-to-End Failure-Handling](#standardized-evaluation-for-end-to-end-failure-handling)
- [Conclusion](#conclusion)
- [Full reference index](REFERENCES.md)
- [Contributing](CONTRIBUTING.md)
- [License](#license)

## Introduction

*Survey Section 1.*

Background and related literature from the introduction and Figure 1.

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **RT-1** <br> [RT-1: Robotics transformer for real-world control at scale](https://arxiv.org/abs/2212.06817) <br> Brohan, A., Brown, N., Carbajal, J., Chebotar, Y., Dabis, J., Finn, C., . . . others (2022) | [Paper](https://arxiv.org/abs/2212.06817) |
| **Octo** <br> [Octo: An open-source generalist robot policy](https://arxiv.org/abs/2405.12213) <br> Team, O.M., Ghosh, D., Walke, H., Pertsch, K., Black, K., Mees, O., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.12213) |
| **OpenVLA** <br> [OpenVLA: An open-source vision-language-action model](https://arxiv.org/abs/2406.09246) <br> Kim, M.J., Pertsch, K., Karamcheti, S., Xiao, T., Balakrishna, A., Nair, S., . . . others (2024) | [Paper](https://arxiv.org/abs/2406.09246) |
| **Pi0** <br> [Pi0: A vision-language-action flow model for general robot control](https://arxiv.org/abs/2410.24164) <br> Black, K., Brown, N., Driess, D., Esmail, A., Equi, M., Finn, C., . . . others (2024) | [Paper](https://arxiv.org/abs/2410.24164) |
| **Pi0.5** <br> [Pi0.5: a vision-language-action model with open-world generalization](https://arxiv.org/abs/2504.16054) <br> Intelligence, P., Black, K., Brown, N., Darpinian, J., Dhabalia, K., Driess, D., . . . others (2025) | [Paper](https://arxiv.org/abs/2504.16054) |
| **SpatialVLA** <br> [SpatialVLA: Exploring spatial representations for visual-language-action model](https://arxiv.org/abs/2501.15830) <br> Qu, D., Song, H., Chen, Q., Yao, Y., Ye, X., Ding, Y., . . . others (2025) | [Paper](https://arxiv.org/abs/2501.15830) |
| **GR00T N1** <br> [GR00T N1: An open foundation model for generalist humanoid robots](https://arxiv.org/abs/2503.14734) <br> Bjorck, J., Castañeda, F., Cherniadev, N., Da, X., Ding, R., Fan, L., . . . others (2025) | [Paper](https://arxiv.org/abs/2503.14734) |
| **DreamVLA** <br> DreamVLA: a vision-language-action model dreamed with comprehensive world knowledge <br> Zhang, W., Liu, H., Qi, Z., Wang, Y., Yu, X., Zhang, J., . . . others (2026) | Paper URL not provided in survey |
| **InstructVLA** <br> Vision-language-action instruction tuning: From understanding to manipulation <br> Yang, S., Li, H., Wang, B., Chen, Y., Tian, Y., Wang, T., . . . Pang, J. (2026) | Paper URL not provided in survey |
| **Green-VLA** <br> [Green-VLA: Staged vision-language-action model for generalist robots](https://arxiv.org/abs/2602.00919) <br> Apanasevich, I., Artemyev, M., Babakyan, R., Fedotova, P., Grankin, D., Kupryashin, E., . . . others (2026) | [Paper](https://arxiv.org/abs/2602.00919) |
| **ST4VLA** <br> [ST4VLA: Spatially guided training for vision-language-action models](https://arxiv.org/abs/2602.10109) <br> Ye, J., Wang, F., Gao, N., Yu, J., Zhu, Y., Wang, B., . . . others (2026) | [Paper](https://arxiv.org/abs/2602.10109) |
| **Qwen-VLA** <br> [Qwen-VLA: Unifying vision-language-action modeling across tasks, environments, and robot embodiments](https://arxiv.org/abs/2605.30280) <br> Wang, Q., Li, M., Guan, J., Ye, J., Xie, S., Liu, Y., . . . others (2026) | [Paper](https://arxiv.org/abs/2605.30280) |
| **LingBot-VLA** <br> [A pragmatic VLA foundation model](https://arxiv.org/abs/2601.18692) <br> Wu, W., Lu, F., Wang, Y., Yang, S., Liu, S., Wang, F., . . . others (2026) | [Paper](https://arxiv.org/abs/2601.18692) |
| **GaussVLA** <br> [GaussVLA: Geometry-aware spatial reasoning for vision-language-action model](https://arxiv.org/abs/2608.24959) <br> Sarowar, M.S., Islam, M.T., Kim, S., Ahn, S. (2026) | [Paper](https://arxiv.org/abs/2608.24959) |
| **GeneralVLA** <br> [GeneralVLA: Generalizable vision-language-action models with knowledge-guided trajectory planning](https://arxiv.org/abs/2602.04315) <br> Ma, G., Wang, S., Zhang, Z., Yu, S., Tang, H. (2026) | [Paper](https://arxiv.org/abs/2602.04315) |
| **RynnVLA-Latent** <br> [RynnVLA-Latent: Scaling robotic manipulation foundation models with 3d-grounded latent actions](https://arxiv.org/abs/2610.34356) <br> Zhao, H., Zhao, X., Su, Z., Hou, B., Tang, Y., Wang, F., . . . others (2026) | [Paper](https://arxiv.org/abs/2610.34356) |
| **ACoT-VLA** <br> ACoT-VLA: Action chain-of-thought for vision-language-action models <br> Zhong, L., Liu, Y., Wei, Y., Xiong, Z., Liu, S., Ren, G. (2026) | Paper URL not provided in survey |
| **Xiaomi-Robotics-1** <br> [Xiaomi-Robotics-1: Scaling vision-language-action models with over 100k hours of real-world trajectories](https://arxiv.org/abs/2607.15330) <br> Team, X.R., Guo, J., Jin, P., Li, J., Li, P., Li, Y., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.15330) |
| **MMaDA-VLA** <br> [MMaDA-VLA: Large diffusion vision-language-action model with unified multi-modal instruction and generation](https://arxiv.org/abs/2603.25406) <br> Liu, Y., Ding, P., Jiang, T., Wang, X., Song, W., Lin, M., . . . others (2026) | [Paper](https://arxiv.org/abs/2603.25406) |
| **CoT-VLA** <br> CoT-VLA: Visual chain-of-thought reasoning for vision-language-action models <br> Zhao, Q., Lu, Y., Kim, M.J., Fu, Z., Zhang, Z., Wu, Y., . . . others (2025) | Paper URL not provided in survey |
| **RT-2** <br> [RT-2: Vision-language-action models transfer web knowledge to robotic control](https://arxiv.org/abs/2307.15818) <br> Brohan, A., Brown, N., Carbajal, J., Chebotar, Y., Chen, X., Choromanski, K., . . . others (2023) | [Paper](https://arxiv.org/abs/2307.15818) |
| Multimodal fusion with vision-language-action models for robotic manipulation: A systematic review <br> Din, M.U., Akram, W., Saoud, L.S., Rosell, J., Hussain, I. (2025) | Paper URL not provided in survey |
| Vision-language-action models for robotics: A review towards real-world applications <br> Kawaharazuka, K., Oh, J., Yamada, J., Posner, I., Zhu, Y. (2025) | Paper URL not provided in survey |
| A survey on vision–language–action models for embodied AI <br> Ma, Y., Song, Z., Zhuang, Y., Hao, J., King, I. (2026) | Paper URL not provided in survey |
| [Vision-language-action (VLA) models: Concepts, progress, applications and challenges](https://arxiv.org/abs/2505.04769) <br> Sapkota, R., Cao, Y., Roumeliotis, K.I., Karkee, M. (2025) | [Paper](https://arxiv.org/abs/2505.04769) |
| [Large vlm-based vision-language-action models for robotic manipulation: A survey](https://arxiv.org/abs/2508.13073) <br> Shao, R., Li, W., Zhang, L., Zhang, R., Liu, Z., Chen, R., Nie, L. (2025) | [Paper](https://arxiv.org/abs/2508.13073) |
| [An anatomy of vision-language-action models: From modules to milestones and challenges](https://arxiv.org/abs/2512.11362) <br> Xu, C., Zhang, S., Liu, Y., Sun, B., Chen, W., Xu, B., . . . others (2025) | [Paper](https://arxiv.org/abs/2512.11362) |
| [Pure vision language action (VLA) models: A comprehensive survey](https://arxiv.org/abs/2509.19012) <br> Zhang, D., Sun, J., Hu, C., Wu, X., Yuan, Z., Zhou, R., . . . Zhou, Q. (2025) | [Paper](https://arxiv.org/abs/2509.19012) |
| [A survey on vision-language-action models: An action tokenization perspective](https://arxiv.org/abs/2507.01925) <br> Zhong, Y., Bai, F., Cai, S., Huang, X., Chen, Z., Zhang, X., . . . others (2025) | [Paper](https://arxiv.org/abs/2507.01925) |
| [Parallels between VLA model post-training and human motor learning: Progress, challenges, and trends](https://arxiv.org/abs/2506.20966) <br> Xiang, T.-Y., Jin, A.-Q., Zhou, X.-H., Gui, M.-J., Xie, X.-L., Liu, S.-Q., . . . others (2025) | [Paper](https://arxiv.org/abs/2506.20966) |
| A survey on efficient vision-language-action models <br> Yu, Z., Wang, B., Zeng, P., Zhang, H., Zhang, J., Wang, Z., . . . Shen, H.T. (2026) | Paper URL not provided in survey |
| The evaluation bottleneck of vision-language-action models: A evaluation-centric survey <br> Song, Z., Liu, H., Wang, X., Li, S., Li, X., Ji, Y., . . . others (2026) | Paper URL not provided in survey |
| [Vision-language-action in robotics: A survey of datasets, benchmarks, and data engines](https://arxiv.org/abs/2604.23001) <br> Wang, Z., Wang, B., Zhang, H., Du, T., Chen, T., Sun, G., . . . Li, A. (2026) | [Paper](https://arxiv.org/abs/2604.23001) |
| [From human videos to robot manipulation: A survey on scalable vision-language-action learning with human-centric data](https://arxiv.org/abs/2606.00054) <br> Feng, Z., Li, Q., Liang, H., Yang, R., Shen, Y., Du, Z., . . . others (2026) | [Paper](https://arxiv.org/abs/2606.00054) |
| A survey on vision-language-action models for autonomous driving <br> Jiang, S., Huang, Z., Qian, K., Luo, Z., Zhu, T., Zhong, Y., . . . others (2025) | Paper URL not provided in survey |
| [Vision-language-action safety: Threats, challenges, evaluations, and mechanisms](https://arxiv.org/abs/2604.23775) <br> Li, Q., Yin, B., Huang, W., Liu, R., Zou, B., Yu, R., . . . Wang, X. (2026) | [Paper](https://arxiv.org/abs/2604.23775) |
| Safety of vision-language-action models: A survey from lifecycle perspectives <br> Yuan, W., Liu, F., Wei, R., Wang, Z., Gao, Y., Fang, B., . . . Liao, Q. (2026) | Paper URL not provided in survey |
| On fault detection and diagnosis in robotic systems <br> Khalastchi, E., & Kalech, M. (2018) | Paper URL not provided in survey |
| **SafeLab** <br> SafeLab: An interactive high-fidelity benchmark for embodied safety in scientific robotics <br> Bai, F., Li, Y., Wu, R., Wang, P., Wang, Y., Zhu, B.H., . . . others (2026) | Paper URL not provided in survey |
| **LIBERO-RECOVER** <br> [LIBERO-RECOVER: Beyond task success towards failure recovery in robotic manipulation models](https://arxiv.org/abs/2609.05178) <br> Liu, L., Bao, Z., Zhang, L., Song, Z., Yang, W., Zhuang, Y., . . . Lu, H. (2026) | [Paper](https://arxiv.org/abs/2609.05178) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| **SO-101** <br> [Benchmarking vision-language-action models on SO-101: Failure and recovery analysis](https://arxiv.org/abs/2606.08881) <br> Yu, Y., & Qiu, X. (2026) | [Paper](https://arxiv.org/abs/2606.08881) |
| **Foresight** <br> [Foresight: Failure detection for long-horizon robotic manipulation with action-conditioned world model latents](https://arxiv.org/abs/2606.23085) <br> Zhang, H., Lu, Y., Wang, B., Kang, X., Kuo, Y.-L., Cheng, Z., . . . Jenkins, O.C. (2026) | [Paper](https://arxiv.org/abs/2606.23085) |
| [![GitHub stars](https://img.shields.io/github/stars/vla-safe/SAFE?style=social)](https://github.com/vla-safe/SAFE) <br> **SAFE** <br> SAFE: Multitask failure detection for vision-language-action models <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **TCoT** <br> TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | Paper URL not provided in survey |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **LIBERO-CF** <br> [When vision overrides language: Evaluating and mitigating counterfactual failures in VLAs](https://arxiv.org/abs/2602.17659) <br> Fang, Y., Feng, Y., Jing, D., Liu, J., Yang, Y., Wei, Z., . . . Ding, M. (2026) | [Paper](https://arxiv.org/abs/2602.17659) |
| **VLA-FixBench** <br> Can VLMs diagnose and recover from VLA manipulation faults? <br> Yan, B., Xiao, J., Liu, K., Zhang, J., Zhang, Z., Jia, Q., . . . others (2026) | Paper URL not provided in survey <br> [Project](https://bowen-yan-research.github.io/papers/vla-fault-recovery/) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| **Back to the Familiar Future** <br> [Back to the familiar future: Failure recovery for VLA policies via pre-imagined milestone selection](https://arxiv.org/abs/2606.09258) <br> Shin, S., Kim, J., Park, H., Kim, H., Lee, H., Kim, H.-S., Zhang, B.-T. (2026) | [Paper](https://arxiv.org/abs/2606.09258) |
| **Sentinel-VLA** <br> [Sentinel-VLA: A metacognitive VLA model with active status monitoring for dynamic reasoning and error recovery](https://arxiv.org/abs/2605.01191) <br> Li, W., Su, X., Niu, D., Cao, Y., Xu, H., Qu, Z., . . . Xu, C. (2026) | [Paper](https://arxiv.org/abs/2605.01191) |
| [![GitHub stars](https://img.shields.io/github/stars/agiachris/sentinel?style=social)](https://github.com/agiachris/sentinel) <br> **Sentinel** <br> [Unpacking failure modes of generative policies: Runtime monitoring of consistency and progress](https://arxiv.org/abs/2410.04640) <br> Agia, C., Sinha, R., Yang, J., Cao, Z.-a., Antonova, R., Pavone, M., Bohg, J. (2024) | [Paper](https://arxiv.org/abs/2410.04640) <br> [GitHub](https://github.com/agiachris/sentinel) <br> [Project](https://sites.google.com/stanford.edu/sentinel/home) |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |

## Failure Detection

*Survey Section 2.*

Has task execution failed, is it failing, or is it likely to fail?

### Failure Evidence Sources

*Survey Section 2.1.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| [![GitHub stars](https://img.shields.io/github/stars/vla-safe/SAFE?style=social)](https://github.com/vla-safe/SAFE) <br> **SAFE** <br> SAFE: Multitask failure detection for vision-language-action models <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **TDQC** <br> [Temporal difference calibration in sequential tasks: Application to vision-language-action models](https://arxiv.org/abs/2604.20472) <br> Francis-Meretzki, S., Mutti, M., Romano, Y., Tamar, A. (2026) | [Paper](https://arxiv.org/abs/2604.20472) |
| **SAFECAST** <br> [SAFECAST: Robust failure detection for VLA policies with contrast-set training and calibration](https://arxiv.org/abs/2608.04246) <br> Rajaprakash, H., Prajapati, A., Xue, R., Anwar, A., Thomason, J. (2026) | [Paper](https://arxiv.org/abs/2608.04246) |
| **VLA-FAIL** <br> [VLA-FAIL: Efficient task failure detection for finetuned vision-language-action models](https://arxiv.org/abs/2606.21386) <br> Seligmann, F., Gospodinov, E., Dincer, E.U., Neumann, G. (2026) | [Paper](https://arxiv.org/abs/2606.21386) |
| **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |
| **VLAConf** <br> [VLAConf: Calibrated task-success confidence for vision-language-action models](https://arxiv.org/abs/2605.29605) <br> Huang, D., Gu, A., Zhang, C., Zou, B., Dong, W., Cen, Z., . . . Zhang, H. (2026) | [Paper](https://arxiv.org/abs/2605.29605) |
| [![GitHub stars](https://img.shields.io/github/stars/ulaskarli/insight-vla-help-triggers?style=social)](https://github.com/ulaskarli/insight-vla-help-triggers) <br> **INSIGHT** <br> INSIGHT: Inference-time sequence introspection for generating help triggers in vision-language-action models <br> Karli, U.B., Shangguan, Z., FItzgerald, T. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/ulaskarli/insight-vla-help-triggers) <br> [Project](https://ulaskarli.github.io/insight-vla.github.io/) |
| **Tri-Info** <br> [Tri-Info: Generalizable, interpretable failure prediction for VLA models via information theory](https://arxiv.org/abs/2606.19998) <br> Yang, J., Zhang, Y., Yuan, W., Wan, H., Zhang, J., Hu, Z., Yang, Y. (2026) | [Paper](https://arxiv.org/abs/2606.19998) |
| Interpretable signals for vision-language-action model failure <br> Yang, T., & Mokalla, A. (2026) | Paper URL not provided in survey |
| **ProbeAct** <br> [ProbeAct: Probe-guided training-free failure recovery in vision-language-action models](https://arxiv.org/abs/2606.09740) <br> Zhang, F., Park, S., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09740) |
| **KNOWS** <br> [Your model already knows: Attention-guided safety filter for vision-language-action models](https://arxiv.org/abs/2606.09749) <br> Park, S., Zhang, F., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09749) |
| [The geometry of flow-matching uncertainty: A cost-free uncertainty proxy and its application in flow-based VLA failure detection](https://arxiv.org/abs/2607.27933) <br> Rao, Z., Zhao, Y., Guo, W., Fei, B., Guo, Y., Xiong, H. (2026) | [Paper](https://arxiv.org/abs/2607.27933) |
| [![GitHub stars](https://img.shields.io/github/stars/learnsyslab/fiper?style=social)](https://github.com/learnsyslab/fiper) <br> **FIPER** <br> Failure prediction at runtime for generative robot policies <br> Römer, R., Kobras, A., Worbis, L., Schoellig, A. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/learnsyslab/fiper) <br> [Project](https://tum-lsy.github.io/fiper_website/) |
| **ActProbe** <br> [ActProbe: Action-space probe for early failure detection of generative robot policies](https://arxiv.org/abs/2606.08508) <br> Huang, B., Li, X., Wang, X., Mi, L., Hao, Z., Wang, W., . . . Cao, T. (2026) | [Paper](https://arxiv.org/abs/2606.08508) |
| [![GitHub stars](https://img.shields.io/github/stars/agiachris/sentinel?style=social)](https://github.com/agiachris/sentinel) <br> **Sentinel** <br> [Unpacking failure modes of generative policies: Runtime monitoring of consistency and progress](https://arxiv.org/abs/2410.04640) <br> Agia, C., Sinha, R., Yang, J., Cao, Z.-a., Antonova, R., Pavone, M., Bohg, J. (2024) | [Paper](https://arxiv.org/abs/2410.04640) <br> [GitHub](https://github.com/agiachris/sentinel) <br> [Project](https://sites.google.com/stanford.edu/sentinel/home) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **TCoT** <br> TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | Paper URL not provided in survey |
| **Stage-Aware VLA-Corrector (Song et al.)** <br> [VLA-Corrector: Stage-aware observable state understanding for prompt-based closed-loop recovery of vision-language-action policies](https://arxiv.org/abs/2609.06508) <br> Song, C., Qian, B., Feng, Y., Song, Z. (2026) | [Paper](https://arxiv.org/abs/2609.06508) |
| **ReconVLA** <br> [ReconVLA: An uncertainty-guided and failure-aware vision-language-action framework for robotic control](https://arxiv.org/abs/2604.16677) <br> Chen, L., Lyu, Z., Beksi, W.J. (2026) | [Paper](https://arxiv.org/abs/2604.16677) |
| [Evaluating uncertainty and quality of visual language action-enabled robots](https://arxiv.org/abs/2507.17049) <br> Valle, P., Lu, C., Ali, S., Arrieta, A. (2025) | [Paper](https://arxiv.org/abs/2507.17049) |
| **ActFovea** <br> [ActFovea: Runtime safeguarding for VLA policies via spatiotemporal visual-action consistency](https://arxiv.org/abs/2607.29169) <br> Yu, W., Wang, T., Li, F., Li, X., Li, J., Zhu, L. (2026) | [Paper](https://arxiv.org/abs/2607.29169) |
| **DreamAvoid** <br> [DreamAvoid: Critical-phase test-time dreaming to avoid failures in VLA policies](https://arxiv.org/abs/2605.11750) <br> Fan, X., Lu, Y., Gao, S., Wu, X., Han, R., Li, M., Zhao, H. (2026) | [Paper](https://arxiv.org/abs/2605.11750) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| **SocialVLA** <br> [SocialVLA: A social perception gateway for human-reaction-based failure detection and recovery in VLA manipulation](https://arxiv.org/abs/2610.02360) <br> Konstantinova, S., Cabrera, M.A., Lykov, A., Tsetserukou, D. (2026) | [Paper](https://arxiv.org/abs/2610.02360) |
| **VLA-Scope** <br> [VLA-Scope: Shift-aware failure prediction for vision-language-action models](https://arxiv.org/abs/2609.21246) <br> Zhu, K., Liu, D., Liu, L. (2026) | [Paper](https://arxiv.org/abs/2609.21246) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |

### Failure Evidence Acquisition

*Survey Section 2.2.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| [![GitHub stars](https://img.shields.io/github/stars/vla-safe/SAFE?style=social)](https://github.com/vla-safe/SAFE) <br> **SAFE** <br> SAFE: Multitask failure detection for vision-language-action models <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |
| **SAFECAST** <br> [SAFECAST: Robust failure detection for VLA policies with contrast-set training and calibration](https://arxiv.org/abs/2608.04246) <br> Rajaprakash, H., Prajapati, A., Xue, R., Anwar, A., Thomason, J. (2026) | [Paper](https://arxiv.org/abs/2608.04246) |
| **VLAConf** <br> [VLAConf: Calibrated task-success confidence for vision-language-action models](https://arxiv.org/abs/2605.29605) <br> Huang, D., Gu, A., Zhang, C., Zou, B., Dong, W., Cen, Z., . . . Zhang, H. (2026) | [Paper](https://arxiv.org/abs/2605.29605) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| [Early warning signals for OpenVLA failure under visual distribution shift](https://arxiv.org/abs/2606.29699) <br> Mahato, D.T., & Ren, R. (2026) | [Paper](https://arxiv.org/abs/2606.29699) |
| **Tri-Info** <br> [Tri-Info: Generalizable, interpretable failure prediction for VLA models via information theory](https://arxiv.org/abs/2606.19998) <br> Yang, J., Zhang, Y., Yuan, W., Wan, H., Zhang, J., Hu, Z., Yang, Y. (2026) | [Paper](https://arxiv.org/abs/2606.19998) |
| [![GitHub stars](https://img.shields.io/github/stars/ulaskarli/insight-vla-help-triggers?style=social)](https://github.com/ulaskarli/insight-vla-help-triggers) <br> **INSIGHT** <br> INSIGHT: Inference-time sequence introspection for generating help triggers in vision-language-action models <br> Karli, U.B., Shangguan, Z., FItzgerald, T. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/ulaskarli/insight-vla-help-triggers) <br> [Project](https://ulaskarli.github.io/insight-vla.github.io/) |
| **ActProbe** <br> [ActProbe: Action-space probe for early failure detection of generative robot policies](https://arxiv.org/abs/2606.08508) <br> Huang, B., Li, X., Wang, X., Mi, L., Hao, Z., Wang, W., . . . Cao, T. (2026) | [Paper](https://arxiv.org/abs/2606.08508) |
| **VLA-FAIL** <br> [VLA-FAIL: Efficient task failure detection for finetuned vision-language-action models](https://arxiv.org/abs/2606.21386) <br> Seligmann, F., Gospodinov, E., Dincer, E.U., Neumann, G. (2026) | [Paper](https://arxiv.org/abs/2606.21386) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **Stage-Aware VLA-Corrector (Song et al.)** <br> [VLA-Corrector: Stage-aware observable state understanding for prompt-based closed-loop recovery of vision-language-action policies](https://arxiv.org/abs/2609.06508) <br> Song, C., Qian, B., Feng, Y., Song, Z. (2026) | [Paper](https://arxiv.org/abs/2609.06508) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |
| **ProbeAct** <br> [ProbeAct: Probe-guided training-free failure recovery in vision-language-action models](https://arxiv.org/abs/2606.09740) <br> Zhang, F., Park, S., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09740) |
| **ActFovea** <br> [ActFovea: Runtime safeguarding for VLA policies via spatiotemporal visual-action consistency](https://arxiv.org/abs/2607.29169) <br> Yu, W., Wang, T., Li, F., Li, X., Li, J., Zhu, L. (2026) | [Paper](https://arxiv.org/abs/2607.29169) |
| **GUARD** <br> [GUARD: Grounding uncertainty and ablation-based risk detection for diffusion-based VLAs](https://arxiv.org/abs/2608.04510) <br> Hegde, S., & Katta, J.Y.B. (2026) | [Paper](https://arxiv.org/abs/2608.04510) |
| **PFD** <br> [Perturbation-based uncertainty for failure detection in vision-language-action models](https://arxiv.org/abs/2606.20754) <br> Lee, Y., & Har, D. (2026) | [Paper](https://arxiv.org/abs/2606.20754) |
| **SAVE** <br> [Uncertainty quantification for flow-based vision-language-action models](https://arxiv.org/abs/2606.18043) <br> Römer, R., Seeliger, M., Liu, S., Sturgis, B., Bagatella, M., Marta, D., . . . Schoellig, A.P. (2026) | [Paper](https://arxiv.org/abs/2606.18043) |
| **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |

### Detection Methods

*Survey Section 2.3.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| [![GitHub stars](https://img.shields.io/github/stars/vla-safe/SAFE?style=social)](https://github.com/vla-safe/SAFE) <br> **SAFE** <br> SAFE: Multitask failure detection for vision-language-action models <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| **SAFECAST** <br> [SAFECAST: Robust failure detection for VLA policies with contrast-set training and calibration](https://arxiv.org/abs/2608.04246) <br> Rajaprakash, H., Prajapati, A., Xue, R., Anwar, A., Thomason, J. (2026) | [Paper](https://arxiv.org/abs/2608.04246) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |
| **ActProbe** <br> [ActProbe: Action-space probe for early failure detection of generative robot policies](https://arxiv.org/abs/2606.08508) <br> Huang, B., Li, X., Wang, X., Mi, L., Hao, Z., Wang, W., . . . Cao, T. (2026) | [Paper](https://arxiv.org/abs/2606.08508) |
| [![GitHub stars](https://img.shields.io/github/stars/ulaskarli/insight-vla-help-triggers?style=social)](https://github.com/ulaskarli/insight-vla-help-triggers) <br> **INSIGHT** <br> INSIGHT: Inference-time sequence introspection for generating help triggers in vision-language-action models <br> Karli, U.B., Shangguan, Z., FItzgerald, T. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/ulaskarli/insight-vla-help-triggers) <br> [Project](https://ulaskarli.github.io/insight-vla.github.io/) |
| Interpretable signals for vision-language-action model failure <br> Yang, T., & Mokalla, A. (2026) | Paper URL not provided in survey |
| **VLA-Scope** <br> [VLA-Scope: Shift-aware failure prediction for vision-language-action models](https://arxiv.org/abs/2609.21246) <br> Zhu, K., Liu, D., Liu, L. (2026) | [Paper](https://arxiv.org/abs/2609.21246) |
| [Early warning signals for OpenVLA failure under visual distribution shift](https://arxiv.org/abs/2606.29699) <br> Mahato, D.T., & Ren, R. (2026) | [Paper](https://arxiv.org/abs/2606.29699) |
| **Stage-Aware VLA-Corrector (Song et al.)** <br> [VLA-Corrector: Stage-aware observable state understanding for prompt-based closed-loop recovery of vision-language-action policies](https://arxiv.org/abs/2609.06508) <br> Song, C., Qian, B., Feng, Y., Song, Z. (2026) | [Paper](https://arxiv.org/abs/2609.06508) |
| **VLA-FAIL** <br> [VLA-FAIL: Efficient task failure detection for finetuned vision-language-action models](https://arxiv.org/abs/2606.21386) <br> Seligmann, F., Gospodinov, E., Dincer, E.U., Neumann, G. (2026) | [Paper](https://arxiv.org/abs/2606.21386) |
| **FAIL-Detect** <br> [Can we detect failures without failure data? uncertainty-aware runtime failure detection for imitation learning policies](https://arxiv.org/abs/2503.08558) <br> Xu, C., Nguyen, T.K., Dixon, E., Rodriguez, C., Miller, P., Lee, R., . . . Itkina, M. (2025) | [Paper](https://arxiv.org/abs/2503.08558) |
| **Tri-Info** <br> [Tri-Info: Generalizable, interpretable failure prediction for VLA models via information theory](https://arxiv.org/abs/2606.19998) <br> Yang, J., Zhang, Y., Yuan, W., Wan, H., Zhang, J., Hu, Z., Yang, Y. (2026) | [Paper](https://arxiv.org/abs/2606.19998) |
| **SAVE** <br> [Uncertainty quantification for flow-based vision-language-action models](https://arxiv.org/abs/2606.18043) <br> Römer, R., Seeliger, M., Liu, S., Sturgis, B., Bagatella, M., Marta, D., . . . Schoellig, A.P. (2026) | [Paper](https://arxiv.org/abs/2606.18043) |
| [![GitHub stars](https://img.shields.io/github/stars/NVlabs/AHA?style=social)](https://github.com/NVlabs/AHA) <br> **AHA** <br> [AHA: A vision-language-model for detecting and reasoning over failures in robotic manipulation](https://arxiv.org/abs/2410.00371) <br> Duan, J., Pumacay, W., Kumar, N., Wang, Y.R., Tian, S., Yuan, W., . . . Guo, Y. (2024) | [Paper](https://arxiv.org/abs/2410.00371) <br> [GitHub](https://github.com/NVlabs/AHA) <br> [Project](https://aha-iclr.github.io/) |
| **ARMOR** <br> Self-refining vision language model for robotic failure detection and reasoning <br> Qi, C., Wang, X., Yong, S., Sheng, S., Mao, H., Nambi, M., . . . others (2026) | Paper URL not provided in survey <br> [Project](https://sites.google.com/utexas.edu/armor) |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **FLARE** <br> FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | Paper URL not provided in survey |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FPC-VLA** <br> FPC-VLA: A vision-language-action framework with a supervisor for failure prediction and correction <br> Yang, Y., Duan, Z., Xie, T., Cao, F., Shen, P., Song, P., . . . others (2026) | Paper URL not provided in survey <br> [Project](https://fpcvla.github.io/) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **TCoT** <br> TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | Paper URL not provided in survey |
| **IVA** <br> Do what? teaching vision-language-action models to reject the impossible <br> Hsieh, W.-H., Hsieh, E., Niu, D., Darrell, T., Herzig, R., Chan, D.M. (2025) | Paper URL not provided in survey |
| **Sentinel-VLA** <br> [Sentinel-VLA: A metacognitive VLA model with active status monitoring for dynamic reasoning and error recovery](https://arxiv.org/abs/2605.01191) <br> Li, W., Su, X., Niu, D., Cao, Y., Xu, H., Qu, Z., . . . Xu, C. (2026) | [Paper](https://arxiv.org/abs/2605.01191) |
| **Foresight** <br> [Foresight: Failure detection for long-horizon robotic manipulation with action-conditioned world model latents](https://arxiv.org/abs/2606.23085) <br> Zhang, H., Lu, Y., Wang, B., Kang, X., Kuo, Y.-L., Cheng, Z., . . . Jenkins, O.C. (2026) | [Paper](https://arxiv.org/abs/2606.23085) |
| **DreamAvoid** <br> [DreamAvoid: Critical-phase test-time dreaming to avoid failures in VLA policies](https://arxiv.org/abs/2605.11750) <br> Fan, X., Lu, Y., Gao, S., Wu, X., Han, R., Li, M., Zhao, H. (2026) | [Paper](https://arxiv.org/abs/2605.11750) |
| **ContactGuard** <br> [ContactGuard: Pre-contact execution monitoring with action-conditioned latent world models](https://arxiv.org/abs/2608.13438) <br> Zheng, G., Johnson-Roberson, M., Zhi, W. (2026) | [Paper](https://arxiv.org/abs/2608.13438) |
| **VINE** <br> [Hierarchical vision language action model using success and failure demonstrations](https://arxiv.org/abs/2512.03913) <br> Park, J., Yoon, J., Jeon, B., Park, J., Shin, J., Cho, N., . . . Choi, S. (2025) | [Paper](https://arxiv.org/abs/2512.03913) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |
| **ProbeAct** <br> [ProbeAct: Probe-guided training-free failure recovery in vision-language-action models](https://arxiv.org/abs/2606.09740) <br> Zhang, F., Park, S., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09740) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |

### Detection Timing

*Survey Section 2.4.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| [![GitHub stars](https://img.shields.io/github/stars/vla-safe/SAFE?style=social)](https://github.com/vla-safe/SAFE) <br> **SAFE** <br> SAFE: Multitask failure detection for vision-language-action models <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **Tri-Info** <br> [Tri-Info: Generalizable, interpretable failure prediction for VLA models via information theory](https://arxiv.org/abs/2606.19998) <br> Yang, J., Zhang, Y., Yuan, W., Wan, H., Zhang, J., Hu, Z., Yang, Y. (2026) | [Paper](https://arxiv.org/abs/2606.19998) |
| **VLA-FAIL** <br> [VLA-FAIL: Efficient task failure detection for finetuned vision-language-action models](https://arxiv.org/abs/2606.21386) <br> Seligmann, F., Gospodinov, E., Dincer, E.U., Neumann, G. (2026) | [Paper](https://arxiv.org/abs/2606.21386) |
| **PFD** <br> [Perturbation-based uncertainty for failure detection in vision-language-action models](https://arxiv.org/abs/2606.20754) <br> Lee, Y., & Har, D. (2026) | [Paper](https://arxiv.org/abs/2606.20754) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |
| [![GitHub stars](https://img.shields.io/github/stars/learnsyslab/fiper?style=social)](https://github.com/learnsyslab/fiper) <br> **FIPER** <br> Failure prediction at runtime for generative robot policies <br> Römer, R., Kobras, A., Worbis, L., Schoellig, A. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/learnsyslab/fiper) <br> [Project](https://tum-lsy.github.io/fiper_website/) |
| **FAIL-Detect** <br> [Can we detect failures without failure data? uncertainty-aware runtime failure detection for imitation learning policies](https://arxiv.org/abs/2503.08558) <br> Xu, C., Nguyen, T.K., Dixon, E., Rodriguez, C., Miller, P., Lee, R., . . . Itkina, M. (2025) | [Paper](https://arxiv.org/abs/2503.08558) |
| **SAVE** <br> [Uncertainty quantification for flow-based vision-language-action models](https://arxiv.org/abs/2606.18043) <br> Römer, R., Seeliger, M., Liu, S., Sturgis, B., Bagatella, M., Marta, D., . . . Schoellig, A.P. (2026) | [Paper](https://arxiv.org/abs/2606.18043) |
| **SAFECAST** <br> [SAFECAST: Robust failure detection for VLA policies with contrast-set training and calibration](https://arxiv.org/abs/2608.04246) <br> Rajaprakash, H., Prajapati, A., Xue, R., Anwar, A., Thomason, J. (2026) | [Paper](https://arxiv.org/abs/2608.04246) |
| **CycleVLA** <br> [CycleVLA: Proactive self-correcting vision-language-action models via subtask backtracking and minimum bayes risk decoding](https://arxiv.org/abs/2601.02295) <br> Ma, C., Lu, K., Yang, G., Liu, J., Xu, S., Byrne, B., . . . Markham, A. (2026) | [Paper](https://arxiv.org/abs/2601.02295) |
| **VLAConf** <br> [VLAConf: Calibrated task-success confidence for vision-language-action models](https://arxiv.org/abs/2605.29605) <br> Huang, D., Gu, A., Zhang, C., Zou, B., Dong, W., Cen, Z., . . . Zhang, H. (2026) | [Paper](https://arxiv.org/abs/2605.29605) |
| **TDQC** <br> [Temporal difference calibration in sequential tasks: Application to vision-language-action models](https://arxiv.org/abs/2604.20472) <br> Francis-Meretzki, S., Mutti, M., Romano, Y., Tamar, A. (2026) | [Paper](https://arxiv.org/abs/2604.20472) |
| **IVA** <br> Do what? teaching vision-language-action models to reject the impossible <br> Hsieh, W.-H., Hsieh, E., Niu, D., Darrell, T., Herzig, R., Chan, D.M. (2025) | Paper URL not provided in survey |
| **DreamAvoid** <br> [DreamAvoid: Critical-phase test-time dreaming to avoid failures in VLA policies](https://arxiv.org/abs/2605.11750) <br> Fan, X., Lu, Y., Gao, S., Wu, X., Han, R., Li, M., Zhao, H. (2026) | [Paper](https://arxiv.org/abs/2605.11750) |
| **ActProbe** <br> [ActProbe: Action-space probe for early failure detection of generative robot policies](https://arxiv.org/abs/2606.08508) <br> Huang, B., Li, X., Wang, X., Mi, L., Hao, Z., Wang, W., . . . Cao, T. (2026) | [Paper](https://arxiv.org/abs/2606.08508) |
| [![GitHub stars](https://img.shields.io/github/stars/NVlabs/AHA?style=social)](https://github.com/NVlabs/AHA) <br> **AHA** <br> [AHA: A vision-language-model for detecting and reasoning over failures in robotic manipulation](https://arxiv.org/abs/2410.00371) <br> Duan, J., Pumacay, W., Kumar, N., Wang, Y.R., Tian, S., Yuan, W., . . . Guo, Y. (2024) | [Paper](https://arxiv.org/abs/2410.00371) <br> [GitHub](https://github.com/NVlabs/AHA) <br> [Project](https://aha-iclr.github.io/) |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FLARE** <br> FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | Paper URL not provided in survey |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| Interpretable signals for vision-language-action model failure <br> Yang, T., & Mokalla, A. (2026) | Paper URL not provided in survey |
| **ARMOR** <br> Self-refining vision language model for robotic failure detection and reasoning <br> Qi, C., Wang, X., Yong, S., Sheng, S., Mao, H., Nambi, M., . . . others (2026) | Paper URL not provided in survey <br> [Project](https://sites.google.com/utexas.edu/armor) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| [Shifting uncertainty to critical moments: Towards reliable uncertainty quantification for VLA model](https://arxiv.org/abs/2603.18342) <br> Tang, Y., Wang, T., Chen, Y., Zhang, B., Guan, Q., Tang, R. (2026) | [Paper](https://arxiv.org/abs/2603.18342) |

### Time-varying Detection Thresholds

*Survey Section 2.5.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| [![GitHub stars](https://img.shields.io/github/stars/vla-safe/SAFE?style=social)](https://github.com/vla-safe/SAFE) <br> **SAFE** <br> SAFE: Multitask failure detection for vision-language-action models <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **Foresight** <br> [Foresight: Failure detection for long-horizon robotic manipulation with action-conditioned world model latents](https://arxiv.org/abs/2606.23085) <br> Zhang, H., Lu, Y., Wang, B., Kang, X., Kuo, Y.-L., Cheng, Z., . . . Jenkins, O.C. (2026) | [Paper](https://arxiv.org/abs/2606.23085) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |

## Failure Diagnosis

*Survey Section 3.*

What went wrong, where, and why?

### Diagnostic Types

*Survey Section 3.1.*

Includes categorical and explanatory diagnosis, as well as contextual studies discussed in the survey as failure handling without explicit diagnosis. The latter are identified in the table and should not be interpreted as diagnostic methods.

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **ActFovea** <br> [ActFovea: Runtime safeguarding for VLA policies via spatiotemporal visual-action consistency](https://arxiv.org/abs/2607.29169) <br> Yu, W., Wang, T., Li, F., Li, X., Li, J., Zhu, L. (2026) | [Paper](https://arxiv.org/abs/2607.29169) |
| **VLA-Scope** <br> [VLA-Scope: Shift-aware failure prediction for vision-language-action models](https://arxiv.org/abs/2609.21246) <br> Zhu, K., Liu, D., Liu, L. (2026) | [Paper](https://arxiv.org/abs/2609.21246) |
| [![GitHub stars](https://img.shields.io/github/stars/NVlabs/AHA?style=social)](https://github.com/NVlabs/AHA) <br> **AHA** <br> [AHA: A vision-language-model for detecting and reasoning over failures in robotic manipulation](https://arxiv.org/abs/2410.00371) <br> Duan, J., Pumacay, W., Kumar, N., Wang, Y.R., Tian, S., Yuan, W., . . . Guo, Y. (2024) | [Paper](https://arxiv.org/abs/2410.00371) <br> [GitHub](https://github.com/NVlabs/AHA) <br> [Project](https://aha-iclr.github.io/) |
| **ARMOR** <br> Self-refining vision language model for robotic failure detection and reasoning <br> Qi, C., Wang, X., Yong, S., Sheng, S., Mao, H., Nambi, M., . . . others (2026) | Paper URL not provided in survey <br> [Project](https://sites.google.com/utexas.edu/armor) |
| **FLARE** <br> FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | Paper URL not provided in survey |
| **IVA** <br> Do what? teaching vision-language-action models to reject the impossible <br> Hsieh, W.-H., Hsieh, E., Niu, D., Darrell, T., Herzig, R., Chan, D.M. (2025) | Paper URL not provided in survey |
| [![GitHub stars](https://img.shields.io/github/stars/agiachris/sentinel?style=social)](https://github.com/agiachris/sentinel) <br> **Sentinel** <br> [Unpacking failure modes of generative policies: Runtime monitoring of consistency and progress](https://arxiv.org/abs/2410.04640) <br> Agia, C., Sinha, R., Yang, J., Cao, Z.-a., Antonova, R., Pavone, M., Bohg, J. (2024) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2410.04640) <br> [GitHub](https://github.com/agiachris/sentinel) <br> [Project](https://sites.google.com/stanford.edu/sentinel/home) |
| **ReconVLA** <br> [ReconVLA: An uncertainty-guided and failure-aware vision-language-action framework for robotic control](https://arxiv.org/abs/2604.16677) <br> Chen, L., Lyu, Z., Beksi, W.J. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2604.16677) |
| [![GitHub stars](https://img.shields.io/github/stars/vla-safe/SAFE?style=social)](https://github.com/vla-safe/SAFE) <br> **SAFE** <br> SAFE: Multitask failure detection for vision-language-action models <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) <br> *Context: failure handling without explicit diagnosis* | Paper URL not provided in survey <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **ActProbe** <br> [ActProbe: Action-space probe for early failure detection of generative robot policies](https://arxiv.org/abs/2606.08508) <br> Huang, B., Li, X., Wang, X., Mi, L., Hao, Z., Wang, W., . . . Cao, T. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2606.08508) |
| **VLAConf** <br> [VLAConf: Calibrated task-success confidence for vision-language-action models](https://arxiv.org/abs/2605.29605) <br> Huang, D., Gu, A., Zhang, C., Zou, B., Dong, W., Cen, Z., . . . Zhang, H. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2605.29605) |
| [![GitHub stars](https://img.shields.io/github/stars/ulaskarli/insight-vla-help-triggers?style=social)](https://github.com/ulaskarli/insight-vla-help-triggers) <br> **INSIGHT** <br> INSIGHT: Inference-time sequence introspection for generating help triggers in vision-language-action models <br> Karli, U.B., Shangguan, Z., FItzgerald, T. (2026) <br> *Context: failure handling without explicit diagnosis* | Paper URL not provided in survey <br> [GitHub](https://github.com/ulaskarli/insight-vla-help-triggers) <br> [Project](https://ulaskarli.github.io/insight-vla.github.io/) |
| **PFD** <br> [Perturbation-based uncertainty for failure detection in vision-language-action models](https://arxiv.org/abs/2606.20754) <br> Lee, Y., & Har, D. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2606.20754) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2605.30834) |
| [![GitHub stars](https://img.shields.io/github/stars/learnsyslab/fiper?style=social)](https://github.com/learnsyslab/fiper) <br> **FIPER** <br> Failure prediction at runtime for generative robot policies <br> Römer, R., Kobras, A., Worbis, L., Schoellig, A. (2026) <br> *Context: failure handling without explicit diagnosis* | Paper URL not provided in survey <br> [GitHub](https://github.com/learnsyslab/fiper) <br> [Project](https://tum-lsy.github.io/fiper_website/) |
| **SAVE** <br> [Uncertainty quantification for flow-based vision-language-action models](https://arxiv.org/abs/2606.18043) <br> Römer, R., Seeliger, M., Liu, S., Sturgis, B., Bagatella, M., Marta, D., . . . Schoellig, A.P. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2606.18043) |
| **VLA-FAIL** <br> [VLA-FAIL: Efficient task failure detection for finetuned vision-language-action models](https://arxiv.org/abs/2606.21386) <br> Seligmann, F., Gospodinov, E., Dincer, E.U., Neumann, G. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2606.21386) |
| **Tri-Info** <br> [Tri-Info: Generalizable, interpretable failure prediction for VLA models via information theory](https://arxiv.org/abs/2606.19998) <br> Yang, J., Zhang, Y., Yuan, W., Wan, H., Zhang, J., Hu, Z., Yang, Y. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2606.19998) |
| Interpretable signals for vision-language-action model failure <br> Yang, T., & Mokalla, A. (2026) <br> *Context: failure handling without explicit diagnosis* | Paper URL not provided in survey |
| **FPC-VLA** <br> FPC-VLA: A vision-language-action framework with a supervisor for failure prediction and correction <br> Yang, Y., Duan, Z., Xie, T., Cao, F., Shen, P., Song, P., . . . others (2026) <br> *Context: failure handling without explicit diagnosis* | Paper URL not provided in survey <br> [Project](https://fpcvla.github.io/) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2609.04277) |
| **AEGIS** <br> [AEGIS: A backup reflex for physical AI](https://arxiv.org/abs/2606.06660) <br> Chen, J. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2606.06660) |
| **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) <br> *Context: failure handling without explicit diagnosis* | [Paper](https://arxiv.org/abs/2608.14822) |
| **TCoT** <br> TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) <br> *Context: failure handling without explicit diagnosis* | Paper URL not provided in survey |

### Failure Localization

*Survey Section 3.2.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |

### Diagnostic Methods

*Survey Section 3.3.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **IVA** <br> Do what? teaching vision-language-action models to reject the impossible <br> Hsieh, W.-H., Hsieh, E., Niu, D., Darrell, T., Herzig, R., Chan, D.M. (2025) | Paper URL not provided in survey |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FLARE** <br> FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | Paper URL not provided in survey |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| [![GitHub stars](https://img.shields.io/github/stars/real-stanford/reflect?style=social)](https://github.com/real-stanford/reflect) <br> **REFLECT** <br> [REFLECT: Summarizing robot experiences for failure explanation and correction](https://arxiv.org/abs/2306.15724) <br> Liu, Z., Bahety, A., Song, S. (2023) | [Paper](https://arxiv.org/abs/2306.15724) <br> [GitHub](https://github.com/real-stanford/reflect) |

### Failure Taxonomies in Existing Work

*Survey Section 3.4.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| [![GitHub stars](https://img.shields.io/github/stars/NVlabs/AHA?style=social)](https://github.com/NVlabs/AHA) <br> **AHA** <br> [AHA: A vision-language-model for detecting and reasoning over failures in robotic manipulation](https://arxiv.org/abs/2410.00371) <br> Duan, J., Pumacay, W., Kumar, N., Wang, Y.R., Tian, S., Yuan, W., . . . Guo, Y. (2024) | [Paper](https://arxiv.org/abs/2410.00371) <br> [GitHub](https://github.com/NVlabs/AHA) <br> [Project](https://aha-iclr.github.io/) |
| **SO-101** <br> [Benchmarking vision-language-action models on SO-101: Failure and recovery analysis](https://arxiv.org/abs/2606.08881) <br> Yu, Y., & Qiu, X. (2026) | [Paper](https://arxiv.org/abs/2606.08881) |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| [Experiences from benchmarking vision-language-action models for robotic manipulation](https://arxiv.org/abs/2511.11298) <br> Zhang, Y., Qi, Y., Zheng, X. (2025) | [Paper](https://arxiv.org/abs/2511.11298) |
| **FLARE** <br> FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | Paper URL not provided in survey |
| **RepairVLA** <br> [RepairVLA: Enhancing vision-language-action models with failure repair mechanisms](https://openreview.net/pdf?id=fkGy5Cr1qB) <br> Anonymous (2026) | [Paper](https://openreview.net/pdf?id=fkGy5Cr1qB) |

## Failure Recovery

*Survey Section 4.*

How can task progress be restored?

### Corrective Guidance

*Survey Section 4.1.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **CycleVLA** <br> [CycleVLA: Proactive self-correcting vision-language-action models via subtask backtracking and minimum bayes risk decoding](https://arxiv.org/abs/2601.02295) <br> Ma, C., Lu, K., Yang, G., Liu, J., Xu, S., Byrne, B., . . . Markham, A. (2026) | [Paper](https://arxiv.org/abs/2601.02295) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **Stage-Aware VLA-Corrector (Song et al.)** <br> [VLA-Corrector: Stage-aware observable state understanding for prompt-based closed-loop recovery of vision-language-action policies](https://arxiv.org/abs/2609.06508) <br> Song, C., Qian, B., Feng, Y., Song, Z. (2026) | [Paper](https://arxiv.org/abs/2609.06508) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **FLARE** <br> FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | Paper URL not provided in survey |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |

### Recovery Coordination

*Survey Section 4.2.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **Sentinel-VLA** <br> [Sentinel-VLA: A metacognitive VLA model with active status monitoring for dynamic reasoning and error recovery](https://arxiv.org/abs/2605.01191) <br> Li, W., Su, X., Niu, D., Cao, Y., Xu, H., Qu, Z., . . . Xu, C. (2026) | [Paper](https://arxiv.org/abs/2605.01191) |
| **TCoT** <br> TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | Paper URL not provided in survey |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **CycleVLA** <br> [CycleVLA: Proactive self-correcting vision-language-action models via subtask backtracking and minimum bayes risk decoding](https://arxiv.org/abs/2601.02295) <br> Ma, C., Lu, K., Yang, G., Liu, J., Xu, S., Byrne, B., . . . Markham, A. (2026) | [Paper](https://arxiv.org/abs/2601.02295) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| **SocialVLA** <br> [SocialVLA: A social perception gateway for human-reaction-based failure detection and recovery in VLA manipulation](https://arxiv.org/abs/2610.02360) <br> Konstantinova, S., Cabrera, M.A., Lykov, A., Tsetserukou, D. (2026) | [Paper](https://arxiv.org/abs/2610.02360) |

### Recovery Methods

*Survey Section 4.3.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **FLARE** <br> FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | Paper URL not provided in survey |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| **Sentinel-VLA** <br> [Sentinel-VLA: A metacognitive VLA model with active status monitoring for dynamic reasoning and error recovery](https://arxiv.org/abs/2605.01191) <br> Li, W., Su, X., Niu, D., Cao, Y., Xu, H., Qu, Z., . . . Xu, C. (2026) | [Paper](https://arxiv.org/abs/2605.01191) |
| **RePO-VLA** <br> [RePO-VLA: Recovery-driven policy optimization for vision-language-action models](https://arxiv.org/abs/2605.09410) <br> Liufu, W., Guo, X., Chen, R., Liu, J., Zhang, K., Liang, X., . . . others (2026) | [Paper](https://arxiv.org/abs/2605.09410) |
| **RedFlow** <br> [RedFlow: Redirect failure into action-level corrections for flow-matching VLA policy](https://arxiv.org/abs/2607.27782) <br> Yan, Z., Li, J., Zhu, F., Wang, Z., Shou, Q., Miao, Y., . . . Guo, S. (2026) | [Paper](https://arxiv.org/abs/2607.27782) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **CycleVLA** <br> [CycleVLA: Proactive self-correcting vision-language-action models via subtask backtracking and minimum bayes risk decoding](https://arxiv.org/abs/2601.02295) <br> Ma, C., Lu, K., Yang, G., Liu, J., Xu, S., Byrne, B., . . . Markham, A. (2026) | [Paper](https://arxiv.org/abs/2601.02295) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **Back to the Familiar Future** <br> [Back to the familiar future: Failure recovery for VLA policies via pre-imagined milestone selection](https://arxiv.org/abs/2606.09258) <br> Shin, S., Kim, J., Park, H., Kim, H., Lee, H., Kim, H.-S., Zhang, B.-T. (2026) | [Paper](https://arxiv.org/abs/2606.09258) |
| **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| **TCoT** <br> TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | Paper URL not provided in survey |
| **VINE** <br> [Hierarchical vision language action model using success and failure demonstrations](https://arxiv.org/abs/2512.03913) <br> Park, J., Yoon, J., Jeon, B., Park, J., Shin, J., Cho, N., . . . Choi, S. (2025) | [Paper](https://arxiv.org/abs/2512.03913) |
| **ForkCast** <br> [ForkCast: predictive recovery for vision-language-action policies via counterfactual futures](https://arxiv.org/abs/2610.18650) <br> Wen, C., Zeng, H., Ding, H., Kang, J., Duan, A., Zhou, D., . . . Zuo, X. (2026) | [Paper](https://arxiv.org/abs/2610.18650) |
| **Pre-VLA** <br> [Pre-VLA: Preemptive runtime verification for reliable vision-language-action and world-model rollouts](https://arxiv.org/abs/2605.22446) <br> Sun, Z., Guo, Y., Sun, H., Wang, L., Lu, W., Ji, J., . . . Meng, Z. (2026) | [Paper](https://arxiv.org/abs/2605.22446) |
| **ProbeAct** <br> [ProbeAct: Probe-guided training-free failure recovery in vision-language-action models](https://arxiv.org/abs/2606.09740) <br> Zhang, F., Park, S., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09740) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |

### Recovery Mechanisms

*Survey Section 4.4.*

Action correction and steering; retrying and backtracking; replanning; observation correction; state restoration.

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |
| **ProbeAct** <br> [ProbeAct: Probe-guided training-free failure recovery in vision-language-action models](https://arxiv.org/abs/2606.09740) <br> Zhang, F., Park, S., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09740) |
| **CycleVLA** <br> [CycleVLA: Proactive self-correcting vision-language-action models via subtask backtracking and minimum bayes risk decoding](https://arxiv.org/abs/2601.02295) <br> Ma, C., Lu, K., Yang, G., Liu, J., Xu, S., Byrne, B., . . . Markham, A. (2026) | [Paper](https://arxiv.org/abs/2601.02295) |
| **TCoT** <br> TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | Paper URL not provided in survey |
| **VINE** <br> [Hierarchical vision language action model using success and failure demonstrations](https://arxiv.org/abs/2512.03913) <br> Park, J., Yoon, J., Jeon, B., Park, J., Shin, J., Cho, N., . . . Choi, S. (2025) | [Paper](https://arxiv.org/abs/2512.03913) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **ForkCast** <br> [ForkCast: predictive recovery for vision-language-action policies via counterfactual futures](https://arxiv.org/abs/2610.18650) <br> Wen, C., Zeng, H., Ding, H., Kang, J., Duan, A., Zhou, D., . . . Zuo, X. (2026) | [Paper](https://arxiv.org/abs/2610.18650) |
| **ActFovea** <br> [ActFovea: Runtime safeguarding for VLA policies via spatiotemporal visual-action consistency](https://arxiv.org/abs/2607.29169) <br> Yu, W., Wang, T., Li, F., Li, X., Li, J., Zhu, L. (2026) | [Paper](https://arxiv.org/abs/2607.29169) |
| **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| **FLARE** <br> FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | Paper URL not provided in survey |

### Recovery Targets

*Survey Section 4.5.*

Robot-state correction and restoration of the environment.

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **TCoT** <br> TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | Paper URL not provided in survey |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FLARE** <br> FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | Paper URL not provided in survey |
| **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |

## Evaluation

*Survey Section 5.*

### Datasets and Benchmarks

*Survey Section 5.1.*

Failure-handling datasets and benchmarks, followed by failure characterization and robustness benchmarks, as discussed in Section 5.1.

[Back to Top](#quick-links)

| Dataset / Benchmark | Group | Title & Authors | Links |
|:--|:--|:--|:--|
| SAFE dataset | Failure-handling | [![GitHub stars](https://img.shields.io/github/stars/vla-safe/SAFE?style=social)](https://github.com/vla-safe/SAFE) <br> **SAFE** <br> SAFE: Multitask failure detection for vision-language-action models <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/vla-safe/SAFE) |
| FailureSpot dataset | Failure-handling | **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| RoboFAC | Failure-handling | [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| ViFailback | Failure-handling | [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| VLA-FixBench | Failure-handling | **VLA-FixBench** <br> Can VLMs diagnose and recover from VLA manipulation faults? <br> Yan, B., Xiao, J., Liu, K., Zhang, J., Zhang, Z., Jia, Q., . . . others (2026) | Paper URL not provided in survey <br> [Project](https://bowen-yan-research.github.io/papers/vla-fault-recovery/) |
| FailSafe dataset | Failure-handling | **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| SC-VLA dataset | Failure-handling | **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| EC-Gen | Failure-handling | **Sentinel-VLA** <br> [Sentinel-VLA: A metacognitive VLA model with active status monitoring for dynamic reasoning and error recovery](https://arxiv.org/abs/2605.01191) <br> Li, W., Su, X., Niu, D., Cao, Y., Xu, H., Qu, Z., . . . Xu, C. (2026) | [Paper](https://arxiv.org/abs/2605.01191) |
| LIBERO-RECOVER | Failure-handling | **LIBERO-RECOVER** <br> [LIBERO-RECOVER: Beyond task success towards failure recovery in robotic manipulation models](https://arxiv.org/abs/2609.05178) <br> Liu, L., Bao, Z., Zhang, L., Song, Z., Yang, W., Zhuang, Y., . . . Lu, H. (2026) | [Paper](https://arxiv.org/abs/2609.05178) |
| FSR-Bench | Failure-handling | **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| FRBench | Failure-handling | **RePO-VLA** <br> [RePO-VLA: Recovery-driven policy optimization for vision-language-action models](https://arxiv.org/abs/2605.09410) <br> Liufu, W., Guo, X., Chen, R., Liu, J., Zhang, K., Liang, X., . . . others (2026) | [Paper](https://arxiv.org/abs/2605.09410) |
| Perturbed LIBERO-Long | Failure-handling | **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| LangSwitch | Failure-handling | **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| SO-101 | Failure-handling | **SO-101** <br> [Benchmarking vision-language-action models on SO-101: Failure and recovery analysis](https://arxiv.org/abs/2606.08881) <br> Yu, Y., & Qiu, X. (2026) | [Paper](https://arxiv.org/abs/2606.08881) |
| LIBERO-Plus | Failure characterization and robustness | [![GitHub stars](https://img.shields.io/github/stars/sylvestf/LIBERO-plus?style=social)](https://github.com/sylvestf/LIBERO-plus) <br> **LIBERO-Plus** <br> LIBERO-Plus: A progressive robustness benchmark for visual-language-action models <br> Fei, S., Wang, S., Shi, J., Dai, Z., Cai, J., Qian, P., . . . others (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/sylvestf/LIBERO-plus) |
| LIBERO-PRO | Failure characterization and robustness | [![GitHub stars](https://img.shields.io/github/stars/Zxy-MLlab/LIBERO-PRO?style=social)](https://github.com/Zxy-MLlab/LIBERO-PRO) <br> **LIBERO-PRO** <br> [LIBERO-PRO: Towards robust and fair evaluation of vision-language-action models beyond memorization](https://arxiv.org/abs/2510.03827) <br> Zhou, X., Xu, Y., Tie, G., Chen, Y., Zhang, G., Chu, D., . . . Sun, L. (2025) | [Paper](https://arxiv.org/abs/2510.03827) <br> [GitHub](https://github.com/Zxy-MLlab/LIBERO-PRO) |
| LIBERO-RIG | Failure characterization and robustness | **LIBERO-RIG** <br> [LIBERO-RIG: A hardware-setup robustness benchmark for vision-language-action models](https://arxiv.org/abs/2610.18843) <br> Cui, A.Y., Wang, H., Wang, X., Li, B., Zhang, L., Tang, Z., . . . Tancik, M. (2026) | [Paper](https://arxiv.org/abs/2610.18843) |
| LangGap | Failure characterization and robustness | **LangGap** <br> [LangGap: Diagnosing and closing the language gap in vision-language-action models](https://arxiv.org/abs/2603.00592) <br> Hou, Y., & Zhao, L. (2026) | [Paper](https://arxiv.org/abs/2603.00592) |
| LIBERO-CF | Failure characterization and robustness | **LIBERO-CF** <br> [When vision overrides language: Evaluating and mitigating counterfactual failures in VLAs](https://arxiv.org/abs/2602.17659) <br> Fang, Y., Feng, Y., Jing, D., Liu, J., Yang, Y., Wei, Z., . . . Ding, M. (2026) | [Paper](https://arxiv.org/abs/2602.17659) |
| ICBench | Failure characterization and robustness | **ICBench** <br> Restoring linguistic grounding in VLA models via train-free attention recalibration <br> Zhang, N., Zhu, B., Zhou, S., Chen, J. (2026) | Paper URL not provided in survey |
| ConflictVLA-Bench | Failure characterization and robustness | **ConflictVLA-Bench** <br> [ConflictVLA-Bench: Benchmarking behavioral responses of vision-language-action models to premise conflicts](https://arxiv.org/abs/2609.31792) <br> Hou, L., Wu, Y., Chang, Y. (2026) | [Paper](https://arxiv.org/abs/2609.31792) |
| IVA dataset | Failure characterization and robustness | **IVA** <br> Do what? teaching vision-language-action models to reject the impossible <br> Hsieh, W.-H., Hsieh, E., Niu, D., Darrell, T., Herzig, R., Chan, D.M. (2025) | Paper URL not provided in survey |

**Additional studies discussed in this section**

| Title & Authors | Links |
|:--|:--|
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |
| **SAFECAST** <br> [SAFECAST: Robust failure detection for VLA policies with contrast-set training and calibration](https://arxiv.org/abs/2608.04246) <br> Rajaprakash, H., Prajapati, A., Xue, R., Anwar, A., Thomason, J. (2026) | [Paper](https://arxiv.org/abs/2608.04246) |
| [![GitHub stars](https://img.shields.io/github/stars/ulaskarli/insight-vla-help-triggers?style=social)](https://github.com/ulaskarli/insight-vla-help-triggers) <br> **INSIGHT** <br> INSIGHT: Inference-time sequence introspection for generating help triggers in vision-language-action models <br> Karli, U.B., Shangguan, Z., FItzgerald, T. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/ulaskarli/insight-vla-help-triggers) <br> [Project](https://ulaskarli.github.io/insight-vla.github.io/) |
| **RepairVLA** <br> [RepairVLA: Enhancing vision-language-action models with failure repair mechanisms](https://openreview.net/pdf?id=fkGy5Cr1qB) <br> Anonymous (2026) | [Paper](https://openreview.net/pdf?id=fkGy5Cr1qB) |

### Metrics

*Survey Section 5.2.*

Studies cited in the discussion of detection, diagnosis, recovery, and robustness metrics.

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| [![GitHub stars](https://img.shields.io/github/stars/vla-safe/SAFE?style=social)](https://github.com/vla-safe/SAFE) <br> **SAFE** <br> SAFE: Multitask failure detection for vision-language-action models <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| [![GitHub stars](https://img.shields.io/github/stars/ulaskarli/insight-vla-help-triggers?style=social)](https://github.com/ulaskarli/insight-vla-help-triggers) <br> **INSIGHT** <br> INSIGHT: Inference-time sequence introspection for generating help triggers in vision-language-action models <br> Karli, U.B., Shangguan, Z., FItzgerald, T. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/ulaskarli/insight-vla-help-triggers) <br> [Project](https://ulaskarli.github.io/insight-vla.github.io/) |
| **VLA-FAIL** <br> [VLA-FAIL: Efficient task failure detection for finetuned vision-language-action models](https://arxiv.org/abs/2606.21386) <br> Seligmann, F., Gospodinov, E., Dincer, E.U., Neumann, G. (2026) | [Paper](https://arxiv.org/abs/2606.21386) |
| [![GitHub stars](https://img.shields.io/github/stars/agiachris/sentinel?style=social)](https://github.com/agiachris/sentinel) <br> **Sentinel** <br> [Unpacking failure modes of generative policies: Runtime monitoring of consistency and progress](https://arxiv.org/abs/2410.04640) <br> Agia, C., Sinha, R., Yang, J., Cao, Z.-a., Antonova, R., Pavone, M., Bohg, J. (2024) | [Paper](https://arxiv.org/abs/2410.04640) <br> [GitHub](https://github.com/agiachris/sentinel) <br> [Project](https://sites.google.com/stanford.edu/sentinel/home) |
| [![GitHub stars](https://img.shields.io/github/stars/learnsyslab/fiper?style=social)](https://github.com/learnsyslab/fiper) <br> **FIPER** <br> Failure prediction at runtime for generative robot policies <br> Römer, R., Kobras, A., Worbis, L., Schoellig, A. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/learnsyslab/fiper) <br> [Project](https://tum-lsy.github.io/fiper_website/) |
| **FAIL-Detect** <br> [Can we detect failures without failure data? uncertainty-aware runtime failure detection for imitation learning policies](https://arxiv.org/abs/2503.08558) <br> Xu, C., Nguyen, T.K., Dixon, E., Rodriguez, C., Miller, P., Lee, R., . . . Itkina, M. (2025) | [Paper](https://arxiv.org/abs/2503.08558) |
| **Tri-Info** <br> [Tri-Info: Generalizable, interpretable failure prediction for VLA models via information theory](https://arxiv.org/abs/2606.19998) <br> Yang, J., Zhang, Y., Yuan, W., Wan, H., Zhang, J., Hu, Z., Yang, Y. (2026) | [Paper](https://arxiv.org/abs/2606.19998) |
| **SAVE** <br> [Uncertainty quantification for flow-based vision-language-action models](https://arxiv.org/abs/2606.18043) <br> Römer, R., Seeliger, M., Liu, S., Sturgis, B., Bagatella, M., Marta, D., . . . Schoellig, A.P. (2026) | [Paper](https://arxiv.org/abs/2606.18043) |
| **PFD** <br> [Perturbation-based uncertainty for failure detection in vision-language-action models](https://arxiv.org/abs/2606.20754) <br> Lee, Y., & Har, D. (2026) | [Paper](https://arxiv.org/abs/2606.20754) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |
| **SAFECAST** <br> [SAFECAST: Robust failure detection for VLA policies with contrast-set training and calibration](https://arxiv.org/abs/2608.04246) <br> Rajaprakash, H., Prajapati, A., Xue, R., Anwar, A., Thomason, J. (2026) | [Paper](https://arxiv.org/abs/2608.04246) |
| Interpretable signals for vision-language-action model failure <br> Yang, T., & Mokalla, A. (2026) | Paper URL not provided in survey |
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **VLA-FixBench** <br> Can VLMs diagnose and recover from VLA manipulation faults? <br> Yan, B., Xiao, J., Liu, K., Zhang, J., Zhang, Z., Jia, Q., . . . others (2026) | Paper URL not provided in survey <br> [Project](https://bowen-yan-research.github.io/papers/vla-fault-recovery/) |
| [![GitHub stars](https://img.shields.io/github/stars/mint-sjtu/robofac?style=social)](https://github.com/mint-sjtu/robofac) <br> **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| [![GitHub stars](https://img.shields.io/github/stars/NVlabs/AHA?style=social)](https://github.com/NVlabs/AHA) <br> **AHA** <br> [AHA: A vision-language-model for detecting and reasoning over failures in robotic manipulation](https://arxiv.org/abs/2410.00371) <br> Duan, J., Pumacay, W., Kumar, N., Wang, Y.R., Tian, S., Yuan, W., . . . Guo, Y. (2024) | [Paper](https://arxiv.org/abs/2410.00371) <br> [GitHub](https://github.com/NVlabs/AHA) <br> [Project](https://aha-iclr.github.io/) |
| **ARMOR** <br> Self-refining vision language model for robotic failure detection and reasoning <br> Qi, C., Wang, X., Yong, S., Sheng, S., Mao, H., Nambi, M., . . . others (2026) | Paper URL not provided in survey <br> [Project](https://sites.google.com/utexas.edu/armor) |
| **RePO-VLA** <br> [RePO-VLA: Recovery-driven policy optimization for vision-language-action models](https://arxiv.org/abs/2605.09410) <br> Liufu, W., Guo, X., Chen, R., Liu, J., Zhang, K., Liang, X., . . . others (2026) | [Paper](https://arxiv.org/abs/2605.09410) |
| **LIBERO-RECOVER** <br> [LIBERO-RECOVER: Beyond task success towards failure recovery in robotic manipulation models](https://arxiv.org/abs/2609.05178) <br> Liu, L., Bao, Z., Zhang, L., Song, Z., Yang, W., Zhuang, Y., . . . Lu, H. (2026) | [Paper](https://arxiv.org/abs/2609.05178) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| **SO-101** <br> [Benchmarking vision-language-action models on SO-101: Failure and recovery analysis](https://arxiv.org/abs/2606.08881) <br> Yu, Y., & Qiu, X. (2026) | [Paper](https://arxiv.org/abs/2606.08881) |
| **LIBERO-RIG** <br> [LIBERO-RIG: A hardware-setup robustness benchmark for vision-language-action models](https://arxiv.org/abs/2610.18843) <br> Cui, A.Y., Wang, H., Wang, X., Li, B., Zhang, L., Tang, Z., . . . Tancik, M. (2026) | [Paper](https://arxiv.org/abs/2610.18843) |
| [![GitHub stars](https://img.shields.io/github/stars/sylvestf/LIBERO-plus?style=social)](https://github.com/sylvestf/LIBERO-plus) <br> **LIBERO-Plus** <br> LIBERO-Plus: A progressive robustness benchmark for visual-language-action models <br> Fei, S., Wang, S., Shi, J., Dai, Z., Cai, J., Qian, P., . . . others (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/sylvestf/LIBERO-plus) |
| [![GitHub stars](https://img.shields.io/github/stars/Zxy-MLlab/LIBERO-PRO?style=social)](https://github.com/Zxy-MLlab/LIBERO-PRO) <br> **LIBERO-PRO** <br> [LIBERO-PRO: Towards robust and fair evaluation of vision-language-action models beyond memorization](https://arxiv.org/abs/2510.03827) <br> Zhou, X., Xu, Y., Tie, G., Chen, Y., Zhang, G., Chu, D., . . . Sun, L. (2025) | [Paper](https://arxiv.org/abs/2510.03827) <br> [GitHub](https://github.com/Zxy-MLlab/LIBERO-PRO) |
| **LangGap** <br> [LangGap: Diagnosing and closing the language gap in vision-language-action models](https://arxiv.org/abs/2603.00592) <br> Hou, Y., & Zhao, L. (2026) | [Paper](https://arxiv.org/abs/2603.00592) |
| **LIBERO-CF** <br> [When vision overrides language: Evaluating and mitigating counterfactual failures in VLAs](https://arxiv.org/abs/2602.17659) <br> Fang, Y., Feng, Y., Jing, D., Liu, J., Yang, Y., Wei, Z., . . . Ding, M. (2026) | [Paper](https://arxiv.org/abs/2602.17659) |
| **ICBench** <br> Restoring linguistic grounding in VLA models via train-free attention recalibration <br> Zhang, N., Zhu, B., Zhou, S., Chen, J. (2026) | Paper URL not provided in survey |

### Fragmented Evaluation and Limited Comparability

*Survey Section 5.3.*

The survey synthesizes evaluation limitations here without introducing a separate paper list.

## Future Directions

*Survey Section 6.*

### Failure-Aware Training and Continual Learning

*Survey Section 6.1.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **Sentinel-VLA** <br> [Sentinel-VLA: A metacognitive VLA model with active status monitoring for dynamic reasoning and error recovery](https://arxiv.org/abs/2605.01191) <br> Li, W., Su, X., Niu, D., Cao, Y., Xu, H., Qu, Z., . . . Xu, C. (2026) | [Paper](https://arxiv.org/abs/2605.01191) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| **FLARE** <br> FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | Paper URL not provided in survey |

### Sim-to-Real Transfer of Failure Handling

*Survey Section 6.2.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| [![GitHub stars](https://img.shields.io/github/stars/sylvestf/LIBERO-plus?style=social)](https://github.com/sylvestf/LIBERO-plus) <br> **LIBERO-Plus** <br> LIBERO-Plus: A progressive robustness benchmark for visual-language-action models <br> Fei, S., Wang, S., Shi, J., Dai, Z., Cai, J., Qian, P., . . . others (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/sylvestf/LIBERO-plus) |
| [![GitHub stars](https://img.shields.io/github/stars/vla-safe/SAFE?style=social)](https://github.com/vla-safe/SAFE) <br> **SAFE** <br> SAFE: Multitask failure detection for vision-language-action models <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **LIBERO-RECOVER** <br> [LIBERO-RECOVER: Beyond task success towards failure recovery in robotic manipulation models](https://arxiv.org/abs/2609.05178) <br> Liu, L., Bao, Z., Zhang, L., Song, Z., Yang, W., Zhuang, Y., . . . Lu, H. (2026) | [Paper](https://arxiv.org/abs/2609.05178) |
| **RePO-VLA** <br> [RePO-VLA: Recovery-driven policy optimization for vision-language-action models](https://arxiv.org/abs/2605.09410) <br> Liufu, W., Guo, X., Chen, R., Liu, J., Zhang, K., Liang, X., . . . others (2026) | [Paper](https://arxiv.org/abs/2605.09410) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| [![GitHub stars](https://img.shields.io/github/stars/x1nyuzhou/ViFailback?style=social)](https://github.com/x1nyuzhou/ViFailback) <br> **ViFailback** <br> Diagnose, correct, and learn from manipulation failures via visual symbols <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | Paper URL not provided in survey <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **ProbeAct** <br> [ProbeAct: Probe-guided training-free failure recovery in vision-language-action models](https://arxiv.org/abs/2606.09740) <br> Zhang, F., Park, S., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09740) |

### Failure Handling in Human-Robot Interaction

*Survey Section 6.3.*

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **SocialVLA** <br> [SocialVLA: A social perception gateway for human-reaction-based failure detection and recovery in VLA manipulation](https://arxiv.org/abs/2610.02360) <br> Konstantinova, S., Cabrera, M.A., Lykov, A., Tsetserukou, D. (2026) | [Paper](https://arxiv.org/abs/2610.02360) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |

### Failure Handling Across Robot Fleets

*Survey Section 6.4.*

Open research direction; no specific papers are cited in this subsection.

### Standardized Evaluation for End-to-End Failure-Handling

*Survey Section 6.5.*

Open research direction; no specific papers are cited in this subsection.

## Conclusion

*Survey Section 7.*

The survey synthesizes detection, diagnosis, recovery and evaluation; no additional papers are introduced.

## References and maintenance

The [full reference index](REFERENCES.md) contains 108 unique bibliography entries. The [paper dictionary](data/papers.json) stores one record per paper, and the [section map](data/sections.json) assigns papers to one or more survey categories.

See [CONTRIBUTING.md](CONTRIBUTING.md) for adding papers and rebuilding the tables.

## License

The original repository code and curation are provided under the [MIT License](LICENSE). The survey manuscript, taxonomy figure, linked publications, datasets, and third-party code retain their respective rights and licenses; they are not relicensed by this repository.

Layout inspired by [Awesome-VLA-Safety](https://github.com/LiQiiiii/Awesome-VLA-Safety).
