# AdaptiveAD

<div align="center">

[![AAAI 2026](https://img.shields.io/badge/AAAI%202026-Oral-red?style=flat-square)](https://aaai.org/)
[![arXiv](https://img.shields.io/badge/arXiv-2511.13079-b31b1b.svg?style=flat-square)](https://arxiv.org/abs/2511.13079)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=flat-square)](LICENSE)
[![Pytorch](https://img.shields.io/badge/PyTorch-1.10+-ee4c2c?style=flat-square)](https://pytorch.org/)

**Decoupling Scene Perception and Ego Status: A Multi-Context Fusion Approach for Enhanced Generalization in End-to-End Autonomous Driving**

[Jiacheng Tang](https://scholar.google.com/citations?hl=zh-CN&user=wYFwc00AAAAJ)<sup>1</sup>, Mingyue Feng<sup>2</sup>, [Jiachao Liu](https://scholar.google.com/citations?hl=zh-CN&user=i0RhxDYAAAAJ)<sup>2</sup>, Yaonong Wang<sup>2</sup>, [Jian Pu](https://scholar.google.com/citations?hl=zh-CN&user=9pUCoOkAAAAJ)<sup>1*</sup>

<sup>1</sup>Fudan University, <sup>2</sup>Zhejiang Leapmotor Technology Co., Ltd.

**AAAI 2026 Oral Presentation**

[**[Paper]**](https://arxiv.org/abs/2511.13079) | [**[BibTeX]**](#citation)

</div>

<br/>

<div align="center">
  <img src="assets/main.png" width="800"/>
  <br/>
  <i>Figure 1: Overview of the AdaptiveAD framework.</i>
</div>

## News
- **[2025/11]** The paper is released on [arXiv](https://arxiv.org/abs/2511.13079). Code is coming soon.
- **[2025/11]** 🎉 AdaptiveAD is accepted by **AAAI 2026** as an **Oral** Presentation!

## Abstract
Modular design of planning-oriented autonomous driving has markedly advanced end-to-end systems. However, existing architectures remain constrained by an **over-reliance on ego status**, hindering generalization and robust scene understanding. We identify the root cause as an inherent design within these architectures that allows ego status to be easily leveraged as a shortcut. 

To address this, we propose **AdaptiveAD**, an architectural-level solution based on a multi-context fusion strategy:
1.  **Dual-Branch Structure**: Explicitly decouples scene-driven reasoning (ego status omitted) and ego-driven reasoning.
2.  **Scene-Aware Fusion**: Adaptively integrates complementary decisions to generate the final trajectory.
3.  **Auxiliary Tasks**: Introducing Path Attention, BEV Unidirectional Distillation, and Autoregressive Online Mapping.

Extensive evaluations on **nuScenes** demonstrate that AdaptiveAD achieves **state-of-the-art open-loop planning performance**, significantly mitigating ego-status over-reliance.

## Results
AdaptiveAD achieves SOTA performance on the nuScenes validation set, significantly outperforming previous methods like VAD and UniAD, especially in collision avoidance.

| Method | L2 (1s/2s/3s/Avg.) | Collision (%) (1s/2s/3s/Avg.) |
| :--- | :---: | :---: |
| UniAD | 0.45/0.70/1.04/0.73 | 0.62/0.58/0.63/0.61 |
| VAD | 0.31/0.58/0.94/0.61 | 0.17/0.25/0.43/0.28 |
| PPAD | 0.31/0.56/0.87/0.58 | 0.08/0.12/0.38/0.19 |
| SparseDrive | 0.30/0.58/0.95/0.61 | 0.01/0.05/0.23/0.10 |
| BridgeAD | 0.28/0.55/0.92/0.58 | **0.00**/**0.04**/0.20/**0.08** |
| **AdaptiveAD (Ours)** | **0.23**/**0.43**/**0.74**/**0.47** | 0.05/0.12/**0.18**/0.12 |

## Roadmap
We are working on cleaning up the code and will release it step by step.

- [x] Paper released on arXiv.
- [ ] **Code Release**
    - [ ] Model implementation (Dual-branch, Path Attention)
    - [ ] Training & Evaluation scripts
    - [ ] Config files
- [ ] **Model Zoo**
    - [ ] Pre-trained checkpoints (ResNet-50)
- [ ] **Tools**
    - [ ] Visualization demos (GIF/Video)
    - [ ] Inference scripts

## Getting Started

### Installation
*(Coming Soon)*

### Data Preparation
*(Coming Soon)*

### Training & Evaluation
*(Coming Soon)*

## Visualization
<div align="center">
  <!-- 建议这里放一个 GIF 动图，展示避障效果，比静态图更有冲击力 -->
  <!-- <img src="assets/demo.gif" width="600"/> -->
  <p><i>Qualitative results on challenging scenarios (e.g., Obstacle Avoidance).</i></p>
</div>

## Citation
If you find AdaptiveAD useful in your research or applications, please consider giving us a star &#127775; and citing it by the following BibTeX entry.

```bibtex
@inproceedings{tang2025decoupling,
  title={Decoupling Scene Perception and Ego Status: A Multi-Context Fusion Approach for Enhanced Generalization in End-to-End Autonomous Driving},
  author={Tang, Jiacheng and Feng, Mingyue and Liu, Jiachao and Wang, Yaonong and Pu, Jian},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year={2026},
}
```

## License
All code in this repository is under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## Acknowledgements
We thank the authors of the following repositories for their open-source efforts:
- [VAD](https://github.com/hustvl/VAD)
- [UniAD](https://github.com/OpenDriveLab/UniAD)
- [MMDetection3D](https://github.com/open-mmlab/mmdetection3d)
- [BEVFormer](https://github.com/fundamentalvision/BEVFormer)

## Contact
If you have any questions or suggestions, please feel free to contact:
*   **Jiacheng Tang**: [jiachengtang21@m.fudan.edu.cn](mailto:jiachengtang21@m.fudan.edu.cn)