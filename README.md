<div align="center">

# FreqGate-Diff

### A Shared Diffusion Backbone for Defocus Restoration and Prior-Guided Morphological Editing in Blood Smears

**Qiang Zhang**<sup>1*</sup>, **Taihan Li**<sup>1*</sup>, **Xiuqing Liu**<sup>1</sup>, **Dayong Gu**<sup>1†</sup>

<sup>1</sup>Shenzhen Second People's Hospital, Shenzhen, Guangdong, China  
<sup>*</sup>Equal contribution &nbsp;|&nbsp; <sup>†</sup>Corresponding author

[![Manuscript](https://img.shields.io/badge/Manuscript-Medical%20Image%20Analysis%20(Under%20Review)-5C807D.svg)](#citation)
[![Backbone](https://img.shields.io/badge/PyTorch-Frozen%20SD%202.1-9A6C70.svg)](#overview)
[![License](https://img.shields.io/badge/License-MIT-6F93B5.svg)](LICENSE)

</div>

---

<p align="center">
  <img src="assets/overview.png" width="100%" alt="FreqGate-Diff unified dual-mode overview"/>
</p>

## Overview

Single-plane peripheral blood smear scanning frequently suffers from local optical defocus without paired in-focus optical ground truth, while rare pathological leukocyte phenotypes remain scarce for supervised model training. **FreqGate-Diff** reuses a single **frozen Stable Diffusion 2.1 (SD 2.1)** backbone across two modes by switching lightweight adapters:

- **Mode A — Defocus Restoration**: Combines a 6-channel low-quality (LQ) structural FiLM adapter (**S1**), single-step LoRA denoising (**S2**, $t_0 = 481$), and an input-anchored, pixel-domain frequency-gated refiner (**S3**) to suppress unsupported high-frequency textures and color drift after VAE decoding.
- **Mode B — Prior-Guided Morphological Editing**: Reuses the same frozen backbone at $t = 0$ to localize nucleus and cytoplasm masks (**E1**), performs morphology-prior and text-guided in-mask blended DDIM editing (**E2**), and applies **hard-masked frozen S3** to lock the edited leukocyte while refining surrounding erythrocytes.

## Release Plan

Training scripts, dual-mode inference pipelines, and public-benchmark evaluation code will be released here upon manuscript acceptance:

- [x] Project overview and architectural summary
- [ ] Dual-mode inference and training code (`S1`, `S2`, `S3`, `E1`, `E2`)
- [ ] Evaluation scripts for Multi-Focus WBC optical focal stacks, PBC, and Zheng datasets
- [ ] Shareable pretrained adapter weights and configuration files

## Summary of Main Results

| Evaluation | Cohort / Setup | Key Finding |
| :--- | :--- | :--- |
| **Matched-sharpness restoration consistency** | DI-60 clinical smears | Lower reblurring error, edge chroma drift, and periodic grid score than 8 ungated learning-based baselines |
| **Real optical focal-stack validation** | Multi-Focus WBC (27 slides, 100 cells) | **−16.1%** mean unsupported high-frequency energy across all **27/27** test slides vs. ungated single-step diffusion |
| **Downstream transfer** | DI-60, WBC & cross-device Zheng | Highest 7-class accuracy among restoration baselines, preserved cross-device segmentation accuracy, and reduced domain-shift degradation in frozen models |
| **Prior-guided morphological editing** | DI-60 (44 held-out neutrophils, 9 targets) | **94.4%** geometric pass rate (**374/396** edits) with pixel-locked surrounding erythrocytes |
| **Few-shot rare-phenotype augmentation** | $K = 2$ labeled positives per fold | Mean AUROC gains of **+0.178** and **+0.299** over real-only training at equal steps |

## Datasets & Ethics

- **Public benchmarks**: Experiments on external optical focal stacks, cross-device segmentation, and cross-stain robustness use the publicly available Multi-Focus WBC, Zheng, and PBC datasets. Links and preprocessing scripts will be included with the code release.
- **In-house clinical smears (DI-60)**: Retrospective de-identified clinical images cannot be redistributed publicly due to institutional privacy and ethics regulations.

## Citation

If you find this work helpful, please consider citing our manuscript:

```bibtex
@article{zhang2026freqgatediff,
  title   = {FreqGate-Diff: A shared diffusion backbone for defocus restoration and prior-guided morphological editing in blood smears},
  author  = {Zhang, Qiang and Li, Taihan and Liu, Xiuqing and Gu, Dayong},
  journal = {Under review at Medical Image Analysis},
  year    = {2026}
}
```

## Contact

For questions regarding the manuscript or upcoming code release, please contact **Qiang Zhang** (`cris_zhangq@163.com`).
