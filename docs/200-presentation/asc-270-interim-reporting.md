# ASC 270: Interim Reporting

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> Guidance on preparing and presenting financial information for periods shorter than a full fiscal year.

## Overview

ASC 270 establishes the principles for preparing interim financial reports, including quarterly financial statements. The fundamental approach is that each interim period should be viewed as an integral part of an annual period, with certain exceptions for discrete-period treatment.

**Core Principle (paraphrased):**
> Each interim period shall be viewed primarily as an integral part of an annual period, and the principles for measuring interim period results should produce an interim report that reflects reasonably foreseeable annual results.

---

## Scope

### Applies To:
- Quarterly financial statements
- Monthly financial statements
- Any period less than a full fiscal year
- SEC registrants and private companies that issue interim statements under GAAP (GAAP does not require private companies to issue them)

### Related Guidance:
- SEC Regulation S-X Article 10
- SEC Form 10-Q requirements
- ASC 250 (Accounting Changes)
- ASC 740 (Income Taxes)

---

## Key Concepts

### Integral vs. Discrete Approach

| Approach | Description | Application |
|----------|-------------|-------------|
| **Integral** | Interim period is part of annual period | Most items |
| **Discrete** | Interim period stands alone | Unusual/infrequent items |

### When to Use Discrete Treatment

| Item | Treatment |
|------|-----------|
| Extraordinary items (historical) | Discrete |
| Unusual or infrequent items | Discrete |
| Discontinued operations | Discrete |
| Changes in accounting principle | Discrete |
| Litigation settlements | Discrete |

---

## Revenue Recognition

### General Principle

Revenue is recognized in interim periods on the same basis as annual periods:

| Approach | Application |
|----------|-------------|
| **ASC 606 five-step model** | Apply each interim period |
| **Consistent policies** | Same as annual |
| **No special interim rules** | Recognize when earned |

### Seasonal Considerations

| Issue | Treatment |
|-------|-----------|
| **Seasonal revenue** | Recognize in period earned; do not anticipate |
| **Seasonal costs** | May defer/accrue if benefit all periods |
| **Disclosure** | Note seasonal nature of business |

---

## Cost of Sales

### Inventory Valuation

| Method | Interim Treatment |
|--------|-------------------|
| **LIFO** | May use estimate if costs expected to be replaced |
| **LIFO liquidation** | Consider if temporary |
| **Lower of cost or NRV** | Apply each period; may reverse |

### LIFO Liquidation

If LIFO layer is liquidated at interim but expected to be replaced by year-end:
- Do NOT recognize income from liquidation at interim
- Charge COGS at replacement cost

```
Dr. Cost of Goods Sold (at replacement)    $XXX
    Cr. Inventory (at LIFO cost)                 $XXX
    Cr. Excess of Replacement over LIFO          $XXX
```

### Inventory Market Declines

| Timing | Treatment |
|--------|-----------|
| **Decline at interim** | Recognize loss |
| **Recovery in a later interim period of the same fiscal year** | Recognize the recovery (limited to the losses recognized earlier that year) |
| **Recovery after year-end** | No recovery; the year-end write-down sets a new cost basis |

---

## Operating Expenses

### General Principle

Expenses that benefit multiple periods may be allocated:

| Expense Type | Treatment |
|--------------|-----------|
| **Directly attributable** | Recognize in period incurred |
| **Benefit entire year** | Allocate ratably |
| **Variable costs** | Recognize as incurred |

### Examples

| Expense | Interim Treatment |
|---------|-------------------|
| **Property taxes** | Accrue ratably over year |
| **Planned major maintenance** | Expense as incurred, or defer and amortize after the work is done if that is the entity's policy. **Accruing in advance is prohibited** in annual and interim periods ([FSP AUG AIR-1](https://storage.fasb.org/fsp_augair-1.pdf)) |
| **Advertising** | Expense as incurred (generally) |
| **Bonuses (annual)** | Accrue ratably if determinable |
| **Depreciation** | Recognize each period |

### Advertising Costs

| Situation | Treatment |
|-----------|-----------|
| **Benefits clearly extend beyond interim** | May defer to later interim periods of the same fiscal year only |
| **Consumed in period** | Expense as incurred |
| **Unclear benefit** | Expense as incurred (conservative) |

---

## Income Taxes

### Estimated Annual Effective Tax Rate (EAETR)

**Step 1:** Estimate annual ordinary income
**Step 2:** Estimate annual tax expense
**Step 3:** Calculate estimated annual effective rate
**Step 4:** Apply to interim ordinary income

### Calculation

```
EAETR = Estimated Annual Tax / Estimated Annual Ordinary Income

Interim Tax = Cumulative Ordinary Income × EAETR - Prior Period Tax
```

### Example

**Facts:**
- Q1 ordinary income: $1,000,000
- Estimated annual income: $4,000,000
- Estimated annual tax: $1,000,000
- EAETR: 25%

**Q1 Tax Provision:**
```
Q1 Tax = $1,000,000 × 25% = $250,000
```

**Q2 (cumulative income $2,500,000):**
```
Cumulative tax = $2,500,000 × 25% = $625,000
Less: Q1 tax = ($250,000)
Q2 tax provision = $375,000
```

### Discrete Items

Items taxed/benefited discretely (not through EAETR):

| Item | Treatment |
|------|-----------|
| Unusual or infrequent items | Tax in period occurred |
| Discontinued operations | Tax separately |
| Certain tax credits | May be discrete |
| Valuation allowance changes | Evaluate each period |
| Rate changes | Discrete to period enacted |

---

## Accounting Changes

### Changes in Accounting Principle

| Type | Treatment |
|------|-----------|
| **Retrospective** (voluntary change) | Retrospectively adjust prior interim periods, including earlier interim periods of the same year |
| **Cumulative effect** (only if the new ASU's transition says so) | Record as of the beginning of the year of adoption |
| **Prospective** | Apply from date of change |

### Changes in Estimate

```
Recognized prospectively in period of change
```

### Error Corrections

| Discovery | Treatment |
|-----------|-----------|
| **In subsequent interim period** | Restate prior interim periods |
| **After year-end** | Restate annual financial statements |

---

## Disclosures

### Minimum Disclosures

Publicly traded companies that report summarized interim information must disclose at least these items (other Topics add more, such as fair value, credit losses, and hedging):

| Item | Requirement |
|------|-------------|
| **Sales/revenues** | By segment if applicable |
| **Provision for income taxes** | |
| **Discontinued operations** | |
| **Unusual items** | Nature and impact |
| **Contingencies** | Material changes |
| **Changes in accounting** | Nature and effect |
| **Seasonal factors** | |
| **Segment information** | |

### Condensed Financial Statements

Interim statements typically presented in condensed form:
- Condensed balance sheet
- Condensed income statement
- Condensed cash flow statement
- Selected footnote disclosures

---

## Practical Examples

### Example 1: Quarterly Property Tax Accrual

**Facts:**
- Annual property tax: $120,000
- Tax year: Calendar year
- Payment due: November

**Quarterly Accrual:**
```
Dr. Property Tax Expense              $30,000
    Cr. Accrued Property Tax                   $30,000
(Q1, Q2, Q3, Q4 accrual)
```

### Example 2: Annual Bonus Accrual

**Facts:**
- Estimated annual bonus pool: $400,000
- Bonuses based on annual performance
- Paid in February following year

**Quarterly Accrual:**
```
Dr. Bonus Expense                    $100,000
    Cr. Accrued Bonus                        $100,000
(Assuming consistent estimate each quarter)
```

### Example 3: Inventory Write-Down Recovery

**Q2—Inventory write-down:**
```
Dr. Cost of Goods Sold               $50,000
    Cr. Inventory                             $50,000
```

**Q3—Market price recovers:**
```
Dr. Inventory                        $50,000
    Cr. Cost of Goods Sold                    $50,000
(Recovery limited to original write-down)
```

---

### Example 4: Income Tax Calculation

**Estimated Annual Tax Calculation:**

| Item | Amount |
|------|--------|
| Estimated annual pretax income | $8,000,000 |
| Estimated permanent differences | |
| - Non-deductible expenses | $200,000 |
| - Tax-exempt income | ($100,000) |
| Estimated taxable income | $8,100,000 |
| Estimated tax (21%) | $1,701,000 |
| Tax credits | ($100,000) |
| Estimated annual tax | $1,601,000 |
| **EAETR** | **20.01%** |

**Quarterly Application:**

| Quarter | YTD Income | YTD Tax (20.01%) | Quarterly Tax |
|---------|-----------|------------------|---------------|
| Q1 | $2,000,000 | $400,200 | $400,200 |
| Q2 | $4,500,000 | $900,450 | $500,250 |
| Q3 | $6,500,000 | $1,300,650 | $400,200 |
| Q4 | $8,000,000 | $1,600,800 | $300,150 |

The total is $200 below the $1,601,000 estimate only because the rate is rounded to 20.01% (exact rate: 20.0125%).

---

## Private Company Considerations

### Simplified Approach

Private companies may:
- Not prepare interim financial statements at all, unless a lender, surety, or other contract requires them
- Issue interim statements that omit substantially all disclosures, but the accountant's report and the statements must say so; that is a departure from full GAAP presentation
- Use reasonable estimates, on the same accounting policies as the annual statements

### Common Private Company Interim Issues

| Issue | Consideration |
|-------|---------------|
| **Bank requirements** | Monthly/quarterly reporting |
| **Bonding** | Periodic financial updates |
| **Tax estimates** | Quarterly estimated payments |
| **Internal management** | Monthly/quarterly analysis |

---

## Common Audit Issues

### Revenue Recognition

| Issue | Focus |
|-------|-------|
| **Cutoff** | Proper period recognition |
| **Seasonal adjustments** | Not anticipating future revenue |
| **Consistency** | Same as annual |

### Expense Recognition

| Issue | Consideration |
|-------|---------------|
| **Allocations** | Appropriate basis |
| **Accruals** | Reasonable estimates |
| **Consistency** | Period to period |

### Income Taxes

| Issue | Focus |
|-------|-------|
| **EAETR calculation** | Reasonable estimates |
| **Discrete items** | Properly identified |
| **Valuation allowance** | Quarterly evaluation |

---

## Comparison: Interim vs. Annual

| Item | Interim | Annual |
|------|---------|--------|
| **Revenue** | Same GAAP | Same GAAP |
| **COGS** | Special LIFO rules | Standard |
| **Expenses** | May allocate | Recognize as incurred |
| **Income taxes** | EAETR method | Full year calculation |
| **Disclosures** | Condensed | Complete |
| **Seasonal items** | Note seasonality | Full year results |

---

## Recent Updates

| ASU | Topic | Impact |
|-----|-------|--------|
| **ASU 2025-11** | Interim Reporting | Clarifies that ASC 270 applies to every entity issuing GAAP interim statements with notes, lists required interim disclosures in one place, and adds a principle for material events since year-end. Interim periods within annual periods beginning after 12/15/2027 (public business entities) or 12/15/2028 (all others); early adoption allowed ([BDO summary](https://arch.bdo.com/FASB-Clarifies-Interim-Reporting-Guidance)) |
| **ASU 2023-07** | Segments (public entities only) | Extends most annual segment profit/loss and asset disclosures to interim periods within fiscal years beginning after 12/15/2024 |
| **ASU 2020-06** | Convertibles | EPS calculations |
| **ASU 2019-12** | Income Taxes | Removed an exception for year-to-date losses; enacted tax law changes enter the annual rate in the period of enactment |

Dates: [FASB effective dates](https://www.fasb.org/standards/accounting-standard-updated-effective-date).

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 270](https://asc.fasb.org/)
- [SEC](https://www.sec.gov/) — search for: Regulation S-X, Article 10
- [SEC](https://www.sec.gov/) — search for: Form 10-Q Requirements
- [KPMG Financial Reporting View](https://frv.kpmg.us/) — search for: Interim Reporting
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Financial Statement Presentation
- [Deloitte Accounting Research Tool (DART)](https://dart.deloitte.com/USDART/home) — search for: Interim Reporting

---

## Navigation

← [Back to Presentation (200s)](README.md) | [Back to Main Guide](../../README.md)
