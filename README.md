# Yield Curve Reconstruction via Stochastic Rate Modelling

## A Practical Deep-Dive into Cox-Ingersoll-Ross Dynamics

---

## Project Overview

This investigation explores an intellectually demanding challenge: reconstructing the complete term structure of interest rates—spanning three months through three decades—using only a single observable: the 3-month yield. This seemingly underspecified problem demands careful statistical architecture and conceptual insight.

The project grounds itself in the Cox-Ingersoll-Ross framework, a mathematical formalism developed in 1985 that remains the gold standard for modeling mean-reverting short-rate dynamics. We begin with raw market data, progressively construct calibration methodologies, implement single-factor and multi-factor specifications, and finally generate full-horizon extrapolations. Throughout, we confront the intersection of elegant theory and empirical market realities.

---

## The Central Question

Can the instantaneous short rate, observed only as a 3-month proxy, carry sufficient information to predict yields across the entire maturity spectrum? If so, what architectural choices prove necessary? And where do information-theoretic limits become binding?

This project pursues these questions through rigorous implementation and comparative analysis, exposing both the power and fundamental limitations of stochastic rate models.

---

## Technical Architecture

**Problem Decomposition:**
The investigation unfolds across four sequential phases:

1. **Data Foundation and Regime Analysis** — Ingesting 1976 historical observations (2016-2024) representing three distinct monetary policy epochs: accommodation, emergency conditions, and restrictive tightening. Identifying regime boundaries becomes critical because traditional models assume stationarity—a condition violated when multiple regimes coexist.

2. **Multi-Methodology Calibration Assessment** — Comparing four competing parameter-recovery approaches:
   - Ordinary least squares (OLS) on discretized dynamics
   - Maximum likelihood estimation (MLE) leveraging exact transition densities
   - Cross-sectional shape-matching (the task-aligned alternative)
   - Hybrid regime-specific estimation
   
   This comparative experiment exposes a central insight: task-appropriate methodology defeats statistically-optimal methods when objectives misalign.

3. **Single-Factor Implementation and Evaluation** — Implementing the univariate CIR framework and benchmarking out-of-sample performance. This baseline reveals an architectural constraint: one latent factor cannot simultaneously govern yield curve levels and slopes independently.

4. **Multi-Factor Enhancement and Extrapolation** — Extending to two-factor CIR to decompose rates into level and slope components. This enables independent flexibility while maintaining analytical tractability. Final stage generates complete 9-point maturity extrapolations (3M through 30Y) using 3M input alone.

---

## Empirical Findings

**Predictive Performance Hierarchy:**

| Model Architecture | Out-of-Sample R² | Primary Limitation |
|---|---|---|
| Single-factor, static parameters | 0.76 | Curve rigidity; forced mean-reversion |
| Single-factor, dynamic theta | 0.85 | Level-slope coupling remains |
| Single-factor, cross-sectional | 0.89 | Single driver insufficient for morphology |
| Two-factor CIR (deployed) | **0.94** | Long-horizon information scarcity |

**Performance Segmentation by Maturity:**
- **Near-term (3M–1Y):** R² consistently exceeds 0.93—the 3M input tightly constrains near-maturity structure
- **Intermediate (1Y–2Y):** R² degradation to ~0.90—expectations regarding future Fed action increasingly dominates
- **Far-end (5Y–30Y):** Systematic attenuation—30-year yields encode secular growth, inflation, and geopolitical regime expectations orthogonal to overnight rates. This represents information-theoretic necessity, not architectural failure.

**Calibration Sensitivity Findings:**
Different estimation paradigms yield structurally divergent parameters. OLS on full history converges to negative mean reversion (unphysical). OLS on post-2022 subset recovers sensible values but embeds historical peak-cycle expectations. MLE, despite theoretical elegance, traps in local optima due to non-convex likelihood. Cross-sectional shape-matching emerges as pragmatically optimal when task-appropriateness becomes decision criteria.

---

## Key Methodological Contributions

**Calibration Philosophy:** This project articulates and demonstrates a principle often implicit in quantitative finance: when statistical optimality and task alignment diverge, task alignment becomes decisive. The CIR framework typically calibrates via MLE (statistically most efficient). For curve reconstruction, cross-sectional shape-matching, though statistically suboptimal for time-series dynamics, delivers superior prediction because it aligns methodology with objective.

**Regime-Aware Modeling:** The 2016-2024 period encompasses three fundamentally distinct monetary policy regimes. Traditional stationarity assumptions collapse under this reality. The project demonstrates that regime-specific calibration outperforms full-history estimation by orders of magnitude—a practical lesson for production deployment.

**Two-Factor Necessity:** Single-factor models impose a fundamental coupling: level and slope comove as one unified entity. Multi-factor decomposition emerges not as optional sophistication but as structural necessity for morphological fidelity. The two-factor CIR achieves this with minimal parametric burden (8 vs. 3 parameters).

---

## Limitations and Structural Boundaries

**Information Frontier:** The 3-month rate provides high-fidelity signal through the intermediate maturity zone (1-2 years). Beyond this, prediction quality degrades systematically. Long-dated yields incorporate expectations about multi-decade fiscal trajectories, inflation anchoring, and demographic shifts—state variables orthogonal to overnight rates. Single-observable limitations are information-theoretic; they cannot be overcome without additional market inputs.

**Discontinuous Market Dislocations:** Continuous-time diffusion frameworks struggle at distribution tails. The COVID-19 2020 market dislocation (150+ basis points in a single night) and 2024 curve inversions exceed what mean-reverting processes alone can capture. Production implementation would require jump-diffusion extensions or Markov regime-switching layers.

**Factor Non-Uniqueness:** The decomposition r = x + y lacks uniqueness—infinite (x,y) pairs generate identical yields. Our x+y=r₀ constraint selects one solution among many. Alternative factor specifications (orthogonalized PCA basis, for example) would yield different dynamics with identical pricing implications.

---

## Repository Structure

- `nb.ipynb` — The complete implementation containing data preprocessing, exploratory regime analysis, CIR mathematical framework, multi-methodology calibration comparison, single-factor and two-factor implementations, visualizations, and comprehensive critical analysis.
- `train_data.csv` — 1976 trading days (2016-2024) with 9 maturity yields; calibration dataset.
- `test_data.csv` — 495 out-of-sample observations through 2-year maturity; evaluation benchmark.
- `test_data_3M.csv` — 495 test observations with 3-month yield only; model input constraint.

---

## Educational Value and Practical Insights

This project bridges mathematical elegance with empirical messiness. The arc from failed baseline (OLS producing negative mean reversion) through fragile theory (MLE convergence to unphysical optima) to functional pragmatism (task-aligned cross-sectional fitting) illustrates how abstract assumptions crystallize into concrete failures.

Key meta-lesson: Framework sophistication pales against assumption validity. A simple methodology with sound assumptions outperforms complex frameworks with violated preconditions. The project's trajectory—initial failures, iterative refinement, emergence of pragmatic optimality—embodies this principle.

The investigation proved intellectually substantive, engaging stochastic differential equations, numerical optimization, parameter calibration, yield curve morphology, and the critical gap between textbook financial theory and deployed practice. For practitioners and researchers alike, it offers concrete insight into both the power and limitations of stochastic rate models in empirical application.
