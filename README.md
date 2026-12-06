# Solvency II: Basic SCR of a unit-linked life policy

Group project for the *Insurance and Econometrics* course of the MSc in Mathematical Engineering
(Quantitative Finance), Politecnico di Milano, academic year 2023/2024.

Authors: Noé Debrois and Vincent Haïk Karakoseian ([Vincent-Hayk](https://github.com/Vincent-Hayk)) · Group 15

## The problem

A simplified insurer sells a whole-life, unit-linked policy to a single model point (male, aged 60).

- **Assets:** one fund, 80% equity and 20% property (EEA-listed, no dividends), simulated with risk-neutral
  GBMs (σ = 20% and 10%) under a time-varying risk-free rate. Initial value: the premium, €100,000.
- **Liabilities:** on death, the maximum of the premium and the fund value; on lapse, the fund value minus a €20
  penalty. Regular deduction of 2.20%, trail commission of 1.40%.
- **Assumptions:** SI2022 mortality table, flat 15% annual lapse rate, €50 yearly expenses indexed on inflation,
  EIOPA risk-free curve for Italy without volatility adjustment (31 March 2024).

## What we computed

1. **Basic Solvency Capital Requirement with the standard formula, in Python.** Monte Carlo simulation of
   the fund, best-estimate liabilities under each Solvency II shock (interest rate up and down, equity,
   property, mortality, lapse up/down/mass, expenses), then aggregation with the standard correlation
   matrices. Result: **BSCR ≈ €4,527**, about 5% of the invested premium.
2. **The same calculation as a deterministic projection in Excel**, which lands very close to the
   stochastic result. For the base case we also computed:
   - the Macaulay duration of the liabilities;
   - the present value of future profits (PVFP);
   - the leakage check MVA = BEL + PVFP;
   - a proxy check of the PVFP.
3. **Open questions:** the effect of a ±100 bp parallel shift of the rate curve on each component of the best
   estimate liabilities, and the effect of an older insured or of separate male and female model points.

The full write-up is in [`Final Documents/GROUP_15_SII_project.pdf`](Final%20Documents/GROUP_15_SII_project.pdf).

## Repository layout

| Path | Content |
|:--|:--|
| `Final Documents/` | Report (PDF), final Excel model, stochastic simulation notebook (and its PDF export), results |
| `*Q1.py` | Building blocks: death, lapse, mass lapse, commission and expense cash flows |
| `Shock *.py` | One script per shock: interest rate up/down, equity, property, mortality |
| `Q1_2.ipynb`, `Merge_Assets_Liabilities_2*.ipynb` | Assets/liabilities projection and SCR aggregation |
| `Development/` | Earlier working notebooks, February 2024 EIOPA curve, EIOPA Smith–Wilson extrapolation tool |
| `EIOPA_RFR_20240331_Term_Structures.xlsx`, `LT_*.xlsx` | Input data: EIOPA risk-free curves (31 March 2024) and Italian life tables |

## Data sources

- Risk-free rates: [EIOPA risk-free interest rate term structures](https://www.eiopa.europa.eu/tools-and-data/risk-free-interest-rate-term-structures_en).
- Mortality: ISTAT life tables (Italy).

## Running it

Python 3 with `numpy`, `pandas`, `matplotlib` and `openpyxl`. Run the scripts or notebooks from the repository root
so the relative paths to the Excel inputs resolve.
