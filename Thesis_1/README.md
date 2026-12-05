# 📝 Thesis I — Proposal, Literature Review & Methodology

**Robust Video Source Provenance: Distinguishing Synthetic vs. Organic Sensor Noise to Counter Anti-Forensic Injection Attacks**

**Talha Aslam** (24I-8067) · MS Data Science · FAST NUCES Islamabad
**Supervisor:** Dr. Hassan Mujtaba · **Co-Supervisor:** Dr. Muhammad Ishtiaq

---

## 📂 Files

| File | Description |
|---|---|
| [`Thesis_Proposal.pdf`](Thesis_Proposal.pdf) | MS thesis proposal: background, literature review, research gap, problem statement, datasets, evaluation metrics |
| [`Proposal_Defense_Presentation.pptx`](Proposal_Defense_Presentation.pptx) | Proposal defence slides (20 slides) with literature table, research questions, methodology and baseline reproductions |
| [`Thesis_1_Report.pdf`](Thesis_1_Report.pdf) | Thesis I report (June 2026): systematic literature review, gap analysis, mathematical formulation of the proposed framework |

---

## ❓ Problem

Video source attribution relies on **PRNU (Photo-Response Non-Uniformity)**, the unique sensor-noise fingerprint every camera leaves in its output. PRNU-based systems check *whether* a camera's fingerprint is present, but **not whether that noise is genuine**. An attacker can remove the fingerprint, copy one camera's fingerprint into another camera's video, or inject it into an AI-generated video, and the classical correlation test is fooled.

## 🎯 Research Objectives

1. Analyse PRNU behaviour in genuine videos under normal processing (compression, resizing, re-encoding)
2. Model synthetic and injected sensor-noise attacks
3. Identify features that separate organic from synthetic/injected noise
4. Design a hybrid **PRNU + ML/DL** framework for video provenance
5. Evaluate robustness under compression and social-media processing

## 🔬 What Thesis I Covers

- **Systematic Literature Review** — sensor pattern noise, hybrid noise + deep-learning forensics, video source attribution, anti-forensic attacks
- **Gap analysis** — (1) PRNU identifies the camera but not whether the noise is real, (2) most work is image-based, not video, (3) source attribution and synthetic-media detection are solved separately
- **Proposed methodology** — noise-residual extraction, PRNU fingerprint estimation, PCE correlation, Noiseprint similarity, temporal sensor-noise consistency, a unified feature representation and a Transformer classifier with three classes (organic / manipulated / synthetic)
- **Datasets** — VISION, PRNU-Bench (2025), Dresden Image Database
- **Metrics** — APCER, BPCER, ACER, EER, AUC-ROC, accuracy, precision, recall, F1
- **Baseline reproductions** — PRNU-Bench (Croitoru et al., 2025) and PRNU + Noiseprint (Cozzolino et al., 2020) on an 8-camera subset

➡️ Continued in [Thesis II](../Thesis_2/)
