# 🏦 Tesla (TSLA) — LBO Analysis

> Leveraged Buyout (LBO) analysis of Tesla, Inc. modeling a 5-year private equity hold period (2026–2031), including debt structure, debt schedule, exit valuation, IRR and MOIC across three scenarios.

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python) ![pandas](https://img.shields.io/badge/pandas-2.0-150458?logo=pandas) ![numpy](https://img.shields.io/badge/numpy-statistical-013243?logo=numpy) ![Status](https://img.shields.io/badge/status-completed-brightgreen)

---

## 📌 Project Overview

This project builds a complete LBO model for Tesla, Inc. (NASDAQ: TSLA), simulating a private equity acquisition in 2026 with a planned exit in 2031. The model covers entry valuation, debt financing structure, annual debt schedule, free cash flow projections, and exit returns across Bear, Base, and Bull scenarios.

**Key Questions:**
- Can Tesla support a leveraged buyout given its current EBITDA and cash position?
- What IRR and MOIC can a PE sponsor expect under different exit multiples?
- How does the debt paydown progress over the 5-year hold period?

---

## 🔍 Key Findings

| Metric | Value |
|---|---|
| 📅 Hold Period | 2026 → 2031 (5 years) |
| 🏷️ Entry EV/EBITDA | 12.0x |
| 🏷️ Entry EV | $194.3B |
| 💼 PE Equity (net) | $62.7B |
| 💳 Total Debt | $116.6B |
| 📊 Debt/EBITDA | 7.8x |
| 💸 Blended Interest Rate | 7.40% |

### Returns Summary

| Scenario | Exit Multiple | Exit EV | MOIC | IRR |
|---|---|---|---|---|
| 🐻 Bear | 10x | $357.6B | 4.00x | **31.9%** |
| 📊 Base | 12x | $429.1B | 5.14x | **38.7%** |
| 🐂 Bull | 15x | $536.4B | 6.85x | **46.9%** |

> **Conclusion:** All three scenarios comfortably exceed the typical PE hurdle rate of 20% IRR and 2.0x MOIC, driven by Tesla's strong EBITDA growth trajectory. However, the high entry price ($194B EV) and early-year negative FCF (2026–2027) make this a high-risk, high-reward transaction.

---

## 🧮 Model Methodology

| Step | Description |
|---|---|
| 1. Entry Valuation | 12x EV/EBITDA on 2025 EBITDA ($14.94B) |
| 2. Cash Sweep | Tesla net cash ($15B) reduces equity requirement |
| 3. Debt Structure | 60% debt / 40% equity split |
| 4. Debt Tranches | Senior Secured (70% @ 6.5%) + Subordinated (30% @ 9.5%) |
| 5. Revenue Projection | 18% CAGR, 16% EBITDA margin |
| 6. Debt Schedule | Annual FCF → 70% allocated to debt repayment |
| 7. Exit Valuation | 3 scenarios: 10x / 12x / 15x exit EBITDA multiple |
| 8. Returns | MOIC = Exit Equity / Entry Equity · IRR = MOIC^(1/5) − 1 |

---

## 📊 Visualizations

### Financial Analysis — Revenue, EBITDA, FCF & Debt Paydown
![LBO Part 1](tesla_lbo_part1.png)

### Returns Analysis — IRR, MOIC & Equity Bridge
![LBO Part 2](tesla_lbo_part2.png)

---

## 🧾 Key Assumptions

| Assumption | Value |
|---|---|
| Entry Year | 2026 |
| Exit Year | 2031 |
| Hold Period | 5 years |
| Entry EV/EBITDA | 12.0x |
| 2025 EBITDA | $14.94B |
| Revenue CAGR | 18% |
| EBITDA Margin | 16% |
| Tax Rate | 21% |
| CapEx / Revenue | 8% |
| Senior Debt Rate | 6.5% |
| Subordinated Rate | 9.5% |
| Debt/Total Capital | 60% |
| FCF → Debt Repayment | 70% |

---

## ⚠️ Key Risks

| Risk | Detail |
|---|---|
| 💸 High Leverage | Debt/EBITDA 7.8x — aggressive structure |
| 📉 Negative FCF | First 2 years FCF negative due to interest burden |
| 🏗️ Low Debt Paydown | Only 8.2% debt repaid over 5 years |
| 📈 Entry Premium | Entry price $194B vs DCF fair value ~$67/share |
| 🤖 Execution Risk | EBITDA growth assumes successful Optimus/FSD monetization |

---

## 🛠️ Tools & Libraries

- **Python 3.10** · **pandas** · **numpy**
- **matplotlib** · **seaborn** — visualization
- **Google Colab** — cloud notebook environment

---

## 📁 Repository Structure

```
tesla-lbo-analysis/
├── tesla_lbo_analysis.ipynb    ← Main LBO notebook
├── tesla_lbo_part1.png         ← Revenue, EBITDA, FCF, Debt schedule
├── tesla_lbo_part2.png         ← IRR, MOIC, EV & Equity bridge
└── README.md
```

---

## ⚠️ Disclaimer

This analysis is for **educational and portfolio purposes only**. Not investment advice.

---

## 👤 Author

**Osman Manay** — Applied Economist & Financial Analyst  
[LinkedIn](https://linkedin.com/in/osman-manay-48b3171ba) · [GitHub](https://github.com/pars1905)

---

*Financial modeling portfolio · LBO · DCF · Private Equity · NASDAQ · Tesla*
