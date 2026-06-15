<div align="center">

# 🧠 OHBM 2026 — Virtual Poster Booth

### Yuetong Yu · University of British Columbia

**Presenting remotely.** I'm unable to attend OHBM 2026 in person, so this page serves as my virtual booth.
Browse both posters below, read the summaries, and **[reach out with questions](#-lets-talk)** — I'd love to discuss the work.

📧 [yuyt1998@gmail.com](mailto:yuyt1998@gmail.com) · 🎓 [Google Scholar](https://scholar.google.com/citations?user=cXPb9C8AAAAJ&hl=en) · 💼 [LinkedIn](https://www.linkedin.com/in/yuetong-jordan-yu/) · 𝕏 [X](https://x.com/YU_Yue_Tong)

</div>

---

## 👋 About Me

<img src="assets/bio_photo.png" alt="Yuetong Yu" align="right" width="190" style="border-radius:8px; margin-left:20px;">

I'm **Yuetong Yu**, a **PhD candidate in Bioinformatics** at the **University of British Columbia**, supervised by **[Dr. Sophia Frangou](https://psychiatry.ubc.ca/sophia-frangou/)** - Professor and President's Excellence Chair in Brain Health at the University of British Columbia and Professor of Psychiatry at the Icahn School of Medicine at Mount Sinai.

My research sits at the intersection of **machine learning**, **neuroimaging**, **computational psychiatry**, and **AI**.

The two studies I'm presenting at OHBM 2026 both focus on **data-driven subtyping of psychiatric disorders from structural neuroimaging**:

- the **original research**, *Dataset Properties Shape the Success of Neuroimaging-Based Patient Stratification: A Benchmarking Analysis Across Clustering Algorithms*;
- the **review**, *Subtyping Schizophrenia Using Brain Imaging: A Critical Appraisal of Clustering-Based Models* 

together asking, from two complementary angles, how much we can actually trust neuroimaging-based patient stratification.

---

## 📌 Posters at a Glance

| # | Poster | Type | Links |
|---|--------|------|-------|
| **0627** | **Subtyping Schizophrenia Using Brain Imaging: A Critical Appraisal of Clustering-Based Models** | Systematic review · *Biological Psychiatry: Global Open Science* (2026) | [📄 Poster](2026_OHBM_poster_0627.pdf) · [🔗 DOI](https://doi.org/10.1016/j.bpsgos.2026.100745) |
| **2316** | **Dataset Properties Shape the Success of Neuroimaging-Based Patient Stratification: A Benchmarking Analysis Across Clustering Algorithms** | Benchmarking study · arXiv (2025) | [📄 Poster](2026_OHBM_poster_2316.pdf) · [🔗 DOI](https://doi.org/10.48550/arXiv.2503.12066) |

---

## 🧩 Poster 0627 — Subtyping Schizophrenia Using Brain Imaging

> **A Critical Appraisal of Clustering-Based Models**
> **Yuetong Yu**, Ruiyang Ge, Sophia Frangou
> *Biological Psychiatry: Global Open Science* (2026) · DOI: [10.1016/j.bpsgos.2026.100745](https://doi.org/10.1016/j.bpsgos.2026.100745)

**TL;DR** — A systematic review of 10 years of schizophrenia clustering studies. Clustering *reliably* detects neuroanatomical heterogeneity, but the subtypes it finds **rarely reproduce across studies and rarely map onto clinical differences** — raising doubt about whether current neuroimaging features can define biologically meaningful subtypes of schizophrenia.

<details>
<summary><b>📖 Read the full summary</b></summary>

**Background**
- Biological subtyping aims to replace symptom-based taxonomies with classifications grounded in measurable biological features.
- Schizophrenia is a prototypically heterogeneous syndrome, and neuroimaging is the most extensively used modality in efforts to find biological subtypes.
- Growing large-scale datasets and standardized preprocessing have made neuroimaging a central data source for subtyping.

**Objective**
- Synthesize clustering studies that assign each patient to a brain-based subgroup, restricted to **structural neuroimaging inputs only**, to test whether brain features *alone* yield reproducible, clinically meaningful subgroups.

**Methods**
- Systematic review of peer-reviewed studies published **January 2015 – December 2024** applying data-driven clustering to neuroimaging in schizophrenia and spectrum disorders.
- **Inclusion:** individual-level subtype assignment; structural-neuroimaging-only inputs; explicit reporting of subtype number and characteristics.
- **Exclusion:** transdiagnostic studies, case-control-only classification, non-imaging inputs, and feature-level clustering without individual subtypes.

**Results**
- **18 studies** met inclusion criteria; input features and algorithms varied widely.
- Three broad neuroanatomical patterns emerged: **widespread**, **regional**, and **preserved** abnormality profiles.
- Specific implicated regions varied considerably; **no subtype profile was consistently reproduced**.
- Few studies reported subtype–clinical associations; when present, more widespread structural abnormality tended to track higher symptom severity.
- Validation was uneven — internal stability was addressed far more often than external or longitudinal validation. Most studies were modest in scale (only one ≈4,000 patients).

**Conclusion**
- Clustering reliably detects heterogeneity, but subtypes show **limited reproducibility and little clinical differentiation**.
- The absence of anatomically consistent *and* clinically differentiated subtypes suggests symptom/severity/course heterogeneity may not map onto separable morphometric processes.
- Advancing the field will require **larger, harmonised datasets, standardised pipelines, and rigorous external and longitudinal validation.**

</details>

<div align="center">
<a href="2026_OHBM_poster_0627.pdf">
<img src="assets/poster_schizophrenia_subtyping.png" alt="Poster 0627 — Subtyping Schizophrenia Using Brain Imaging" width="80%">
</a>
<br><em>Click the image to open the full-resolution PDF.</em>
</div>

---

## 🧪 Poster 2316 — Dataset Properties Shape the Success of Patient Stratification

> **A Benchmarking Analysis Across Clustering Algorithms**
> **Yuetong Yu**, Ruiyang Ge, Ilker Hacihaliloglu, Alexander Rauscher, Roger Tam, Sophia Frangou
> arXiv preprint (2025) · DOI: [10.48550/arXiv.2503.12066](https://doi.org/10.48550/arXiv.2503.12066)

**TL;DR** — Using five controlled **synthetic** brain-morphometry datasets, we benchmark four popular stratification algorithms (HYDRA, SmileGAN, SurrealGAN, SuStaIn). The headline result: **the statistical properties of the data drive success more than the choice of algorithm.** Well-separated clusters are recovered by everything; subtle or overlapping structure breaks all of them.

<details>
<summary><b>📖 Read the full summary</b></summary>

**Background**
- ML algorithms are widely used to identify patient subtypes, but results are inconsistent across studies.
- Inconsistencies are usually blamed on algorithmic limitations — yet an overlooked factor is the **statistical properties of the input data**.

**Objective**
- Quantify how data patterns contribute to algorithm performance, using synthetic brain-morphometry data as a controlled exemplar.

**Algorithms benchmarked**
1. **HYDRA** — semi-supervised, non-linear clustering via a convex polytope of linear classifiers separating patients from controls.
2. **SmileGAN** — GAN-based semi-supervised clustering that learns patient-specific differences from controls.
3. **SurrealGAN** — GAN-based representation learning extracting R-indices that capture disease-related deviations.
4. **SuStaIn** — unsupervised event-based model inferring temporal progression subtypes from cross-sectional data.

**Data — five synthetic datasets (Syn1–Syn5)**
- **Syn1 / Syn2:** pseudo-patient data forming three clusters (Syn1: 1,200 participants, 145 variables; Syn2: 1,500 participants, 100 variables).
- **Syn3–Syn5:** generated from real Human Connectome Project data (n = 1,108); 508 reference participants + 600 pseudo-patients with 3–6 clusters, 150 anatomical (FreeSurfer) variables each. Syn3 = monotonic increase, Syn4 = monotonic decrease, Syn5 = mixed changes.

**Results**
- **HYDRA:** 0.99 (Syn1), 0.52 (Syn2); 0.45–0.99 elsewhere — inconsistencies not fully explained by data distribution.
- **SmileGAN:** 0.99 (Syn1), 0.61 (Syn2); 0.37–0.99 range; best on equal-size 2-cluster cases, degrades with complexity.
- **SurrealGAN:** 0.97 (Syn1), 0.83 (Syn2); 0.38–0.99 range; strongest overall but struggles on the mixed-change Syn5.
- **SuStaIn:** could not process >17 variables and failed to converge on these high-dimensional synthetic datasets.

**Conclusion**
- **Dataset characteristics influence performance more than algorithmic design.**
- Rigorous validation on synthetic data should precede real-world application.
- The lesson extends beyond neuroimaging to ML applications across biomedical research.

</details>

<div align="center">
<a href="2026_OHBM_poster_2316.pdf">
<img src="assets/poster_dataset_properties.png" alt="Poster 2316 — Dataset Properties Shape the Success of Patient Stratification" width="80%">
</a>
<br><em>Click the image to open the full-resolution PDF.</em>
</div>

---

## 💬 Let's Talk

Since I'm presenting remotely, I'm especially keen to hear from you:

- 📧 **Email:** [yuyt1998@gmail.com](mailto:yuyt1998@gmail.com)
- 🎓 **Google Scholar:** [Yuetong Yu](https://scholar.google.com/citations?user=cXPb9C8AAAAJ&hl=en)
- 💼 **LinkedIn:** [yuetong-jordan-yu](https://www.linkedin.com/in/yuetong-jordan-yu/)
- 𝕏 **X / Twitter:** [@YU_Yue_Tong](https://x.com/YU_Yue_Tong)

**Questions or discussion?** Please **[email me](mailto:yuyt1998@gmail.com)** — I'll respond directly.

If your work touches **patient stratification, neuroimaging-based subtyping, or benchmarking of clustering methods**, I'd genuinely welcome the conversation.

---

## 📚 Cite These Works

<details>
<summary><b>BibTeX</b></summary>

```bibtex
@article{yu2026subtyping,
  title   = {Subtyping Schizophrenia Using Brain Imaging: A Critical Appraisal of Clustering-Based Models},
  author  = {Yu, Yuetong and Ge, Ruiyang and Frangou, Sophia},
  journal = {Biological Psychiatry: Global Open Science},
  year    = {2026},
  doi     = {10.1016/j.bpsgos.2026.100745}
}

@article{yu2025dataset,
  title   = {Dataset Properties Shape the Success of Neuroimaging-Based Patient Stratification: A Benchmarking Analysis Across Clustering Algorithms},
  author  = {Yu, Yuetong and Ge, Ruiyang and Hacihaliloglu, Ilker and Rauscher, Alexander and Tam, Roger and Frangou, Sophia},
  journal = {arXiv preprint arXiv:2503.12066},
  year    = {2025},
  doi     = {10.48550/arXiv.2503.12066}
}
```

</details>

<div align="center">
<sub>Built for OHBM 2026 · Djavad Mowafaghian Centre for Brain Health, University of British Columbia</sub>
</div>
