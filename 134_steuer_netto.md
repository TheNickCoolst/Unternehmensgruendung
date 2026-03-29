# German SaaS Founder Tax Calculation

## Tax Structure Overview

### 1. Einkommensteuer (Income Tax) - 2025/2026 Brackets
| Income (€)       | Tax Rate |
|------------------|----------|
| 0 - 11,604       | 0%       |
| 11,605 - 17,005  | 14-24%   |
| 17,006 - 66,760  | 24-42%   |
| 66,761 - 277,825 | 42%      |
| 277,826+         | 45%      |

### 2. Gewerbesteuer (Trade Tax)
- Average rate: ~14% (varies by municipality: 7-17%)
- Heavatesatz varies by city (Munich ~17%, Berlin ~15%, Hamburg ~16%)

### 3. Solidaritätszuschlag (Solidarity Surcharge)
- 5.5% on income tax if income tax > €18,130 (single)

### 4. Umsatzsteuer (VAT)
- Standard rate: 19%
- B2C SaaS in Germany: you charge 19% from customers, remit to Finanzamt
- Net revenue = Gross / 1.19

---

## Scenario: Einzelunternehmen (Sole Proprietor)

Assumptions:
- No significant business expenses (pure SaaS margin ~80%)
- Tax class I (single)
- No church tax

### €5,000 MRR (€60,000/year)

| Item                    | Calculation           | Amount |
|-------------------------|-----------------------|--------|
| Gross Revenue (inc VAT)| €5,000 × 12           | €60,000|
| - Umsatzsteuer (19%)    | €60,000 / 1.19 × 0.19 | -€9,580 |
| Net Revenue             |                       | €50,420 |
| - Gewerbesteuer (~14%)  | €50,420 × 0.14        | -€7,059 |
| Taxable Income          |                       | €43,361 |
| - Einkommensteuer       | progressive           | -€7,932 |
| - Solidaritätszuschlag  | €7,932 × 0.055        | -€436   |
| **Netto (Personal)**    |                       | **€35,993** |

**Take home: €2,999/month**

### €10,000 MRR (€120,000/year)

| Item                    | Calculation           | Amount |
|-------------------------|-----------------------|--------|
| Gross Revenue (inc VAT)| €10,000 × 12          | €120,000|
| - Umsatzsteuer (19%)   | €120,000 / 1.19 × 0.19| -€19,160 |
| Net Revenue             |                       | €100,840 |
| - Gewerbesteuer (~14%) | €100,840 × 0.14       | -€14,118 |
| Taxable Income          |                       | €86,722 |
| - Einkommensteuer       | progressive           | -€25,832 |
| - Solidaritätszuschlag | €25,832 × 0.055       | -€1,421 |
| **Netto (Personal)**    |                       | **€71,971** |

**Take home: €5,998/month**

### €20,000 MRR (€240,000/year)

| Item                    | Calculation           | Amount |
|-------------------------|-----------------------|--------|
| Gross Revenue (inc VAT)| €20,000 × 12         | €240,000|
| - Umsatzsteuer (19%)   | €240,000 / 1.19 × 0.19| -€38,319 |
| Net Revenue             |                       | €201,681 |
| - Gewerbesteuer (~14%) | €201,681 × 0.14       | -€28,235 |
| Taxable Income          |                       | €173,446 |
| - Einkommensteuer       | progressive           | -€58,632 |
| - Solidaritätszuschlag | €58,632 × 0.055       | -€3,225 |
| **Netto (Personal)**    |                       | **€139,589** |

**Take home: €11,632/month**

---

## Summary Table (Einzelunternehmen)

| MRR    | Umsatzsteuer (VAT) | Gewerbesteuer | Einkommensteuer | Soli | Total Tax | Take Home (Year) | Take Home (Month) |
|--------|-------------------|---------------|-----------------|------|-----------|------------------|-------------------|
| €5K    | €9,580            | €7,059        | €7,932          | €436 | €25,007   | €35,993          | €2,999            |
| €10K   | €19,160           | €14,118       | €25,832         | €1,421| €60,531  | €71,971          | €5,998            |
| €20K   | €38,319           | €28,235       | €58,632         | €3,225| €128,411 | €139,589         | €11,632           |

---

## Effective Tax Rates

| MRR    | Net Revenue | Total Tax Burden | Effective Rate |
|--------|-------------|------------------|----------------|
| €5K    | €50,420     | €25,007          | 49.6%          |
| €10K   | €100,840    | €60,531          | 60.0%          |
| €20K   | €201,681    | €128,411         | 63.7%          |

---

## Important Notes

1. **Umsatzsteuer** is collected from customers and passed to Finanzamt - you never "keep" it
2. **Gewerbesteuer** is deductible from income tax ( частично) for Einzelunternehmen
3. These calculations are estimates - actual taxes depend on:
   - Specific municipality (Hebesatz)
   - Business expenses
   - Tax class
   - Church tax (8-9% if applicable)
   - Health insurance ( Selbstständige ~€200-400/month)
4. At €20K MRR you're approaching the 42% tax bracket
5. Consider GmbH structure for tax optimization above €10K MRR
