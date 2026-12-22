# Telco Personalized Retention Strategy (End-to-End DS Experiment)

An end-to-end Data Science and Data Management case study simulating how a national telecom operator (**DigiTel**) can reduce churn among high-value prepaid customers (`ARPU >= Rp150,000`) while balancing operational costs, data governance, and privacy compliance (**UU PDP No. 27/2022**).

> **Disclaimer:** This project uses **100% locally generated synthetic data** (20,000 simulated profiles with `seed = 44`) and separate planning assumptions for the campaign cost-benefit simulation. No real customer data is used, and no actual SMS or calls are sent.

---

## Project Overview

1. **Governance & Data Quality:** Simulated cross-system identity resolution (`20,400 → 20,000` unique profiles), `+62` phone number standardization, duplicate removal, and anomaly handling (distinguishing valid `0 GB` usage from negative values and unit errors).
2. **Exploratory Data Analysis (EDA):** Identified usage drop (`>= 40%` drop correlates with `43.9%` churn) and low app engagement as the strongest churn signals.
3. **Churn Modeling:** Compared **Logistic Regression** vs. **Random Forest** (raw and Platt-calibrated) using a time-based split (June–September 2026 cohorts) to prevent data leakage, alongside regional false-positive auditing.
4. **3-Tier Retention Strategy & Unit Economics:** Mapped risk tiers to communication channels, designed an A/B test (`H+30` evaluation), and ran a cost-benefit and sensitivity analysis.
5. **Compliance (UU PDP):** Excluded sensitive attributes (religion, precise GPS, chat logs), separated role-based data access, and defined a customer-level working data deletion schedule (`H+37`).

---

## Key Results

### Model Evaluation (Test Set: 4,000 Synthetic Customers, Threshold 15%)
Logistic Regression was selected over Random Forest based on validation AUC-ROC (`0.789` vs. `0.776`) and Recall (`72.30%` vs. `65.54%`).

| Metric | Result | Business Interpretation |
| :--- | :--- | :--- |
| **Recall** | **68.79%** | Caught `443` out of `644` actual churners |
| **Precision** | **32.69%** | `443` true churners out of `1,355` flagged customers |
| **Accuracy** | **72.18%** | `2,887` correct predictions out of `4,000` |
| **AUC-ROC** | **0.781** | Strong ranking separation between churners and retained users |

**Top Churn Drivers (Permutation Importance):**
1. Usage Drop (`0.1276`)
2. App Active Days (`0.0574`)
3. Support Tickets (`0.0102`)

---

### Retention Strategy & Cost-Benefit Simulation
Risk tiers are mapped to action channels:
* **Low Risk (`< 15%`):** In-app reminder notification (no incentive).
* **Medium Risk (`15% – < 45%`):** Personalized SMS + one-time `Rp2,500` discount.
* **High Risk (`>= 45%`):** Direct call from CS (resolve open network tickets first before offering any promo).

Using a separate campaign simulation (`4,000` treatment vs. `4,000` control, `ARPU Rp240,000`, `10%` contribution margin):

| Channel (Risk Tier) | Participants (B) | Incremental Retained | Program Cost | Contribution Margin (10%) | Net Margin | ROI |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SMS (Medium)** | 3,400 | 136 | Rp2,720,000 | Rp3,264,000 | **+Rp544,000** | **+20.00%** |
| **Call (High)** | 600 | 48 | Rp1,560,000 | Rp1,152,000 | **-Rp408,000** | **-26.15%** |
| **Combined** | **4,000** | **184** | **Rp4,280,000** | **Rp4,416,000** | **+Rp136,000** | **+3.18%** |

**Business Recommendation:** Start with a limited **SMS pilot** for medium-risk customers rather than a full national rollout, while renegotiating direct call costs (break-even at `Rp1,320/call`) and prioritizing network ticket resolution for high-risk users.

---

## Repository Structure

* `Simulasi_Retensi_DigiTel.ipynb` — Reproducible Python simulation & evaluation notebook
* `README.md` — Project summary and documentation

---

## How to Run

No external dataset or credentials are required—all synthetic data is generated in-memory with a fixed random seed (`seed = 44`).

1. Clone this repository or open `Simulasi_Retensi_DigiTel.ipynb` in Jupyter / Google Colab.
2. Install required libraries:
   `pip install pandas numpy scipy scikit-learn matplotlib seaborn`
3. Run all cells from top to bottom.

*Tested on Python 3.12.16, NumPy 2.3.5, pandas 2.2.3, SciPy 1.17.0, and scikit-learn 1.8.0.*
