<div align="center">

# Game as Environment: Advancing Spatial Reasoning in VLMs with a 3D Open-World Game

[![arXiv](https://img.shields.io/badge/arXiv-2612.47971-b31b1b.svg)](https://arxiv.org/abs/2612.47971)
[![Dataset](https://img.shields.io/badge/HuggingFace%20Dataset%20(500K)-Coming%20Soon-ffcc00.svg?logo=huggingface)](#release-roadmap)
[![Code](https://img.shields.io/badge/Data%20Engine%20Code-Coming%20Soon-blue.svg)](#release-roadmap)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](LICENSE)

</div>

---

> **Release Status — Coming Soon**  
> We are currently preparing for public release. Both the **lightweight, CPU-only Minecraft spatial data engine** (in this repository) and the **500K Open-World Spatial VQA dataset** (on Hugging Face) will be released soon. Feel free to **Star / Watch** this repository for release updates.

---

## Release Roadmap

- [ ] **Code (`engine/`)**: Release the lightweight, CPU-only Minecraft spatial data engine (procedural 3D world construction, exact geometry & visibility extraction, spatial VQA synthesis, and two-stage anti-shortcut quality control)
- [ ] **Dataset (Hugging Face)**: Release the verified **500K Open-World Spatial VQA** dataset

---

## Overview

Spatial intelligence is essential for vision–language models (VLMs) in 3D scene understanding and embodied interaction, yet scalable training data with exact 3D ground truth and diverse geometry remains scarce. We introduce **Game as Environment**, turning the 3D open-world game Minecraft into a lightweight, **CPU-only** spatial data engine that converts independent procedural indoor–outdoor worlds into balanced, verified single-view, multi-view, and dynamic spatial VQA without costly real-world capture, manual labeling, or heavy GPU rendering.

### Key Highlights

- **Regression-Free Real-World Transfer**: Trained solely on **500K** open-world game examples, `Qwen2.5-VL-7B-Instruct` gains **+15.5 pp** (`48.9% -> 64.4%`) and `Qwen3-VL-8B-Instruct` gains **+12.8 pp** (`52.6% -> 65.4%`) across six spatial benchmarks with zero regression—surpassing untuned open-source VLMs up to **72B** and matched-backbone spatial specialists on average.
- **Capacity-Dependent Log-Linear Scaling**: Across four backbones spanning two generations (`3B / 4B / 7B / 8B`), scaling from **10K to 500K** game examples yields clean log-linear transfer ($R^2 = 0.96\text{--}0.99$) with steeper slopes on larger models (`+6.2` to `+7.7` pp per $10\times$ data).
- **Complementarity with Real & Simulated Data**:
  - **Real Photographs (MindCube)**: Preserving scarce real images while scaling game data acts as a geometric multiplier, lifting MindCube accuracy from `78.3%` (`Real-10K`) to **`85.0%`** (`Real-10K + Game-100K`).
  - **Indoor Simulators (SAT)**: Pure indoor-simulator training saturates `SAT-Synth` (`97.8%`) but overfits confined rooms and drops `SAT-Real` below base (`67.3%`). Joint training with open-world game data overcomes overfitting and reaches **`83.7%`** on `SAT-Real` while matching the `97.8%` `SAT-Synth` ceiling.

---

## Main Results

Six-benchmark spatial evaluation under an identical deterministic protocol (accuracy, `%`; higher is better). **Bold** and *italic* denote best and second-best per column.

| Model | SAT-Synth | SAT-Real | MindCube | BLINK | MMSI | 3DSR | Avg. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *General Open-Source VLMs* | | | | | | | |
| Qwen2.5-VL-32B-Instruct | 61.5 | 69.3 | 39.4 | 66.6 | 28.5 | 49.8 | 52.5 |
| Qwen2.5-VL-72B-Instruct | 63.5 | 67.3 | 44.2 | 69.0 | 32.2 | 54.1 | 55.1 |
| Qwen3-VL-32B-Instruct | 73.7 | 76.3 | 34.4 | 70.9 | 33.4 | 56.9 | 57.6 |
| Qwen3.5-9B | 70.1 | 76.0 | 40.9 | 74.1 | 32.6 | 47.5 | 56.8 |
| Qwen3.5-35B-A3B | 73.2 | 77.3 | 46.9 | 73.0 | 33.5 | 47.9 | 58.6 |
| InternVL3.5-8B | 53.1 | 56.7 | 37.6 | 68.4 | 28.7 | 50.1 | 49.1 |
| InternVL3.5-38B | 61.2 | 62.0 | 46.2 | 69.4 | 29.1 | 52.6 | 53.4 |
| *Spatial Specialist VLMs* | | | | | | | |
| ViLaSR-7B | 64.6 | 65.3 | 33.4 | 55.4 | 29.4 | 45.7 | 49.0 |
| VST-7B-SFT | 65.0 | 65.0 | 37.3 | 75.5 | 32.2 | 52.9 | 54.7 |
| VST-7B-RL | 59.2 | 56.7 | 38.1 | **78.8** | 33.0 | 55.7 | 53.6 |
| SenseNova-SI-1.1-Qwen3-8B | 63.8 | 72.7 | **73.5** | 64.2 | *36.4* | 52.1 | 60.4 |
| SenseNova-SI-1.3-Qwen3-8B | 65.6 | 76.7 | *68.3* | 67.2 | **39.0** | 55.7 | 62.1 |
| *Ours (Pure Game Supervision)* | | | | | | | |
| Qwen2.5-VL-7B-Instruct (Base) | 61.1 | 58.0 | 33.0 | 66.2 | 28.2 | 46.8 | 48.9 |
| **Qwen2.5-VL-7B + Game-500K** | **86.9** | *79.3* | 51.3 | 77.6 | 34.1 | *57.2* | *64.4* |
| Qwen3-VL-8B-Instruct (Base) | 60.5 | 70.3 | 30.2 | 70.1 | 31.0 | 53.6 | 52.6 |
| **Qwen3-VL-8B + Game-500K** | *85.7* | **80.7** | 52.0 | *78.6* | 35.2 | **60.3** | **65.4** |

---

## Data Scaling Behavior

<p align="center">
  <img src="assets/data_scaling_4models.png" alt="Data scaling behavior across four VLM backbones from 10K to 500K open-world game examples" width="95%">
</p>

*Log-linear scaling of real-world spatial accuracy from 10K to 500K unique open-world game examples across Qwen2.5-VL-3B/7B and Qwen3-VL-4B/8B.*

---

## Qualitative Comparisons

<p align="center">
  <img src="assets/case_study_qualitative.png" alt="Qualitative real-world comparisons on Qwen3-VL-8B-Instruct" width="95%">
</p>

*Real-world qualitative examples across single-view 3D geometry, perspective & camera motion, and multi-view spatial modeling (`Qwen3-VL-8B-Instruct`).*

---

## Citation

```bibtex
@article{tang2026game,
  title   = {Game as Environment: Advancing Spatial Reasoning in VLMs with a 3D Open-World Game},
  author  = {Zecong Tang and Qing Zong and Junhao Shen and Haoran Li and Li Luo and Xingjian Ran and Guozheng Li and Yue Guo and Zhanqiu Zhang and Yiwen Guo and Bo Dai},
  journal = {arXiv preprint arXiv:2612.47971},
  year    = {2026}
}
```

---

## Acknowledgements & License

- Built upon the open-source Minecraft simulator interface [MineStudio](https://github.com/CraftJarvis/MineStudio).
- Code will be released under the [Apache 2.0 License](LICENSE).
