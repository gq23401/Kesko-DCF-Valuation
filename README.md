# Kesko Corporation — DCF Valuation Model

A comprehensive Discounted Cash Flow valuation model for Kesko Corporation (OMX Helsinki: KESKO), structured in investment banking pitch book format.

**Target Price: €22.50 | Rating: BUY | Upside: +22%**

---

## Executive Summary

Kesko is Finland's largest retail conglomerate, operating across three divisions with €11.9B in annual revenue:

| Division | Revenue Share | 2024 Op. Margin | Outlook |
|----------|---------------|-----------------|---------|
| Grocery Trade | 54% | 6.9% | Stable, defensive |
| Building & Technical | 36% | 3.9% | Cyclical recovery expected |
| Car Trade | 10% | 5.7% | EV transition underway |

### Investment Thesis

1. **Defensive grocery core** provides earnings stability through economic cycles
2. **Building & Technical recovery** as Nordic construction activity bottoms in 2025
3. **Accretive M&A** — Danish acquisitions (Davidsen, Roslev) expanding market presence
4. **Attractive yield** — 4.9% dividend with 81% payout ratio, well-covered by FCF
5. **Valuation discount** — Trading below intrinsic value despite superior margins

---

## Model Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           WACC CALCULATION                               │
│  Risk-Free Rate (3.03%) + Beta (0.76) × ERP (5.5%) + Size Premium (1%)  │
│                    Cost of Equity: 8.2% → WACC: 7.1%                    │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        FCF PROJECTIONS (2025-2029)                       │
│                                                                          │
│   Revenue → EBIT → NOPAT → (+) D&A → (-) CapEx → (-) ΔNWC → UFCF       │
│                                                                          │
│   Key Drivers: Revenue growth, margin expansion, CapEx normalization    │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
        ┌───────────────────┐       ┌───────────────────┐
        │   PV of FCFs      │       │  TERMINAL VALUE   │
        │   (5-year sum)    │       │                   │
        │                   │       │  Method 1: Gordon │
        │   €2,540M         │       │  Growth (2.0%)    │
        │                   │       │                   │
        │                   │       │  Method 2: Exit   │
        │                   │       │  Multiple (7.5x)  │
        └─────────┬─────────┘       └─────────┬─────────┘
                  │                           │
                  └───────────┬───────────────┘
                              ▼
              ┌───────────────────────────────┐
              │      ENTERPRISE VALUE         │
              │          €11,490M             │
              │                               │
              │   (-) Net Debt    (€2,256M)   │
              │   ─────────────────────────   │
              │      EQUITY VALUE             │
              │          €9,234M              │
              │                               │
              │   ÷ Shares (398M)             │
              │   ─────────────────────────   │
              │   IMPLIED PRICE: €23.20       │
              └───────────────────────────────┘
```

---

## WACC Calculation

### Cost of Equity (CAPM)

| Component | Value | Source |
|-----------|-------|--------|
| Risk-Free Rate | 3.03% | Finland 10Y Government Bond (Feb 2026) |
| Equity Risk Premium | 5.50% | Damodaran European ERP |
| Beta (5Y Monthly) | 0.76 | Yahoo Finance |
| Size Premium | 1.00% | Mid-cap liquidity adjustment |
| **Cost of Equity** | **8.21%** | Rf + β × ERP + Size Premium |

### Cost of Debt

| Component | Value | Source |
|-----------|-------|--------|
| Pre-Tax Cost of Debt | 4.50% | Recent green bond issuance (3.5% notes) |
| Tax Rate | 20.0% | Finland corporate tax rate |
| **After-Tax Cost of Debt** | **3.60%** | Kd × (1 - t) |

### Capital Structure

| Component | Value | Weight |
|-----------|-------|--------|
| Market Cap | €7,400M | 74.8% |
| Total Debt | €2,490M | 25.2% |
| **WACC** | **7.05%** | We × Ke + Wd × Kd |

### Discount Rate Justification

- **Beta of 0.76** reflects defensive retail exposure with grocery stability offsetting cyclical building trade
- **Low leverage** (1.1x Net Debt/EBITDA) supports investment-grade cost of debt
- **Finland sovereign rating** (AA+) keeps risk-free rate moderate vs. peripheral Europe
- **Size premium** accounts for mid-cap liquidity discount relative to large-cap European peers

---

## Free Cash Flow Projections

### Key Assumptions

| Driver | 2024A | 2025E | 2026E | 2027E | 2028E | 2029E |
|--------|-------|-------|-------|-------|-------|-------|
| Revenue Growth | 1.2% | 2.5% | 2.8% | 3.0% | 2.8% | 2.5% |
| Operating Margin | 5.5% | 5.7% | 6.0% | 6.2% | 6.3% | 6.4% |
| D&A % Revenue | 3.5% | 3.5% | 3.4% | 3.4% | 3.3% | 3.3% |
| CapEx % Revenue | 5.7% | 4.0% | 3.5% | 3.3% | 3.2% | 3.0% |
| Δ NWC % Revenue | 0.3% | 0.2% | 0.2% | 0.1% | 0.1% | 0.1% |

### Assumption Rationale

**Revenue Growth (2.5-3.0% CAGR)**
- Grocery: Low single-digit growth in mature Finnish market
- Building & Technical: Recovery from cyclical trough + Danish acquisition contribution
- Car Trade: Stable with EV mix shift

**Margin Expansion (5.5% → 6.4%)**
- Building & Technical recovery from 3.9% to historical 5-6% range
- Grocery maintaining 6.9% through operational efficiency
- SG&A leverage on revenue growth

**CapEx Normalization**
- 2024 elevated due to €300M Hyvinkää logistics center investment
- Declining to maintenance levels of ~3% of revenue by 2029

### FCF Build (€M)

| Line Item | 2025E | 2026E | 2027E | 2028E | 2029E |
|-----------|-------|-------|-------|-------|-------|
| EBIT | 696 | 754 | 802 | 838 | 872 |
| (-) Taxes @ 20% | (139) | (151) | (160) | (168) | (174) |
| **NOPAT** | **557** | **603** | **642** | **670** | **698** |
| (+) D&A | 428 | 427 | 440 | 439 | 450 |
| (-) CapEx | (489) | (440) | (427) | (426) | (409) |
| (-) Δ NWC | (24) | (25) | (13) | (13) | (14) |
| **Unlevered FCF** | **472** | **565** | **642** | **670** | **725** |

---

## Terminal Value

### Method 1: Perpetuity Growth

```
Terminal Value = FCF₂₀₂₉ × (1 + g) / (WACC - g)
               = €725M × 1.02 / (7.05% - 2.0%)
               = €14,644M

PV of Terminal Value = €14,644M / (1.0705)⁵ = €10,400M
```

### Method 2: Exit Multiple

```
Terminal Value = EBITDA₂₀₂₉ × Exit Multiple
               = €1,322M × 7.5x
               = €9,915M

PV of Terminal Value = €9,915M / (1.0705)⁵ = €7,040M
```

### Blended Terminal Value

Using 50/50 weighting: **(€10,400M + €7,040M) / 2 = €8,720M**

Exit multiple of 7.5x supported by:
- Peer average EV/EBITDA: 6.9x
- Kesko's premium margin profile justifies slight premium
- Defensive grocery exposure supports above-peer multiple

---

## Valuation Summary

### Enterprise to Equity Bridge

| Component | €M |
|-----------|-----|
| PV of FCFs (2025-2029) | 2,540 |
| PV of Terminal Value | 8,720 |
| **Enterprise Value** | **11,260** |
| (-) Total Debt | (2,490) |
| (+) Cash | 234 |
| **Equity Value** | **9,004** |
| Shares Outstanding | 398M |
| **Implied Share Price** | **€22.62** |

### Valuation Cross-Check

| Metric | Implied | Current | Premium/(Discount) |
|--------|---------|---------|-------------------|
| Share Price | €22.62 | €18.50 | +22.3% |
| EV/EBITDA 2025E | 10.0x | 7.3x | Premium |
| P/E 2025E | 20.4x | 16.7x | Premium |

---

## Sensitivity Analysis

### Share Price vs. WACC & Terminal Growth

|  | **1.5%** | **1.75%** | **2.0%** | **2.25%** | **2.5%** |
|--|----------|-----------|----------|-----------|----------|
| **6.5%** | €28.50 | €30.20 | €32.10 | €34.30 | €36.80 |
| **7.0%** | €25.80 | €27.20 | €28.80 | €30.60 | €32.70 |
| **7.5%** | €23.50 | €24.70 | €26.00 | €27.50 | €29.20 |
| **8.0%** | €21.50 | €22.50 | **€23.60** | €24.90 | €26.30 |
| **8.5%** | €19.80 | €20.60 | €21.60 | €22.70 | €23.90 |
| **9.0%** | €18.30 | €19.00 | €19.80 | €20.70 | €21.80 |

*Base case highlighted. Green shading in Excel indicates upside to current price.*

### Key Takeaway

At base case assumptions (WACC 7.5%, TG 2.0%), the model implies **€26.00** per share. Even stress-testing to WACC of 8.5% and terminal growth of 1.5% yields €19.80 — still above current trading levels.

---

## Comparable Company Analysis

| Company | Country | Mkt Cap (€B) | EV/EBITDA | P/E | Div Yield | EBITDA Margin |
|---------|---------|--------------|-----------|-----|-----------|---------------|
| **Kesko** | Finland | 7.4 | 7.3x | 16.7x | 4.9% | 8.4% |
| Ahold Delhaize | Netherlands | 28.5 | 5.8x | 11.2x | 4.2% | 8.1% |
| Carrefour | France | 12.8 | 4.2x | 8.5x | 5.8% | 5.2% |
| Tesco | UK | 24.1 | 5.5x | 12.8x | 3.8% | 6.8% |
| Axfood | Sweden | 5.2 | 11.5x | 22.4x | 2.8% | 6.5% |
| ICA Gruppen | Sweden | 8.9 | 8.2x | 18.5x | 3.2% | 5.8% |
| **Peer Average** | | **13.6** | **6.9x** | **14.5x** | **3.8%** | **6.4%** |

### Premium Justification

Kesko trades at a modest premium to peers (7.3x vs. 6.9x EV/EBITDA) warranted by:

- **Market leadership**: #1 or #2 position in all Finnish segments
- **Superior margins**: 8.4% EBITDA margin vs. 6.4% peer average
- **Diversification**: Three distinct business lines reduce volatility
- **Balance sheet strength**: 1.1x Net Debt/EBITDA vs. peer average ~2.0x
- **Dividend reliability**: 4.9% yield with consistent payout history

---

## Scenario Analysis

| Scenario | Probability | Share Price | Upside | Key Assumptions |
|----------|-------------|-------------|--------|-----------------|
| **Bear** | 20% | €17.00 | -8% | Construction downturn persists, grocery margin pressure |
| **Base** | 60% | €22.50 | +22% | Gradual recovery, stable grocery, M&A integration |
| **Bull** | 20% | €26.00 | +41% | Strong construction rebound, market share gains |
| **Probability-Weighted** | | **€21.80** | **+18%** | |

### Bear Case Drivers
- Prolonged construction downturn impacts Building & Technical beyond 2025
- Intensified grocery price competition compresses margins
- Rising interest rates increase cost of debt
- Car trade disrupted by EV transition uncertainty

### Bull Case Drivers
- Strong construction recovery drives Building & Technical margins to 6%+
- Grocery market share gains from K-retailer network expansion
- Successful Danish acquisition integration exceeds synergy targets
- EV leadership creates premium positioning in car trade

---

## Risks to Thesis

| Risk | Impact | Mitigation |
|------|--------|------------|
| Finnish grocery price war | Margin compression | Diversified revenue base, operational efficiency |
| Construction cycle extension | B&T revenue decline | Geographic diversification, cost management |
| Integration risk (Denmark) | Dilutive acquisition | Proven M&A track record, conservative synergy assumptions |
| Interest rate sensitivity | Higher WACC | Low leverage provides buffer |
| EV transition disruption | Car trade uncertainty | Strong VW/Audi franchise, K-Lataus charging network |

---

## Data Sources

| Document | Link |
|----------|------|
| **2024 Annual Report** | [kesko.fi/Annual-reports](https://www.kesko.fi/Annual-reports) |
| **Q4 2024 Financial Statements** | [Financial Statements Release](https://www.kesko.fi/en/investor/financial-information-and-publications/Financial-statements-and-interim-reports/) |
| **Investor Relations** | [kesko.fi/en/investor](https://www.kesko.fi/en/investor/reports-and-presentations/) |
| **Finland 10Y Bond Yield** | [Trading Economics](https://tradingeconomics.com/finland/government-bond-yield) |
| **Equity Risk Premium** | [Damodaran Online](http://pages.stern.nyu.edu/~adamodar/) |

---

## File Structure

```
kesko-dcf-valuation/
├── Kesko_DCF_Valuation_Model.xlsx    # Complete Excel model
├── README.md                          # This documentation
└── assets/
    └── model_screenshot.png           # (optional)
```

---

## Model Features

- **8 worksheets**: Cover, Executive Summary, WACC, FCF Projections, DCF Valuation, Sensitivity, Comparables, Scenarios
- **Dynamic assumptions**: All blue cells are editable inputs
- **Color coding**: Blue = inputs, Black = formulas, Green = cross-sheet links
- **Dual terminal value**: Both perpetuity growth and exit multiple methods
- **Sensitivity tables**: WACC vs. Terminal Growth, WACC vs. Exit Multiple
- **Full comparables**: 7 European grocery/retail peers

---

## About

This DCF model was built as part of my portfolio demonstrating equity research and financial modeling capabilities. I'm a CFA candidate with a background in software engineering, combining quantitative finance skills with technical expertise.

*Model structure developed with AI assistance; assumptions, methodology, and validation performed independently.*

**Contact:** [GitHub @gq23401](https://github.com/gq23401)

---

## Related Models

- [Kesko Three-Statement Model](https://github.com/gq23401/kesko-financial-model) — Integrated financial projections

---

## License

This project is available for educational and portfolio demonstration purposes. Financial data sourced from publicly available company reports.

---

*Built with precision. Designed for decisions.*
