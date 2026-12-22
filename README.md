<div align="center">

<h1>Towards Reliable Vision–Language–Action Models: A Survey of Failure Detection, Diagnosis, and Recovery</h1>
<h4>A curated collection of research on failure handling in VLA-controlled robotic systems</h4>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)](#contributing)

</div>

This repository accompanies our survey:

> **Towards Reliable Vision–Language–Action Models: A Survey of Failure Detection, Diagnosis, and Recovery** \
> Chinthani Sugandhika<sup>1,2</sup>, Yagueli Valenzuela Martinez<sup>1,2,3</sup>, Chen Li<sup>1,2</sup>, Eric Peh<sup>1,2</sup>, Hong Yang<sup>1,2</sup>, Basura Fernando<sup>1,2,4</sup> \
> <sup>1</sup>Institute of Advanced Intelligence and Computing, Agency for Science and Technology Research, Singapore. \
> <sup>2</sup>Centre for Frontier AI Research, Agency for Science and Technology Research, Singapore. \
> <sup>3</sup>College of Engineering, Drexel University, United States. \
> <sup>4</sup>College of Computing and Data Science, Nanyang Technological University, Singapore.
>
> **Author emails (in author order):** [Chinthani_Sugandhika@a-star.edu.sg](mailto:Chinthani_Sugandhika@a-star.edu.sg), [ymv23@drexel.edu](mailto:ymv23@drexel.edu), [Li_Chen@a-star.edu.sg](mailto:Li_Chen@a-star.edu.sg) <br>
> [Eric_Peh@a-star.edu.sg](mailto:Eric_Peh@a-star.edu.sg), [Yang_Hong@a-star.edu.sg](mailto:Yang_Hong@a-star.edu.sg), [fernando_basura@a-star.edu.sg](mailto:fernando_basura@a-star.edu.sg)

## Overview

Vision-language-action (VLA) models connect visual perception and language understanding with robot action generation. This survey examines failure handling through three complementary capabilities: **failure detection**, **failure diagnosis**, and **failure recovery**. The repository also includes datasets and benchmarks for evaluating VLA failures.

<p align="center">
  <img src="assets/vla_roadmap.png" alt="Development of representative VLA models and failure-handling methods" width="100%" /><br />
  <strong>Development of representative VLA models and failure-handling methods.</strong>
</p>

<p align="center">
  <img src="assets/taxonomy.png" alt="Taxonomy of VLA failure handling: detection, diagnosis, and recovery" width="100%" /><br />
  <strong>Taxonomy of VLA failure handling.</strong>
</p>

> If you find this resource useful, please consider starring the repository. Suggestions, corrections, and new papers are welcome through [pull requests](#contributing).

**How to read the tables:** Papers are organized by the main taxonomy categories and may appear in more than one category. Paper links lead to arXiv or official publication pages; code and project links are included where available.

## Quick Links

- [Failure Detection](#failure-detection)
  - [Failure Evidence Sources](#failure-evidence-sources)
  - [Failure Evidence Acquisition](#failure-evidence-acquisition)
  - [Detection Methods](#detection-methods)
  - [Detection Timing](#detection-timing)
- [Failure Diagnosis](#failure-diagnosis)
  - [Diagnostic Types](#diagnostic-types)
  - [Failure Localization](#failure-localization)
  - [Diagnostic Methods](#diagnostic-methods)
- [Failure Recovery](#failure-recovery)
  - [Corrective Guidance](#corrective-guidance)
  - [Recovery Coordination](#recovery-coordination)
  - [Recovery Methods](#recovery-methods)
- [Evaluation](#evaluation)
  - [Datasets and Benchmarks](#datasets-and-benchmarks)
- [Contributing](#contributing)
- [License](#license)

## Failure Detection

Has task execution failed, is it failing, or is it likely to fail?

### Failure Evidence Sources

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **SAFE** <br> [SAFE: Multitask failure detection for vision-language-action models](https://arxiv.org/abs/2506.09937) <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | [Paper](https://arxiv.org/abs/2506.09937) <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **TDQC** <br> [Temporal difference calibration in sequential tasks: Application to vision-language-action models](https://arxiv.org/abs/2604.20472) <br> Francis-Meretzki, S., Mutti, M., Romano, Y., Tamar, A. (2026) | [Paper](https://arxiv.org/abs/2604.20472) |
| **SAFECAST** <br> [SAFECAST: Robust failure detection for VLA policies with contrast-set training and calibration](https://arxiv.org/abs/2608.04246) <br> Rajaprakash, H., Prajapati, A., Xue, R., Anwar, A., Thomason, J. (2026) | [Paper](https://arxiv.org/abs/2608.04246) |
| **VLA-FAIL** <br> [VLA-FAIL: Efficient task failure detection for finetuned vision-language-action models](https://arxiv.org/abs/2606.21386) <br> Seligmann, F., Gospodinov, E., Dincer, E.U., Neumann, G. (2026) | [Paper](https://arxiv.org/abs/2606.21386) |
| **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |
| **VLAConf** <br> [VLAConf: Calibrated task-success confidence for vision-language-action models](https://arxiv.org/abs/2605.29605) <br> Huang, D., Gu, A., Zhang, C., Zou, B., Dong, W., Cen, Z., . . . Zhang, H. (2026) | [Paper](https://arxiv.org/abs/2605.29605) |
| **INSIGHT** <br> [INSIGHT: Inference-time sequence introspection for generating help triggers in vision-language-action models](https://arxiv.org/abs/2510.01389) <br> Karli, U.B., Shangguan, Z., FItzgerald, T. (2026) | [Paper](https://arxiv.org/abs/2510.01389) <br> [GitHub](https://github.com/ulaskarli/insight-vla-help-triggers) <br> [Project](https://ulaskarli.github.io/insight-vla.github.io/) |
| **Tri-Info** <br> [Tri-Info: Generalizable, interpretable failure prediction for VLA models via information theory](https://arxiv.org/abs/2606.19998) <br> Yang, J., Zhang, Y., Yuan, W., Wan, H., Zhang, J., Hu, Z., Yang, Y. (2026) | [Paper](https://arxiv.org/abs/2606.19998) |
| [Interpretable signals for vision-language-action model failure](https://openreview.net/forum?id=ZVY1lSGcnZ) <br> Yang, T., & Mokalla, A. (2026) | [Paper](https://openreview.net/forum?id=ZVY1lSGcnZ) <br> [Poster](https://mechinterpworkshop.com/poster-pdfs/631.pdf) |
| **ProbeAct** <br> [ProbeAct: Probe-guided training-free failure recovery in vision-language-action models](https://arxiv.org/abs/2606.09740) <br> Zhang, F., Park, S., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09740) |
| **KNOWS** <br> [Your model already knows: Attention-guided safety filter for vision-language-action models](https://arxiv.org/abs/2606.09749) <br> Park, S., Zhang, F., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09749) |
| [The geometry of flow-matching uncertainty: A cost-free uncertainty proxy and its application in flow-based VLA failure detection](https://arxiv.org/abs/2607.27933) <br> Rao, Z., Zhao, Y., Guo, W., Fei, B., Guo, Y., Xiong, H. (2026) | [Paper](https://arxiv.org/abs/2607.27933) |
| **FIPER** <br> [Failure prediction at runtime for generative robot policies](https://arxiv.org/abs/2510.09459) <br> Römer, R., Kobras, A., Worbis, L., Schoellig, A. (2026) | [Paper](https://arxiv.org/abs/2510.09459) <br> [GitHub](https://github.com/learnsyslab/fiper) <br> [Project](https://tum-lsy.github.io/fiper_website/) |
| **ActProbe** <br> [ActProbe: Action-space probe for early failure detection of generative robot policies](https://arxiv.org/abs/2606.08508) <br> Huang, B., Li, X., Wang, X., Mi, L., Hao, Z., Wang, W., . . . Cao, T. (2026) | [Paper](https://arxiv.org/abs/2606.08508) |
| **Sentinel** <br> [Unpacking failure modes of generative policies: Runtime monitoring of consistency and progress](https://arxiv.org/abs/2410.04640) <br> Agia, C., Sinha, R., Yang, J., Cao, Z.-a., Antonova, R., Pavone, M., Bohg, J. (2024) | [Paper](https://arxiv.org/abs/2410.04640) <br> [GitHub](https://github.com/agiachris/sentinel) <br> [Project](https://sites.google.com/stanford.edu/sentinel/home) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **TCoT** <br> [TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model](https://doi.org/10.1609/aaai.v40i8.37577) <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | [Paper](https://doi.org/10.1609/aaai.v40i8.37577) |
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

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **SAFE** <br> [SAFE: Multitask failure detection for vision-language-action models](https://arxiv.org/abs/2506.09937) <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | [Paper](https://arxiv.org/abs/2506.09937) <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |
| **SAFECAST** <br> [SAFECAST: Robust failure detection for VLA policies with contrast-set training and calibration](https://arxiv.org/abs/2608.04246) <br> Rajaprakash, H., Prajapati, A., Xue, R., Anwar, A., Thomason, J. (2026) | [Paper](https://arxiv.org/abs/2608.04246) |
| **VLAConf** <br> [VLAConf: Calibrated task-success confidence for vision-language-action models](https://arxiv.org/abs/2605.29605) <br> Huang, D., Gu, A., Zhang, C., Zou, B., Dong, W., Cen, Z., . . . Zhang, H. (2026) | [Paper](https://arxiv.org/abs/2605.29605) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| [Early warning signals for OpenVLA failure under visual distribution shift](https://arxiv.org/abs/2606.29699) <br> Mahato, D.T., & Ren, R. (2026) | [Paper](https://arxiv.org/abs/2606.29699) |
| **Tri-Info** <br> [Tri-Info: Generalizable, interpretable failure prediction for VLA models via information theory](https://arxiv.org/abs/2606.19998) <br> Yang, J., Zhang, Y., Yuan, W., Wan, H., Zhang, J., Hu, Z., Yang, Y. (2026) | [Paper](https://arxiv.org/abs/2606.19998) |
| **INSIGHT** <br> [INSIGHT: Inference-time sequence introspection for generating help triggers in vision-language-action models](https://arxiv.org/abs/2510.01389) <br> Karli, U.B., Shangguan, Z., FItzgerald, T. (2026) | [Paper](https://arxiv.org/abs/2510.01389) <br> [GitHub](https://github.com/ulaskarli/insight-vla-help-triggers) <br> [Project](https://ulaskarli.github.io/insight-vla.github.io/) |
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

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **SAFE** <br> [SAFE: Multitask failure detection for vision-language-action models](https://arxiv.org/abs/2506.09937) <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | [Paper](https://arxiv.org/abs/2506.09937) <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| **SAFECAST** <br> [SAFECAST: Robust failure detection for VLA policies with contrast-set training and calibration](https://arxiv.org/abs/2608.04246) <br> Rajaprakash, H., Prajapati, A., Xue, R., Anwar, A., Thomason, J. (2026) | [Paper](https://arxiv.org/abs/2608.04246) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |
| **ActProbe** <br> [ActProbe: Action-space probe for early failure detection of generative robot policies](https://arxiv.org/abs/2606.08508) <br> Huang, B., Li, X., Wang, X., Mi, L., Hao, Z., Wang, W., . . . Cao, T. (2026) | [Paper](https://arxiv.org/abs/2606.08508) |
| **INSIGHT** <br> [INSIGHT: Inference-time sequence introspection for generating help triggers in vision-language-action models](https://arxiv.org/abs/2510.01389) <br> Karli, U.B., Shangguan, Z., FItzgerald, T. (2026) | [Paper](https://arxiv.org/abs/2510.01389) <br> [GitHub](https://github.com/ulaskarli/insight-vla-help-triggers) <br> [Project](https://ulaskarli.github.io/insight-vla.github.io/) |
| [Interpretable signals for vision-language-action model failure](https://openreview.net/forum?id=ZVY1lSGcnZ) <br> Yang, T., & Mokalla, A. (2026) | [Paper](https://openreview.net/forum?id=ZVY1lSGcnZ) <br> [Poster](https://mechinterpworkshop.com/poster-pdfs/631.pdf) |
| **VLA-Scope** <br> [VLA-Scope: Shift-aware failure prediction for vision-language-action models](https://arxiv.org/abs/2609.21246) <br> Zhu, K., Liu, D., Liu, L. (2026) | [Paper](https://arxiv.org/abs/2609.21246) |
| [Early warning signals for OpenVLA failure under visual distribution shift](https://arxiv.org/abs/2606.29699) <br> Mahato, D.T., & Ren, R. (2026) | [Paper](https://arxiv.org/abs/2606.29699) |
| **Stage-Aware VLA-Corrector (Song et al.)** <br> [VLA-Corrector: Stage-aware observable state understanding for prompt-based closed-loop recovery of vision-language-action policies](https://arxiv.org/abs/2609.06508) <br> Song, C., Qian, B., Feng, Y., Song, Z. (2026) | [Paper](https://arxiv.org/abs/2609.06508) |
| **VLA-FAIL** <br> [VLA-FAIL: Efficient task failure detection for finetuned vision-language-action models](https://arxiv.org/abs/2606.21386) <br> Seligmann, F., Gospodinov, E., Dincer, E.U., Neumann, G. (2026) | [Paper](https://arxiv.org/abs/2606.21386) |
| **FAIL-Detect** <br> [Can we detect failures without failure data? uncertainty-aware runtime failure detection for imitation learning policies](https://arxiv.org/abs/2503.08558) <br> Xu, C., Nguyen, T.K., Dixon, E., Rodriguez, C., Miller, P., Lee, R., . . . Itkina, M. (2025) | [Paper](https://arxiv.org/abs/2503.08558) |
| **Tri-Info** <br> [Tri-Info: Generalizable, interpretable failure prediction for VLA models via information theory](https://arxiv.org/abs/2606.19998) <br> Yang, J., Zhang, Y., Yuan, W., Wan, H., Zhang, J., Hu, Z., Yang, Y. (2026) | [Paper](https://arxiv.org/abs/2606.19998) |
| **SAVE** <br> [Uncertainty quantification for flow-based vision-language-action models](https://arxiv.org/abs/2606.18043) <br> Römer, R., Seeliger, M., Liu, S., Sturgis, B., Bagatella, M., Marta, D., . . . Schoellig, A.P. (2026) | [Paper](https://arxiv.org/abs/2606.18043) |
| **AHA** <br> [AHA: A vision-language-model for detecting and reasoning over failures in robotic manipulation](https://arxiv.org/abs/2410.00371) <br> Duan, J., Pumacay, W., Kumar, N., Wang, Y.R., Tian, S., Yuan, W., . . . Guo, Y. (2024) | [Paper](https://arxiv.org/abs/2410.00371) <br> [GitHub](https://github.com/NVlabs/AHA) <br> [Project](https://aha-iclr.github.io/) |
| **ARMOR** <br> [Self-refining vision language model for robotic failure detection and reasoning](https://arxiv.org/abs/2602.12405) <br> Qi, C., Wang, X., Yong, S., Sheng, S., Mao, H., Nambi, M., . . . others (2026) | [Paper](https://arxiv.org/abs/2602.12405) <br> [Project](https://sites.google.com/utexas.edu/armor) |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **FLARE** <br> [FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation](https://arxiv.org/abs/2608.26645) <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | [Paper](https://arxiv.org/abs/2608.26645) |
| **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| **ViFailback** <br> [Diagnose, correct, and learn from manipulation failures via visual symbols](https://arxiv.org/abs/2512.02787) <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | [Paper](https://arxiv.org/abs/2512.02787) <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FPC-VLA** <br> [FPC-VLA: A vision-language-action framework with a supervisor for failure prediction and correction](https://arxiv.org/abs/2509.04018) <br> Yang, Y., Duan, Z., Xie, T., Cao, F., Shen, P., Song, P., . . . others (2026) | [Paper](https://arxiv.org/abs/2509.04018) <br> [Project](https://fpcvla.github.io/) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **TCoT** <br> [TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model](https://doi.org/10.1609/aaai.v40i8.37577) <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | [Paper](https://doi.org/10.1609/aaai.v40i8.37577) |
| **IVA** <br> [Do what? teaching vision-language-action models to reject the impossible](https://arxiv.org/abs/2508.16292) <br> Hsieh, W.-H., Hsieh, E., Niu, D., Darrell, T., Herzig, R., Chan, D.M. (2025) | [Paper](https://arxiv.org/abs/2508.16292) |
| **Sentinel-VLA** <br> [Sentinel-VLA: A metacognitive VLA model with active status monitoring for dynamic reasoning and error recovery](https://arxiv.org/abs/2605.01191) <br> Li, W., Su, X., Niu, D., Cao, Y., Xu, H., Qu, Z., . . . Xu, C. (2026) | [Paper](https://arxiv.org/abs/2605.01191) |
| **Foresight** <br> [Foresight: Failure detection for long-horizon robotic manipulation with action-conditioned world model latents](https://arxiv.org/abs/2606.23085) <br> Zhang, H., Lu, Y., Wang, B., Kang, X., Kuo, Y.-L., Cheng, Z., . . . Jenkins, O.C. (2026) | [Paper](https://arxiv.org/abs/2606.23085) |
| **DreamAvoid** <br> [DreamAvoid: Critical-phase test-time dreaming to avoid failures in VLA policies](https://arxiv.org/abs/2605.11750) <br> Fan, X., Lu, Y., Gao, S., Wu, X., Han, R., Li, M., Zhao, H. (2026) | [Paper](https://arxiv.org/abs/2605.11750) |
| **ContactGuard** <br> [ContactGuard: Pre-contact execution monitoring with action-conditioned latent world models](https://arxiv.org/abs/2608.13438) <br> Zheng, G., Johnson-Roberson, M., Zhi, W. (2026) | [Paper](https://arxiv.org/abs/2608.13438) |
| **VINE** <br> [Hierarchical vision language action model using success and failure demonstrations](https://arxiv.org/abs/2512.03913) <br> Park, J., Yoon, J., Jeon, B., Park, J., Shin, J., Cho, N., . . . Choi, S. (2025) | [Paper](https://arxiv.org/abs/2512.03913) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |
| **ProbeAct** <br> [ProbeAct: Probe-guided training-free failure recovery in vision-language-action models](https://arxiv.org/abs/2606.09740) <br> Zhang, F., Park, S., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09740) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |

### Detection Timing

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **SAFE** <br> [SAFE: Multitask failure detection for vision-language-action models](https://arxiv.org/abs/2506.09937) <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | [Paper](https://arxiv.org/abs/2506.09937) <br> [GitHub](https://github.com/vla-safe/SAFE) |
| **Tri-Info** <br> [Tri-Info: Generalizable, interpretable failure prediction for VLA models via information theory](https://arxiv.org/abs/2606.19998) <br> Yang, J., Zhang, Y., Yuan, W., Wan, H., Zhang, J., Hu, Z., Yang, Y. (2026) | [Paper](https://arxiv.org/abs/2606.19998) |
| **VLA-FAIL** <br> [VLA-FAIL: Efficient task failure detection for finetuned vision-language-action models](https://arxiv.org/abs/2606.21386) <br> Seligmann, F., Gospodinov, E., Dincer, E.U., Neumann, G. (2026) | [Paper](https://arxiv.org/abs/2606.21386) |
| **PFD** <br> [Perturbation-based uncertainty for failure detection in vision-language-action models](https://arxiv.org/abs/2606.20754) <br> Lee, Y., & Har, D. (2026) | [Paper](https://arxiv.org/abs/2606.20754) |
| **Hide-and-Seek** <br> [Hide-and-Seek in trajectories: Discovering failure signals for VLA runtime monitoring](https://arxiv.org/abs/2605.30834) <br> Park, S., Li, W., Oh, C., Yeh, S., Kira, Z., Hagenow, M., Li, S. (2026) | [Paper](https://arxiv.org/abs/2605.30834) |
| **FIPER** <br> [Failure prediction at runtime for generative robot policies](https://arxiv.org/abs/2510.09459) <br> Römer, R., Kobras, A., Worbis, L., Schoellig, A. (2026) | [Paper](https://arxiv.org/abs/2510.09459) <br> [GitHub](https://github.com/learnsyslab/fiper) <br> [Project](https://tum-lsy.github.io/fiper_website/) |
| **FAIL-Detect** <br> [Can we detect failures without failure data? uncertainty-aware runtime failure detection for imitation learning policies](https://arxiv.org/abs/2503.08558) <br> Xu, C., Nguyen, T.K., Dixon, E., Rodriguez, C., Miller, P., Lee, R., . . . Itkina, M. (2025) | [Paper](https://arxiv.org/abs/2503.08558) |
| **SAVE** <br> [Uncertainty quantification for flow-based vision-language-action models](https://arxiv.org/abs/2606.18043) <br> Römer, R., Seeliger, M., Liu, S., Sturgis, B., Bagatella, M., Marta, D., . . . Schoellig, A.P. (2026) | [Paper](https://arxiv.org/abs/2606.18043) |
| **SAFECAST** <br> [SAFECAST: Robust failure detection for VLA policies with contrast-set training and calibration](https://arxiv.org/abs/2608.04246) <br> Rajaprakash, H., Prajapati, A., Xue, R., Anwar, A., Thomason, J. (2026) | [Paper](https://arxiv.org/abs/2608.04246) |
| **CycleVLA** <br> [CycleVLA: Proactive self-correcting vision-language-action models via subtask backtracking and minimum bayes risk decoding](https://arxiv.org/abs/2601.02295) <br> Ma, C., Lu, K., Yang, G., Liu, J., Xu, S., Byrne, B., . . . Markham, A. (2026) | [Paper](https://arxiv.org/abs/2601.02295) |
| **VLAConf** <br> [VLAConf: Calibrated task-success confidence for vision-language-action models](https://arxiv.org/abs/2605.29605) <br> Huang, D., Gu, A., Zhang, C., Zou, B., Dong, W., Cen, Z., . . . Zhang, H. (2026) | [Paper](https://arxiv.org/abs/2605.29605) |
| **TDQC** <br> [Temporal difference calibration in sequential tasks: Application to vision-language-action models](https://arxiv.org/abs/2604.20472) <br> Francis-Meretzki, S., Mutti, M., Romano, Y., Tamar, A. (2026) | [Paper](https://arxiv.org/abs/2604.20472) |
| **IVA** <br> [Do what? teaching vision-language-action models to reject the impossible](https://arxiv.org/abs/2508.16292) <br> Hsieh, W.-H., Hsieh, E., Niu, D., Darrell, T., Herzig, R., Chan, D.M. (2025) | [Paper](https://arxiv.org/abs/2508.16292) |
| **DreamAvoid** <br> [DreamAvoid: Critical-phase test-time dreaming to avoid failures in VLA policies](https://arxiv.org/abs/2605.11750) <br> Fan, X., Lu, Y., Gao, S., Wu, X., Han, R., Li, M., Zhao, H. (2026) | [Paper](https://arxiv.org/abs/2605.11750) |
| **ActProbe** <br> [ActProbe: Action-space probe for early failure detection of generative robot policies](https://arxiv.org/abs/2606.08508) <br> Huang, B., Li, X., Wang, X., Mi, L., Hao, Z., Wang, W., . . . Cao, T. (2026) | [Paper](https://arxiv.org/abs/2606.08508) |
| **AHA** <br> [AHA: A vision-language-model for detecting and reasoning over failures in robotic manipulation](https://arxiv.org/abs/2410.00371) <br> Duan, J., Pumacay, W., Kumar, N., Wang, Y.R., Tian, S., Yuan, W., . . . Guo, Y. (2024) | [Paper](https://arxiv.org/abs/2410.00371) <br> [GitHub](https://github.com/NVlabs/AHA) <br> [Project](https://aha-iclr.github.io/) |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **ViFailback** <br> [Diagnose, correct, and learn from manipulation failures via visual symbols](https://arxiv.org/abs/2512.02787) <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | [Paper](https://arxiv.org/abs/2512.02787) <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FLARE** <br> [FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation](https://arxiv.org/abs/2608.26645) <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | [Paper](https://arxiv.org/abs/2608.26645) |
| **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| [Interpretable signals for vision-language-action model failure](https://openreview.net/forum?id=ZVY1lSGcnZ) <br> Yang, T., & Mokalla, A. (2026) | [Paper](https://openreview.net/forum?id=ZVY1lSGcnZ) <br> [Poster](https://mechinterpworkshop.com/poster-pdfs/631.pdf) |
| **ARMOR** <br> [Self-refining vision language model for robotic failure detection and reasoning](https://arxiv.org/abs/2602.12405) <br> Qi, C., Wang, X., Yong, S., Sheng, S., Mao, H., Nambi, M., . . . others (2026) | [Paper](https://arxiv.org/abs/2602.12405) <br> [Project](https://sites.google.com/utexas.edu/armor) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| [Shifting uncertainty to critical moments: Towards reliable uncertainty quantification for VLA model](https://arxiv.org/abs/2603.18342) <br> Tang, Y., Wang, T., Chen, Y., Zhang, B., Guan, Q., Tang, R. (2026) | [Paper](https://arxiv.org/abs/2603.18342) |

## Failure Diagnosis

What went wrong, where, and why?

### Diagnostic Types

Includes categorical and explanatory diagnosis.

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| **ViFailback** <br> [Diagnose, correct, and learn from manipulation failures via visual symbols](https://arxiv.org/abs/2512.02787) <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | [Paper](https://arxiv.org/abs/2512.02787) <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **ActFovea** <br> [ActFovea: Runtime safeguarding for VLA policies via spatiotemporal visual-action consistency](https://arxiv.org/abs/2607.29169) <br> Yu, W., Wang, T., Li, F., Li, X., Li, J., Zhu, L. (2026) | [Paper](https://arxiv.org/abs/2607.29169) |
| **VLA-Scope** <br> [VLA-Scope: Shift-aware failure prediction for vision-language-action models](https://arxiv.org/abs/2609.21246) <br> Zhu, K., Liu, D., Liu, L. (2026) | [Paper](https://arxiv.org/abs/2609.21246) |
| **AHA** <br> [AHA: A vision-language-model for detecting and reasoning over failures in robotic manipulation](https://arxiv.org/abs/2410.00371) <br> Duan, J., Pumacay, W., Kumar, N., Wang, Y.R., Tian, S., Yuan, W., . . . Guo, Y. (2024) | [Paper](https://arxiv.org/abs/2410.00371) <br> [GitHub](https://github.com/NVlabs/AHA) <br> [Project](https://aha-iclr.github.io/) |
| **ARMOR** <br> [Self-refining vision language model for robotic failure detection and reasoning](https://arxiv.org/abs/2602.12405) <br> Qi, C., Wang, X., Yong, S., Sheng, S., Mao, H., Nambi, M., . . . others (2026) | [Paper](https://arxiv.org/abs/2602.12405) <br> [Project](https://sites.google.com/utexas.edu/armor) |
| **FLARE** <br> [FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation](https://arxiv.org/abs/2608.26645) <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | [Paper](https://arxiv.org/abs/2608.26645) |
| **IVA** <br> [Do what? teaching vision-language-action models to reject the impossible](https://arxiv.org/abs/2508.16292) <br> Hsieh, W.-H., Hsieh, E., Niu, D., Darrell, T., Herzig, R., Chan, D.M. (2025) | [Paper](https://arxiv.org/abs/2508.16292) |

### Failure Localization

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **ViFailback** <br> [Diagnose, correct, and learn from manipulation failures via visual symbols](https://arxiv.org/abs/2512.02787) <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | [Paper](https://arxiv.org/abs/2512.02787) <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |

### Diagnostic Methods

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **IVA** <br> [Do what? teaching vision-language-action models to reject the impossible](https://arxiv.org/abs/2508.16292) <br> Hsieh, W.-H., Hsieh, E., Niu, D., Darrell, T., Herzig, R., Chan, D.M. (2025) | [Paper](https://arxiv.org/abs/2508.16292) |
| **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| **ViFailback** <br> [Diagnose, correct, and learn from manipulation failures via visual symbols](https://arxiv.org/abs/2512.02787) <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | [Paper](https://arxiv.org/abs/2512.02787) <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FLARE** <br> [FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation](https://arxiv.org/abs/2608.26645) <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | [Paper](https://arxiv.org/abs/2608.26645) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **REFLECT** <br> [REFLECT: Summarizing robot experiences for failure explanation and correction](https://arxiv.org/abs/2306.15724) <br> Liu, Z., Bahety, A., Song, S. (2023) | [Paper](https://arxiv.org/abs/2306.15724) <br> [GitHub](https://github.com/real-stanford/reflect) |

## Failure Recovery

How can task progress be restored?

### Corrective Guidance

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| **ViFailback** <br> [Diagnose, correct, and learn from manipulation failures via visual symbols](https://arxiv.org/abs/2512.02787) <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | [Paper](https://arxiv.org/abs/2512.02787) <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **CycleVLA** <br> [CycleVLA: Proactive self-correcting vision-language-action models via subtask backtracking and minimum bayes risk decoding](https://arxiv.org/abs/2601.02295) <br> Ma, C., Lu, K., Yang, G., Liu, J., Xu, S., Byrne, B., . . . Markham, A. (2026) | [Paper](https://arxiv.org/abs/2601.02295) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **Stage-Aware VLA-Corrector (Song et al.)** <br> [VLA-Corrector: Stage-aware observable state understanding for prompt-based closed-loop recovery of vision-language-action policies](https://arxiv.org/abs/2609.06508) <br> Song, C., Qian, B., Feng, Y., Song, Z. (2026) | [Paper](https://arxiv.org/abs/2609.06508) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **FLARE** <br> [FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation](https://arxiv.org/abs/2608.26645) <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | [Paper](https://arxiv.org/abs/2608.26645) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |

### Recovery Coordination

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **Sentinel-VLA** <br> [Sentinel-VLA: A metacognitive VLA model with active status monitoring for dynamic reasoning and error recovery](https://arxiv.org/abs/2605.01191) <br> Li, W., Su, X., Niu, D., Cao, Y., Xu, H., Qu, Z., . . . Xu, C. (2026) | [Paper](https://arxiv.org/abs/2605.01191) |
| **TCoT** <br> [TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model](https://doi.org/10.1609/aaai.v40i8.37577) <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | [Paper](https://doi.org/10.1609/aaai.v40i8.37577) |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| **ViFailback** <br> [Diagnose, correct, and learn from manipulation failures via visual symbols](https://arxiv.org/abs/2512.02787) <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | [Paper](https://arxiv.org/abs/2512.02787) <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **CycleVLA** <br> [CycleVLA: Proactive self-correcting vision-language-action models via subtask backtracking and minimum bayes risk decoding](https://arxiv.org/abs/2601.02295) <br> Ma, C., Lu, K., Yang, G., Liu, J., Xu, S., Byrne, B., . . . Markham, A. (2026) | [Paper](https://arxiv.org/abs/2601.02295) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| **SocialVLA** <br> [SocialVLA: A social perception gateway for human-reaction-based failure detection and recovery in VLA manipulation](https://arxiv.org/abs/2610.02360) <br> Konstantinova, S., Cabrera, M.A., Lykov, A., Tsetserukou, D. (2026) | [Paper](https://arxiv.org/abs/2610.02360) |

### Recovery Methods

[Back to Top](#quick-links)

| Title & Authors | Links |
|:--|:--|
| **FLARE** <br> [FLARE: A failure-aware framework for autonomous correction and recovery in visual-language robotic manipulation](https://arxiv.org/abs/2608.26645) <br> Zhao, G., Tang, Z., Chen, X., Kuang, Z., Tian, Y., Li, G. (2026) | [Paper](https://arxiv.org/abs/2608.26645) |
| **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| **Sentinel-VLA** <br> [Sentinel-VLA: A metacognitive VLA model with active status monitoring for dynamic reasoning and error recovery](https://arxiv.org/abs/2605.01191) <br> Li, W., Su, X., Niu, D., Cao, Y., Xu, H., Qu, Z., . . . Xu, C. (2026) | [Paper](https://arxiv.org/abs/2605.01191) |
| **RePO-VLA** <br> [RePO-VLA: Recovery-driven policy optimization for vision-language-action models](https://arxiv.org/abs/2605.09410) <br> Liufu, W., Guo, X., Chen, R., Liu, J., Zhang, K., Liang, X., . . . others (2026) | [Paper](https://arxiv.org/abs/2605.09410) |
| **RedFlow** <br> [RedFlow: Redirect failure into action-level corrections for flow-matching VLA policy](https://arxiv.org/abs/2607.27782) <br> Yan, Z., Li, J., Zhu, F., Wang, Z., Shou, Q., Miao, Y., . . . Guo, S. (2026) | [Paper](https://arxiv.org/abs/2607.27782) |
| **ReCoVLA** <br> [ReCoVLA: Vlm-guided reward compilation for failure recovery in vision-language-action policies](https://arxiv.org/abs/2606.09630) <br> Hu, H., Huang, C.-T., Liu, J., Wang, Y., Suzuki, K., Brand, M., Koike-Akino, T. (2026) | [Paper](https://arxiv.org/abs/2606.09630) |
| **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| **ViFailback** <br> [Diagnose, correct, and learn from manipulation failures via visual symbols](https://arxiv.org/abs/2512.02787) <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | [Paper](https://arxiv.org/abs/2512.02787) <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| **CycleVLA** <br> [CycleVLA: Proactive self-correcting vision-language-action models via subtask backtracking and minimum bayes risk decoding](https://arxiv.org/abs/2601.02295) <br> Ma, C., Lu, K., Yang, G., Liu, J., Xu, S., Byrne, B., . . . Markham, A. (2026) | [Paper](https://arxiv.org/abs/2601.02295) |
| **Critic in the Loop** <br> [Critic in the Loop: A tri-system VLA framework for robust long-horizon manipulation](https://arxiv.org/abs/2603.05185) <br> Yi, P., Ma, Y., Xu, W., Hao, Y., Gan, S., Li, W., Zhong, S. (2026) | [Paper](https://arxiv.org/abs/2603.05185) |
| **Back to the Familiar Future** <br> [Back to the familiar future: Failure recovery for VLA policies via pre-imagined milestone selection](https://arxiv.org/abs/2606.09258) <br> Shin, S., Kim, J., Park, H., Kim, H., Lee, H., Kim, H.-S., Zhang, B.-T. (2026) | [Paper](https://arxiv.org/abs/2606.09258) |
| **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| **TCoT** <br> [TCoT: Trajectory chain-of-thoughts for robotic manipulation with failure recovery in vision-language-action model](https://doi.org/10.1609/aaai.v40i8.37577) <br> Li, X., Li, Y.-L., Wang, Y., Wang, H., Wang, S. (2026) | [Paper](https://doi.org/10.1609/aaai.v40i8.37577) |
| **VINE** <br> [Hierarchical vision language action model using success and failure demonstrations](https://arxiv.org/abs/2512.03913) <br> Park, J., Yoon, J., Jeon, B., Park, J., Shin, J., Cho, N., . . . Choi, S. (2025) | [Paper](https://arxiv.org/abs/2512.03913) |
| **ForkCast** <br> [ForkCast: predictive recovery for vision-language-action policies via counterfactual futures](https://arxiv.org/abs/2610.18650) <br> Wen, C., Zeng, H., Ding, H., Kang, J., Duan, A., Zhou, D., . . . Zuo, X. (2026) | [Paper](https://arxiv.org/abs/2610.18650) |
| **Pre-VLA** <br> [Pre-VLA: Preemptive runtime verification for reliable vision-language-action and world-model rollouts](https://arxiv.org/abs/2605.22446) <br> Sun, Z., Guo, Y., Sun, H., Wang, L., Lu, W., Ji, J., . . . Meng, Z. (2026) | [Paper](https://arxiv.org/abs/2605.22446) |
| **ProbeAct** <br> [ProbeAct: Probe-guided training-free failure recovery in vision-language-action models](https://arxiv.org/abs/2606.09740) <br> Zhang, F., Park, S., Mirzasoleiman, B., Talebi, S., Sehatbakhsh, N. (2026) | [Paper](https://arxiv.org/abs/2606.09740) |
| **CorrectVLA** <br> [Training-free action correction for VLA model failures via language feedback](https://arxiv.org/abs/2608.29967) <br> Kwon, O., Ortega-Kral, P., Bucker, A., Oh, J. (2026) | [Paper](https://arxiv.org/abs/2608.29967) |
| **VLA-Corrector (Pan et al.)** <br> [VLA-Corrector: Lightweight detect-and-correct inference for adaptive action horizon](https://arxiv.org/abs/2607.01804) <br> Pan, Y., Pan, M., Lu, Q., Huang, J., Zhang, M., Huang, S., . . . others (2026) | [Paper](https://arxiv.org/abs/2607.01804) |

## Evaluation

### Datasets and Benchmarks

Failure-handling datasets and benchmarks, followed by failure characterization and robustness benchmarks.

[Back to Top](#quick-links)

| Dataset / Benchmark | Group | Title & Authors | Links |
|:--|:--|:--|:--|
| SAFE dataset | Failure-handling | **SAFE** <br> [SAFE: Multitask failure detection for vision-language-action models](https://arxiv.org/abs/2506.09937) <br> Gu, Q., Ju, Y., Sun, S., Gilitschenski, I., Nishimura, H., Itkina, M., Shkurti, F. (2026) | [Paper](https://arxiv.org/abs/2506.09937) <br> [GitHub](https://github.com/vla-safe/SAFE) |
| FailureSpot dataset | Failure-handling | **FailureSpot** <br> [FailureSpot: Label-efficient timestamp-level failure detection for vision-language-action models](https://arxiv.org/abs/2609.04277) <br> Ma, J., Liu, Z., Zhu, Y. (2026) | [Paper](https://arxiv.org/abs/2609.04277) |
| RoboFAC | Failure-handling | **RoboFAC** <br> [RoboFAC: A comprehensive framework for robotic failure analysis and correction](https://arxiv.org/abs/2505.12224) <br> Ye, Z., Lu, W., Ye, M., Lin, T., Yang, S., Yan, J., Zhao, B. (2025) | [Paper](https://arxiv.org/abs/2505.12224) <br> [GitHub](https://github.com/mint-sjtu/robofac) |
| ViFailback | Failure-handling | **ViFailback** <br> [Diagnose, correct, and learn from manipulation failures via visual symbols](https://arxiv.org/abs/2512.02787) <br> Zeng, X., Zhou, X., Li, Y., Shi, J., Li, T., Chen, L., . . . Li, Y.-L. (2026) | [Paper](https://arxiv.org/abs/2512.02787) <br> [GitHub](https://github.com/x1nyuzhou/ViFailback) <br> [Project](https://x1nyuzhou.github.io/vifailback.github.io/) |
| VLA-FixBench | Failure-handling | **VLA-FixBench** <br> [Can VLMs diagnose and recover from VLA manipulation faults?](https://proceedings.mlr.press/v306/yan26r.html) <br> Yan, B., Xiao, J., Liu, K., Zhang, J., Zhang, Z., Jia, Q., . . . others (2026) | [Paper](https://proceedings.mlr.press/v306/yan26r.html) <br> [Project](https://bowen-yan-research.github.io/papers/vla-fault-recovery/) |
| FailSafe dataset | Failure-handling | **FailSafe** <br> [FailSafe: Reasoning and recovery from failures in vision-language-action models](https://arxiv.org/abs/2510.01642) <br> Lin, Z., Duan, J., Fang, H., Fox, D., Krishna, R., Tan, C., Wen, B. (2025) | [Paper](https://arxiv.org/abs/2510.01642) |
| SC-VLA dataset | Failure-handling | **SC-VLA** <br> [A self-correcting vision-language-action model for fast and slow system manipulation](https://arxiv.org/abs/2405.17418) <br> Li, C., Liu, J., Wang, G., Li, X., Chen, S., Heng, L., . . . others (2024) | [Paper](https://arxiv.org/abs/2405.17418) |
| EC-Gen | Failure-handling | **Sentinel-VLA** <br> [Sentinel-VLA: A metacognitive VLA model with active status monitoring for dynamic reasoning and error recovery](https://arxiv.org/abs/2605.01191) <br> Li, W., Su, X., Niu, D., Cao, Y., Xu, H., Qu, Z., . . . Xu, C. (2026) | [Paper](https://arxiv.org/abs/2605.01191) |
| LIBERO-RECOVER | Failure-handling | **LIBERO-RECOVER** <br> [LIBERO-RECOVER: Beyond task success towards failure recovery in robotic manipulation models](https://arxiv.org/abs/2609.05178) <br> Liu, L., Bao, Z., Zhang, L., Song, Z., Yang, W., Zhuang, Y., . . . Lu, H. (2026) | [Paper](https://arxiv.org/abs/2609.05178) |
| FSR-Bench | Failure-handling | **CARE** <br> [CARE: Experience-guided atomic corrective execution for vision-language-action policies](https://arxiv.org/abs/2609.24118) <br> Xiao, J., Jiang, J., Zhang, Z., Wang, Y., Zhang, Z., Lu, H., Wang, L. (2026) | [Paper](https://arxiv.org/abs/2609.24118) |
| FRBench | Failure-handling | **RePO-VLA** <br> [RePO-VLA: Recovery-driven policy optimization for vision-language-action models](https://arxiv.org/abs/2605.09410) <br> Liufu, W., Guo, X., Chen, R., Liu, J., Zhang, K., Liang, X., . . . others (2026) | [Paper](https://arxiv.org/abs/2605.09410) |
| Perturbed LIBERO-Long | Failure-handling | **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| LangSwitch | Failure-handling | **CoRe** <br> [Imagining recovery: Inference-time counterfactual realignment for vision-language-action models](https://arxiv.org/abs/2608.14822) <br> Zhang, Y., Liu, D., Ye, K., Song, C., Li, X., Hariri, M., . . . Chaudhary, V. (2026) | [Paper](https://arxiv.org/abs/2608.14822) |
| SO-101 | Failure-handling | **SO-101** <br> [Benchmarking vision-language-action models on SO-101: Failure and recovery analysis](https://arxiv.org/abs/2606.08881) <br> Yu, Y., & Qiu, X. (2026) | [Paper](https://arxiv.org/abs/2606.08881) |
| LIBERO-Plus | Failure characterization and robustness | **LIBERO-Plus** <br> [LIBERO-Plus: A progressive robustness benchmark for visual-language-action models](https://arxiv.org/abs/2510.13626) <br> Fei, S., Wang, S., Shi, J., Dai, Z., Cai, J., Qian, P., . . . others (2026) | [Paper](https://arxiv.org/abs/2510.13626) <br> [GitHub](https://github.com/sylvestf/LIBERO-plus) |
| LIBERO-PRO | Failure characterization and robustness | **LIBERO-PRO** <br> [LIBERO-PRO: Towards robust and fair evaluation of vision-language-action models beyond memorization](https://arxiv.org/abs/2510.03827) <br> Zhou, X., Xu, Y., Tie, G., Chen, Y., Zhang, G., Chu, D., . . . Sun, L. (2025) | [Paper](https://arxiv.org/abs/2510.03827) <br> [GitHub](https://github.com/Zxy-MLlab/LIBERO-PRO) |
| LIBERO-RIG | Failure characterization and robustness | **LIBERO-RIG** <br> [LIBERO-RIG: A hardware-setup robustness benchmark for vision-language-action models](https://arxiv.org/abs/2610.18843) <br> Cui, A.Y., Wang, H., Wang, X., Li, B., Zhang, L., Tang, Z., . . . Tancik, M. (2026) | [Paper](https://arxiv.org/abs/2610.18843) |
| LangGap | Failure characterization and robustness | **LangGap** <br> [LangGap: Diagnosing and closing the language gap in vision-language-action models](https://arxiv.org/abs/2603.00592) <br> Hou, Y., & Zhao, L. (2026) | [Paper](https://arxiv.org/abs/2603.00592) |
| LIBERO-CF | Failure characterization and robustness | **LIBERO-CF** <br> [When vision overrides language: Evaluating and mitigating counterfactual failures in VLAs](https://arxiv.org/abs/2602.17659) <br> Fang, Y., Feng, Y., Jing, D., Liu, J., Yang, Y., Wei, Z., . . . Ding, M. (2026) | [Paper](https://arxiv.org/abs/2602.17659) |
| ICBench | Failure characterization and robustness | **ICBench** <br> [Restoring linguistic grounding in VLA models via train-free attention recalibration](https://arxiv.org/abs/2603.06001) <br> Zhang, N., Zhu, B., Zhou, S., Chen, J. (2026) | [Paper](https://arxiv.org/abs/2603.06001) |
| ConflictVLA-Bench | Failure characterization and robustness | **ConflictVLA-Bench** <br> [ConflictVLA-Bench: Benchmarking behavioral responses of vision-language-action models to premise conflicts](https://arxiv.org/abs/2609.31792) <br> Hou, L., Wu, Y., Chang, Y. (2026) | [Paper](https://arxiv.org/abs/2609.31792) |
| IVA dataset | Failure characterization and robustness | **IVA** <br> [Do what? teaching vision-language-action models to reject the impossible](https://arxiv.org/abs/2508.16292) <br> Hsieh, W.-H., Hsieh, E., Niu, D., Darrell, T., Herzig, R., Chan, D.M. (2025) | [Paper](https://arxiv.org/abs/2508.16292) |

## Contributing

Suggestions and corrections are welcome through pull requests. Add the paper to the relevant taxonomy section table, including its title, authors, publication link, and code or project links when available.

## License

The repository curation is provided under the [MIT License](LICENSE). The survey manuscript, survey figures, linked publications, datasets, and third-party code retain their respective rights and licenses; they are not relicensed by this repository.

Layout inspired by [Awesome-VLA-Safety](https://github.com/LiQiiiii/Awesome-VLA-Safety).
