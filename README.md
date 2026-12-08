# Continual contrastive reinforcement learning: Towards stronger agent for environment-aware fault diagnosis of aero-engines through long-term optimization under highly imbalance scenarios

*Haoze Wu, Shisheng Zhong\*, Minghang Zhao\*, Xuyun Fu, Yongjian Zhang, Song Fu*  
*Harbin Institute of Technology*

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.aei.2025.103297-blue)](https://doi.org/10.1016/j.aei.2025.103297)
[![Free PDF](https://img.shields.io/badge/PDF-Accepted_Manuscript-brightgreen)](https://zhao62.github.io/Continual-Contrastive-Reinforcement-Learning/CCRL-Aero-Engine-Fault-Diagnosis-Wu-2025.pdf)
[![Project Page](https://img.shields.io/badge/Website-Project_Page-informational)](https://zhao62.github.io/Continual-Contrastive-Reinforcement-Learning/)
[![Journal](https://img.shields.io/badge/Adv._Eng._Inform._(Elsevier)-2025-orange)](https://doi.org/10.1016/j.aei.2025.103297)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4)](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

### 📄 Free Full-Text Access (Open-Access Accepted Manuscript)

* **Download Free PDF:** **[CCRL-Aero-Engine-Fault-Diagnosis-Wu-2025.pdf](https://zhao62.github.io/Continual-Contrastive-Reinforcement-Learning/CCRL-Aero-Engine-Fault-Diagnosis-Wu-2025.pdf)**
* **Publisher Version (Version of Record):** [ScienceDirect (Elsevier)](https://doi.org/10.1016/j.aei.2025.103297)

> *Copyright & License Notice: This is the author's accepted manuscript of an article published in Advanced Engineering Informatics, Vol. 65, 103297 (2025), available online at https://doi.org/10.1016/j.aei.2025.103297. Shared for non-commercial personal academic access under a [CC BY-NC-ND](https://creativecommons.org/licenses/by-nc-nd/4.0/) license.*

---

## 🔍 Research Problem: Static Models vs. Continually Growing Imbalanced Data

In real-world airline **Prognostics and Health Management (PHM)**, civil aero-engine flight records arrive continuously via air-to-ground communication (ACARS), accompanied by expert maintenance diagnoses (Customer Notification Reports). However, conventional data-driven diagnostic models face three persistent barriers:
* **Severe Class Imbalance & Multi-Fault Diversity:** Healthy flights vastly outnumber faulty ones, while scarce failure records span multiple distinct fault modes (e.g., VBV failure, EGT imbalance, TAT sensor faults).
* **Static Train–Deploy Separation:** Offline-trained models cannot continually update themselves as airline fleets accumulate new flights and encounter shifting operational environments.
* **Risk of Time-Series Augmentation Distortion:** Generating synthetic minority time-series samples risks altering subtle engine degradation semantics.

<p align="center">
  <img src="fig2.png" alt="Fig. 2. Schematic diagram of the overall CCRL process" width="80%">
</p>
<p align="center">
  <em>Fig. 2. Overall Continual Contrastive Reinforcement Learning (CCRL) loop integrating airline operational feedback and dynamic agent updates.</em>
</p>

---

## ⚙️ Methodology Overview (CCRL)

To enable continual, environment-aware fault diagnosis without synthetic data augmentation, **CCRL** unifies two core modules:

<p align="center">
  <img src="fig3.png" alt="Fig. 3. Schematic diagram of the feature distinction module" width="75%">
</p>
<p align="center">
  <em>Fig. 3. Feature distinction module: normal-sample LSTM autoencoder pre-training followed by weighted contrastive fine-tuning on real sample pairs.</em>
</p>

1. **Autoencoder-Initialized Weighted Contrastive Encoder (Feature Distinction Module):** An LSTM autoencoder is first pre-trained exclusively on abundant normal flight sequences to capture baseline engine dynamics. It is then fine-tuned with a weighted contrastive loss (`w_p`, `w_n`) over real positive and negative pairs—pulling rare same-fault representations closer without relying on synthetic time-series generation.
2. **Imbalance-Aware D3QN Agent (Type Identification Module):** Treating airline flight operations and expert verification as an interactive environment with an experience replay buffer, a **Dueling Double Deep Q-Network (D3QN)** agent uses normalized inverse-frequency rewards (`R_y`) to assign higher diagnostic weight to rare fault classes.
3. **Continual Dynamic Evolution:** As new flight records and ground-maintenance labels enter the experience library, the agent continually updates via `ε`-greedy exploration and periodic target-network synchronization.

---

## 🌐 Key Findings & Cross-Disciplinary Relevance

Evaluated on real civil airline aero-engine operational data (`ΔEGT`, `ΔN2`, `ΔFF`, `N1`) across repeated trials and module ablations (see full paper for detailed experiments & t-SNE visualizations):

Qualitative Takeaways:
* **Feature Distinction + Imbalanced Rewards Synergy:** Ablations confirm that pre-training with normal samples, weighted contrastive representation learning, and imbalance-aware reinforcement rewards work synergistically—providing stronger stability and clearer inter-class separation than addressing sample imbalance alone.
* **Continual Convergence Without Synthetic Augmentation:** Constructing contrastive pairs directly from real operational samples avoids augmentation artifacts while stabilizing long-term Q-value convergence.
* **Cross-Disciplinary Applicability:** This **"Normal Pre-Training → Weighted Contrastive Encoder → Continual Imbalanced RL Agent"** paradigm is broadly applicable to **aerospace propulsion, gas turbines, industrial IoT streaming diagnostics, cybersecurity anomaly detection, and continually evolving imbalanced systems**.

---

## 🔗 Related Work in Our Group (PHM & Intelligent Diagnostics)

* **CUR-Estimator (Neurocomputing, 2025):** *CUR-Estimator: Towards reliable missing data imputation for aero-engine degradation process* — [Project Page & Free PDF](https://zhao62.github.io/CUR-Estimator/)
* **CAAN (Ships and Offshore Structures, 2026):** *Control-aware affine network: a novel framework for reliable fault diagnosis of marine diesel engines in dynamic maneuvers* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Affine-Network/)
* **CA-DANN (Transactions of the Institute of Measurement and Control, 2026):** *Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/)
* **TSRF (Measurement, 2025):** *Thermodynamic Simulation-assisted Random Forest: Towards explainable fault diagnosis of combustion chamber components of marine diesel engines* — [Project Page & Free PDF](https://zhao62.github.io/Thermodynamic-Simulation-Assisted-Random-Forest/)
* **SDTL (Journal of Power Sources, 2025):** *Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols* — [Project Page & Free PDF](https://zhao62.github.io/SDTL-Battery-SOH/)
* **BMSFormer (Energy, 2024):** *BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator* — [Project Page & Free PDF](https://zhao62.github.io/BMSFormer/)
* **RWE (IEEE TIM, 2022):** *Data Augmentation via Randomized Wavelet Expansion and Its Application in Few-Shot Fault Diagnosis of Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Randomized-Wavelet-Expansion/)
* **WPD (Advanced Engineering Informatics, 2022):** *Highly Imbalanced Fault Diagnosis of Mechanical Systems Based on Wavelet Packet Distortion and Convolutional Neural Networks* — [Project Page & Free PDF](https://zhao62.github.io/Wavelet-Packet-Distortion/)
* **EMR (Computers in Industry, 2022):** *Empirical Mode Reconstruction: Preserving Intrinsic Components in Data Augmentation for Intelligent Fault Diagnosis of Civil Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Empirical-Mode-Reconstruction/)
* **ResNet-APReLU (IEEE TIE, 2021):** *Deep Residual Networks With Adaptively Parametric Rectifier Linear Units for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Adaptively-Parametric-ReLU/)
* **DRSN (IEEE TII, 2020):** *Deep Residual Shrinkage Networks for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Deep-Residual-Shrinkage-Networks/)

---

## 📝 Citation

If you find CCRL or this paper helpful for your research, please consider citing:

```bibtex
@article{wu2025ccrl,
  title={Continual contrastive reinforcement learning: Towards stronger agent for environment-aware fault diagnosis of aero-engines through long-term optimization under highly imbalance scenarios},
  author={Wu, Haoze and Zhong, Shisheng and Zhao, Minghang and Fu, Xuyun and Zhang, Yongjian and Fu, Song},
  journal={Advanced Engineering Informatics},
  volume={65},
  pages={103297},
  year={2025},
  publisher={Elsevier},
  doi={10.1016/j.aei.2025.103297}
}
```

---

## 📬 Contact

For academic inquiries or full-text PDF requests for personal, non-commercial academic use, please feel free to contact the corresponding author: Minghang Zhao (`zhaomh@hit.edu.cn`). I am always happy to share a personal copy.

* **Google Scholar:** [Minghang Zhao's Google Scholar](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

**Topics:** `Continual Learning` · `Contrastive Learning` · `Reinforcement Learning` · `D3QN` · `Class Imbalance` · `Fault Diagnosis` · `Aero-Engine` · `PHM`
