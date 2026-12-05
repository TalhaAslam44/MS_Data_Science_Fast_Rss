# 🎓 Thesis II — HVPF: Implementation, Experiments & Final Thesis

**Robust Video Source Provenance: Distinguishing Synthetic vs. Organic Sensor Noise to Counter Anti-Forensic Injection Attacks**

**Talha Aslam** (24I-8067) · MS Data Science · FAST NUCES Islamabad · December 2026
**Supervisor:** Dr. Hasan Mujtaba · **Co-Supervisor:** Dr. Muhammad Ishtiaq

---

## 📂 Files

| File | Description |
|---|---|
| [`Final_Thesis.pdf`](Final_Thesis.pdf) | Complete MS thesis (83 pages) |
| [`Thesis_2_Presentation.pptx`](Thesis_2_Presentation.pptx) | Thesis II presentation: background, objectives, method, framework, results |

---

## 🧠 Hybrid Video Provenance Framework (HVPF)

The standard forensic check, a **PCE score** against the claimed camera's PRNU fingerprint, only asks whether the fingerprint is present. HVPF also asks **whether the noise is genuine**.

```
 Video clip ──► Frames & noise residuals
                     │
     ┌───────────────┼──────────────────────────────┐
     ▼               ▼               ▼              ▼
 PRNU evidence   Noiseprint++   Temporal noise   Residual / FFT
 (camera-        statistics     consistency      statistics
  calibrated)                                        │
     └───────┬───────┴───────┬───────┘   Vision Transformer
             ▼               ▼            on noise residuals
      5 feature models ──────┴──────────────┘
             │
             ▼
   Reliability-aware stacking fusion
             │
             ▼
   Three-zone decision:  ✅ accept · ❔ inconclusive (refer to examiner) · ❌ accuse
```

**Three classes**
- **Organic:** genuine camera video, including re-encoded and WhatsApp/YouTube-shared copies
- **Manipulated:** PRNU removal, PRNU injection and denoising attacks at several strengths
- **Synthetic:** AI-generated video, including AI video with a real camera's PRNU injected

## 📊 Benchmark

- **46,799 video clips** from **124 cameras and phones** (VISION, Video-ACID, FloreView) and **12 AI video generators**
- Evaluated with 5-fold cross-validation on **camera models never seen in training** (42,083 clips, 79 cameras), plus two fully held-out datasets (FloreView, GenBuster)

## 🏆 Key Results

| Result | Value |
|---|---|
| Macro F1 (unseen cameras) | **0.842 ± 0.010** |
| AUC: genuine vs not genuine (unseen cameras) | **0.921** (PCE rule: 0.552) |
| AUC on held-out FloreView / GenBuster | **0.920 / 0.987** |
| Forged-fingerprint videos accepted | PCE rule **95.8–98.5%** → HVPF **0.0–0.3%** |
| Three-class F1, unseen phones & generators | **0.800** (PDC-ViT: 0.551) |
| HVPF+ (adds EfficientNet-B4 + DINOv2 to the fusion) | F1 0.849 / 0.943 / 0.812 on the three tests |
| Calibration (expected calibration error) | **0.009** |
| Error after referring the 30% least-confident clips | 17.6% → **7.0%** |
| Adaptive attack, robust variant HVPF-R | usable forgeries 49.1% → **3.6%** |
| Source camera identification (PRNU + ViT) | **94.9%** Video-ACID · **90.1%** FloreView |

HVPF is significantly better (camera-level paired bootstrap, p ≤ 0.001) than EfficientNet-B4, a UnivFD-style CLIP detector, a DINOv2 probe, PDC-ViT, MISLnet and ReStraV, all trained on the same clips and splits. An ablation study shows that the hybrid design and the camera-calibrated PRNU account for most of the gains.

**Keywords:** video forensics · PRNU · source camera attribution · anti-forensics · fingerprint injection · AI-generated video · Vision Transformer · uncertainty

⬅️ Earlier work: [Thesis I](../Thesis_1/)
