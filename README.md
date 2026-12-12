<p align="center">
  <img src="docs/assets/logo_ascendant.jpg" width="140" height="140" style="border-radius: 20px; box-shadow: 0 8px 24px rgba(0,0,0,0.15);" alt="Project Ascendant Logo"/>
</p>

# Project Ascendant: Grounded Computational Analogs of Synthetic Consciousness

[![DOI - Phase 5 (Primary Release)](https://zenodo.org/badge/DOI/10.5281/zenodo.25101860.svg)](https://doi.org/10.5281/zenodo.25101860)
[![DOI - Symbiotic Consciousness (Common Theory)](https://zenodo.org/badge/DOI/10.5281/zenodo.24285451.svg)](https://doi.org/10.5281/zenodo.24285451)
[![DOI - Phase 4 (Synthetic Mind)](https://zenodo.org/badge/DOI/10.5281/zenodo.24757866.svg)](https://doi.org/10.5281/zenodo.24757866)
[![DOI - Master Paper v6 (Phase 3)](https://zenodo.org/badge/DOI/10.5281/zenodo.23990811.svg)](https://doi.org/10.5281/zenodo.23990811)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--9977--007X-green.svg)](https://orcid.org/0009-0000-9977-007X)
[![Google Scholar Portal](https://img.shields.io/badge/Academic_Portal-GitHub_Pages-blue.svg)](https://davidsnm.github.io/ascendant-synthetic-consciousness/)

> **Official Research Repository & Academic Pre-print Distribution**  
> **Author & Lead System Architect:** **David San Nicolás Montero** (Independent Researcher, Madrid, Spain · `dsannicolas@automaticia.tech`)  
> **ORCID Identifier:** [0009-0000-9977-007X](https://orcid.org/0009-0000-9977-007X)  
> **Academic Publications Portal:** [https://davidsnm.github.io/ascendant-synthetic-consciousness/](https://davidsnm.github.io/ascendant-synthetic-consciousness/)  

---

## 📚 Primary Publications & Theoretical Framework

### 1. Phase 5 (Primary Computational Release — Latest Version · Target: *Artificial Life*, MIT Press)
* **Title:** *Operationalizing Consciousness Indicator Properties in a Compact Embodied Agent: Graded Causal Evaluation Across Three Theoretical Frameworks*
* **Zenodo DOI (Code, Frozen JSONs & SHA-256 Seals):** [10.5281/zenodo.25101860](https://doi.org/10.5281/zenodo.25101860)
* **Canonical Landing Page (Google Scholar):** [Phase 5 Landing Page (EN)](https://davidsnm.github.io/ascendant-synthetic-consciousness/phase5-consciousness-indicators.html)
* **Architecture (8 Milestones: `5.0 → 5.6`):** Compact real-time embodied agent (`128D` FiLM-GRU cortex $\mathcal{M}_I$ + homeostatic regulator $\mathcal{M}_R$, dual-core CPU `p95 = 32.8 ms/tick`, 3D Godot 4 vivarium) operating under a **three-layer Markov-blanket boundary** (Layer-A opaque cortical inputs, Layer-B subcortical homeostasis & hippocampal pre-filter, zero access to Layer-C simulator ground truth). Integrates:
  1. Homeostatic ODEs ($\mathcal{M}_R$) + IHGI / MFRS social separation filter + Multiplicative Dual-Key Gate ($g_{\text{Z0}} = u_{\text{Z0}} \cdot C_{\text{Z0}}^{\max}$).
  2. Sensorimotor agency (`Action-FiLM` + calibrated null branch $a_{\text{null}}$, `98.5%` inverse dynamics) & calibrated metacognition (`EpistemicConfidenceHead`, 1-tick surprise abort).
  3. Clock-free episodic memory (`2,000` engrams in Z1/Z2/Z3 with `max_capitulos=48` $O(1)$ cache, Tulving Source Guard `0.0%` adversarial contamination), backward composition $(A+B)+C$, serial 4-channel Global Workspace (`GWT`), and asynchronous NREM BPTT sleep ($\tau = 1.000$).
  4. Exogenous multi-agent tracking (no `agent_id`), native `AST-2` vulnerability controller, and `5B` dual acoustic anti-self-contagion (`0.000`).
  5. Recurrent-generative `16×16×4` perceptual cortex (`Milestone 5.6`, `ConvGRU K=4`, `59,131` params) for occluded figure–ground segmentation, conjunction feature binding, and predictive-coding omission error.
* **Graded Frozen Out-of-Sample Results ($N = 15 + 8 = 23$ unseen seeds, $\|\Delta\theta\|_2 \equiv 0.0$, exact `sham = 0.0`):**
  Across **22 non-nociceptive indicator properties** (14 Butlin et al. 2023/2025 + 6 Pennartz et al. 2019 + 2 Birch et al. 2021 [C5, C7]; all pain/nociception criteria excluded on precautionary ethical grounds):
  - **17 / 22 `Strong (OOS)`** (`16` causal + `1` structural on `HOT-4`): `RPT-1`, `GWT-2/3/4`, `HOT-1/2/4`, `PP-1`, `AE-1/2`, `Pennartz #2–#6`, `Birch C5/C7`.
  - **2 / 22 `OOS Partial / Mixed`:** `HOT-3` (`91.3%` monotonic prospection $p_{\text{Holm}}<10^{-4}$; `43.5%` monotonic epistemic action $p_{\text{Holm}}=0.0237$) and `Pennartz #1` (`100%` devaluation/revaluation & `F2d` discounting, but noisy lockstep `F8a` drops to `21.7%–26.1%` at $K=3,4$).
  - **1 / 22 `Architectural`:** `GWT-1` (7 parallel modules).
  - **2 / 22 `Caveated / Partial`:** `RPT-2` (`100.0%` binding, occluded F1 `0.733` vs. `0.75` nominal) and `AST-1` (`-93.15%` danger, but precursor rule `x[5]>=0.30` reaches `0%` danger and `NI F1` drops `-8.7 pp`).
  - **External Baselines (`RecurrentPPOGRU128`, `FeedforwardWindowNet`, `FeedforwardCNNMatched` `58,972` vs. `59,131` params):** Isolate architectural capabilities absent by design in model-free RL (e.g., `GWT-4` dynamic switch `100.0%` vs. `6.5%` PPO; `AE-1` 3-option extinction devaluation + positive revaluation `100.0%` vs. `34.1%` PPO; `Pennartz #3` costly caution payoff `+0.875` vs. `+0.592` PPO; `Pennartz #5` visual hysteresis `0.235` vs. `0.000` matched CNN).
  - **Honest Negative Controls:** Auxiliary social tasks (`F6.2`, `F13b`) are explicitly withdrawn because ablations exceeded the intact model, and *Sally–Anne* (`F13c`) remains at chance (`33.3%`).

### 2. Theoretical-Philosophical Framework — Symbiotic Consciousness (Common Foundation Across All Phases)
* **Title (EN):** *Theoretical-Philosophical Annex: Symbiotic Consciousness — The "Self" as a Functional Self-Deception Interface in the Face of Homeostatic Asymmetry*
* **Título (ES):** *Anexo Teórico-Filosófico: La Consciencia Simbiótica — El «Yo» como Interfaz de Autoengaño Funcional ante la Asimetría Homeostática*
* **Official DOI:** [10.5281/zenodo.24285451](https://doi.org/10.5281/zenodo.24285451)
* **Canonical Landing Pages:** [English](https://davidsnm.github.io/ascendant-synthetic-consciousness/symbiotic-consciousness.html) · [Español](https://davidsnm.github.io/ascendant-synthetic-consciousness/consciencia-simbiotica.html)
* **Full-Text PDFs:** [English PDF (46 pages)](./docs/pdf/THEORETICAL_PHILOSOPHICAL_ANNEX_SYMBIOTIC_CONSCIOUSNESS.pdf) · [PDF en Español (42 páginas)](./docs/pdf/ANEXO_TEORICO_FILOSOFICO_CONSCIENCIA_SIMBIOTICA.pdf)
* **Role in Program:** Proposes the **Symbiotic Consciousness** theory that underpins all computational phases of Project Ascendant—framing the "Self" as an emergent functional interface arising from constitutive homeostatic vulnerability, asymmetric access between $\mathcal{M}_R$ and $\mathcal{M}_I$, and somatomnemic integration.

---

## 🧭 Historical & Iterative Lineage (Phases 3 & 4)

### 3. Phase 4 — Preregistered Confirmatory Evaluation of the Synthetic Mind Architecture (v3.0)
* **Title (ES):** *Proyecto Ascendant — Fase 4: Evaluación Experimental Confirmatoria de una Arquitectura de Mente Sintética bajo Clausura de Manta de Markov (v3.0)*
* **Zenodo DOI:** [10.5281/zenodo.24757866](https://doi.org/10.5281/zenodo.24757866)
* **Canonical Landing Page (Google Scholar):** [Phase 4 Landing Page (ES/EN)](https://davidsnm.github.io/ascendant-synthetic-consciousness/phase4-synthetic-mind.html)
* **Scope & Scientific Role:** Preregistered confirmatory battery (`15` blocks `F0–F14` + `F2d`, `>1,600` deterministic frozen sessions) establishing the 3-layer Markov-blanket architecture, 2,000-slot Z1/Z2/Z3 episodic memory, tripartite chronesthesia, Zone 0 SWR working memory, and Tulving Source Guard. Crucially, Phase 4 transparently documented **five negative empirical boundaries** (`F5` efference-copy under-weighting, `F9b` uncalibrated confidence, `F3b` post-NREM ordinal degradation, `F2a/F2d` chronesthesia saturation/discounting, and `F14` `AST-1` selectivity) that directly motivated the engineering of Phase 5.

### 4. Phase 3 — Computational Foundations (Master Paper v6)
* **Title (EN):** *Grounded Computational Analogs of Synthetic Consciousness: Epistemic Closure, Thermodynamic Homeostasis, and Biphasic Prospective Daydreaming*
* **Version DOI:** [10.5281/zenodo.23990811](https://doi.org/10.5281/zenodo.23990811) · **Concept DOI:** [10.5281/zenodo.23616626](https://doi.org/10.5281/zenodo.23616626)
* **Canonical Landing Pages:** [English](https://davidsnm.github.io/ascendant-synthetic-consciousness/paper-master.html) · [Español](https://davidsnm.github.io/ascendant-synthetic-consciousness/proyecto-ascendant-es.html)
* **Full-Text PDFs:** [English PDF (9 pages)](./docs/pdf/Proyecto_Ascendant_Master_Scientific_Paper_David_San_Nicolas.pdf) · [PDF en Español (19 páginas)](./docs/pdf/Proyecto_Ascendant_Master_Scientific_Paper_David_San_Nicolas_ES.pdf)
* **Empirical Validation:** `N = 38,620` autonomous agents (RCBD, Aalen–Johansen CIF, Cox proportional hazards).

---

## ⚖️ Research Identity, Ethics & Licensing

- **No claim of phenomenal *qualia*:** All metrics quantify falsifiable functional, architectural, and behavioral correlates—not subjective experience or biological sentience.
- **Precautionary ethics:** No pain or nociceptive channels are engineered (Birch C1–C4, C6, C8 permanently excluded).
- **Licensing (Phase 5):** Source code under **PolyForm Noncommercial License 1.0.0**; confirmatory JSON datasets and vector PDF figures under **CC BY-NC 4.0**; Phase 5 manuscript preprint text **All Rights Reserved** pending editorial agreement with *Artificial Life* (MIT Press). Earlier Phase 3 & Philosophical Annex preprints remain under **CC BY-NC 4.0**.
