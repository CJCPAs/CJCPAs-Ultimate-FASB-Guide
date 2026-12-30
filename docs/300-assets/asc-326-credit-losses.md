# ASC 326: Credit Losses (CECL)

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> The Current Expected Credit Loss model for measuring expected credit losses on financial assets.

## Overview

ASC 326 introduced the Current Expected Credit Loss (CECL) model, fundamentally changing how entities measure credit losses. Unlike the previous "incurred loss" model (which required a probable loss before recognition), CECL requires immediate recognition of lifetime expected credit losses.

**Core Principle (paraphrased):**
Financial assets measured at amortized cost should be presented at the net amount expected to be collected, reflecting management's current estimate of expected credit losses.

---

## Scope

### Applies To:
- Financial assets measured at amortized cost (loans, trade receivables, held-to-maturity debt securities)
- Contract assets from ASC 606 revenue
- Net investments in sales-type and direct financing leases (lessor)
- Off-balance-sheet credit exposures (loan commitments, standby letters of credit, financial guarantees)
- Reinsurance receivables
- Receivables from repurchase agreements and securities lending

### Does NOT Apply To:
- Available-for-sale debt securities (separate model under ASC 326-30)
- Loans measured at fair value through earnings
- Loans and receivables between entities under **common control** (326-20-15-3). Other related-party balances, such as an unsecured loan to a minority owner, stay in scope
- Operating lease receivables (ASC 842)
- Policy loan receivables of insurance entities

---

## Effective Dates

| Entity Type | Effective Date |
|-------------|----------------|
| SEC filers (excluding SRCs) | Fiscal years beginning after 12/15/2019 |
| All other entities: SRCs, other public, private, nonprofit | Fiscal years beginning after 12/15/2022 |

**SRC** = Smaller Reporting Company. ASU 2019-10 moved every entity other than larger SEC filers to the later date, so there is no separate "other public" date. Every entity is now past adoption.

---

## Key Concepts

### Incurred Loss vs. CECL

| Aspect | Incurred Loss (Old) | CECL (New) |
|--------|--------------------:|:-----------|
| Recognition threshold | Loss must be probable | Day 1 recognition |
| Losses considered | Incurred as of reporting date | Lifetime expected losses |
| Forward-looking info | Generally not considered | Must consider reasonable forecasts |
| Allowance timing | Delayed | Earlier, more proactive |

### Expected Credit Loss Components

The allowance for credit losses reflects management's estimate of:

1. **Historical loss experience** — Actual losses on similar assets
2. **Current conditions** — Factors as of the reporting date
3. **Reasonable and supportable forecasts** — Future economic conditions

---

## Measurement

### General Principles

| Principle | Description |
|-----------|-------------|
| **Collective basis** | Measure on pool basis when assets share similar risk characteristics |
| **Individual basis** | Measure individually when assets don't share risk characteristics with pool |
| **Relevant information** | Consider historical loss experience, current conditions, and forecasts |
| **Reversion** | Revert to historical loss information beyond the reasonable and supportable forecast period |

### Methods for Estimating Expected Credit Losses

| Method | Description | Common Use |
|--------|-------------|------------|
| **Discounted cash flow (DCF)** | PV of expected cash flows vs. amortized cost | Large loans, troubled debt |
| **Loss-rate method** | Historical loss rates adjusted for current/forecast conditions | Trade receivables, homogeneous loans |
| **Roll-rate method** | Movement between delinquency buckets | Credit cards, consumer loans |
| **Probability of default/loss given default** | PD × LGD × EAD | Large loan portfolios |
| **Vintage analysis** | Losses by origination period | Homogeneous loan pools |

### Reasonable and Supportable Forecast Period

- No bright-line guidance on length
- Must be supportable based on available information
- Common practice: 1-3 years, depending on asset type and economic visibility
- **Reversion:** Beyond forecast period, revert to historical loss experience (may be immediate or gradual)

---

## Trade Receivables Practical Expedient

An aging schedule is a permitted *method*, not an exemption from forecasting. The actual codified expedient, new for 2026, is described after the example.

### Aging Schedule Method

Entities with trade receivables may use a simplified approach based on aging categories.

**Example Aging Schedule:**

| Aging Bucket | Receivable Balance | Historical Loss Rate | Adjustment Factor | Adjusted Loss Rate | Expected Loss |
|--------------|-------------------:|--------------------|-------------------|-------------------:|--------------:|
| Current | $500,000 | 0.5% | 1.1x | 0.55% | $2,750 |
| 1-30 days | $100,000 | 2.0% | 1.1x | 2.20% | $2,200 |
| 31-60 days | $50,000 | 5.0% | 1.1x | 5.50% | $2,750 |
| 61-90 days | $25,000 | 15.0% | 1.1x | 16.50% | $4,125 |
| Over 90 days | $10,000 | 50.0% | 1.1x | 55.00% | $5,500 |
| **Total** | **$685,000** | | | | **$17,325** |

**Adjustment Factor:** Reflects current conditions and reasonable forecasts (e.g., economic downturn increases losses)

### ASU 2025-05: Relief for Current Receivables and Contract Assets

| Item | Rule |
|------|------|
| **Which assets** | *Current* accounts receivable and *current* contract assets from ASC 606 transactions. Long-term receivables (including long-term retainage), loans, and debt securities do not qualify |
| **Practical expedient (all entities)** | Assume conditions at the balance sheet date do not change over the asset's remaining life. No economic forecast adjustment needed. Historical loss rates must still be adjusted for current conditions |
| **Accounting policy election (entities other than public business entities, only with the expedient)** | Consider cash collected after the balance sheet date. Amounts already collected by the evaluation date need no allowance |
| **Disclosure** | That the expedient (and election, if any) is used, and the date through which later collections were evaluated |
| **Effective** | Annual periods beginning after December 15, 2025, and interim periods within them, for all entities; applied prospectively. Early adoption is allowed for statements not yet issued (or available to be issued) |

**Example:** A private company with a calendar year has $685,000 of current receivables at December 31, 2026. By March 1, 2027, it has collected $600,000. With both elections, only the uncollected $85,000 needs an allowance estimate.

Sources: [ASU 2025-05](https://storage.fasb.org/ASU%202025-05.pdf); [Eide Bailly](https://www.eidebailly.com/insights/articles/2025/10/simplified-credit-loss-guidance).

---

## Pool-Based Approach

### Pooling Criteria

Group assets with similar risk characteristics:
- Risk ratings or credit scores
- Type of receivable
- Size of receivable
- Geographic location
- Industry of borrower
- Collateral type
- Vintage/origination date

### When NOT to Pool

Measure individually when:
- Asset does not share risk characteristics with any pool
- Asset has unique circumstances (e.g., individual large loan in distress)

---

## Held-to-Maturity Debt Securities

### Measurement

Apply CECL model to HTM debt securities.

**Key Considerations:**
- Consider credit rating, sector, geography
- Zero expected credit loss may be appropriate for high-quality securities (e.g., US Treasuries)
- Historical default data by rating and maturity may be useful

### Presentation

Present at amortized cost, net of allowance for credit losses.

---

## Available-for-Sale Debt Securities

### Separate Model (ASC 326-30)

| If Fair Value < Amortized Cost | Analysis |
|--------------------------------|----------|
| Credit-related | Recognize allowance (limited to difference between FV and amortized cost) |
| Non-credit-related | Recognize in OCI |

**Indicators of Credit Loss:**
- Issuer default on interest or principal
- Credit rating downgrade
- Adverse changes in borrower's financial condition

**Key Difference:** AFS impairment remains an individual security analysis, not a pool approach.

---

## Off-Balance-Sheet Credit Exposures

### Scope

- Unfunded loan commitments
- Standby letters of credit
- Financial guarantees

### Measurement

Estimate expected credit losses over the contractual period in which the entity is exposed to credit risk, considering the likelihood of funding. No liability is recorded for commitments the issuer can **unconditionally cancel** (326-20-30-11).

### Presentation

Recognize as a liability (not contra-asset).

**Journal Entry:**
```
Dr. Credit Loss Expense          $XXX
    Cr. Liability for Off-Balance-Sheet 
        Credit Exposures                 $XXX
```

---

## Purchased Credit-Deteriorated (PCD) Assets

### Definition

Purchased financial assets that at acquisition have experienced more-than-insignificant credit deterioration since origination.

### Initial Recognition

| Component | Measurement |
|-----------|-------------|
| Purchase price | Amount paid |
| Allowance for credit losses | Expected credit losses at acquisition |
| **Amortized cost basis** | Purchase price + allowance |

**Key:** No credit loss expense recognized at acquisition for PCD assets (allowance is "grossed up").

**Expanding soon:** ASU 2025-08 extends this gross-up method to **purchased seasoned loans** without credit deterioration (not credit cards or debt securities), prospectively for annual periods beginning after December 15, 2026, all entities; early adoption allowed. Until adopted, record a day-one credit loss expense for purchased loans that are not PCD. See [Deloitte](https://dart.deloitte.com/USDART/home/publications/deloitte/heads-up/2025/fasb-asu-2025-08-accounting-purchased-loans).

### Subsequent Measurement

- Recognize changes in expected credit losses in earnings
- Accrete non-credit discount into interest income

---

## Collateral-Dependent Financial Assets

### Definition

Assets where the borrower is experiencing financial difficulty and repayment is expected to be provided substantially through the sale or operation of collateral.

### Measurement

| Situation | Measurement |
|--------|-------------|
| **Foreclosure is probable** | **Required:** fair value of collateral (326-20-35-4) |
| **Foreclosure not probable, but asset is collateral-dependent** | **Optional** practical expedient: fair value of collateral (326-20-35-5) |

In both cases, subtract costs to sell if repayment depends on **selling** the collateral, not if it depends only on operating it.

### Practical Expedient

The allowance is the amortized cost basis minus the collateral's fair value (less costs to sell, if applicable), measured at the reporting date.

---

## Transition

*Historical reference: all entities have now adopted ASC 326.*

### Transition Method

Modified retrospective approach (cumulative-effect adjustment to retained earnings at adoption date).

**NOT permitted:** Full retrospective restatement

### Transition Entries

**Day 1 Adjustment:**
```
Dr. Retained Earnings            $XXX
    Cr. Allowance for Credit Losses      $XXX
```

**For PCD Assets:**
```
Dr. Financial Asset (gross up)   $XXX
    Cr. Allowance for Credit Losses      $XXX
```

---

## Disclosure Requirements

### Quantitative Disclosures

1. **Roll-forward of allowance** — Beginning balance, provisions, write-offs, recoveries, ending balance
2. **Credit quality indicators** — Risk ratings, past-due status
3. **Amortized cost by vintage** — Year of origination (**public business entities only**; so are gross write-offs by vintage under ASU 2022-02)
4. **Collateral-dependent loans** — Type of collateral and significant changes in collateral coverage
5. **Loan modifications** — Certain modifications to borrowers in financial difficulty (ASU 2022-02, all creditors)

### Qualitative Disclosures

1. **Policies and methodology** — How estimates are developed
2. **Factors** — What factors influence estimates
3. **Changes** — Significant changes in estimates or methodology
4. **Risk characteristics** — How receivables are grouped

---

## Practical Examples

### Example 1: Trade Receivables—Aging Method

**Facts:**
- Total receivables: $1,000,000
- Historical loss rates by aging bucket
- Economy showing signs of slowdown (increase loss rates by 20%)

**Calculation:**

| Bucket | Balance | Historical Rate | Adjusted Rate | Allowance |
|--------|--------:|----------------:|--------------:|----------:|
| 0-30 | $700,000 | 1.0% | 1.2% | $8,400 |
| 31-60 | $150,000 | 3.0% | 3.6% | $5,400 |
| 61-90 | $100,000 | 8.0% | 9.6% | $9,600 |
| 91+ | $50,000 | 25.0% | 30.0% | $15,000 |
| **Total** | **$1,000,000** | | | **$38,400** |

**Journal Entry (if prior balance was $30,000):**
```
Dr. Credit Loss Expense          $8,400
    Cr. Allowance for Credit Losses      $8,400
```

---

### Example 2: Loan Portfolio—Vintage Analysis

**Facts:**
- Commercial loan portfolio
- Track cumulative loss rates by origination year

**Historical Cumulative Loss Rate by Vintage:**

| Year Originated | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 | Lifetime |
|-----------------|-------:|-------:|-------:|-------:|-------:|---------:|
| 2019 | 0.2% | 0.8% | 1.5% | 2.0% | 2.3% | 2.3% |
| 2020 | 0.5% | 1.5% | 2.5% | 3.2% | — | 3.5%* |
| 2021 | 0.3% | 1.0% | 1.8% | — | — | 2.5%* |
| 2022 | 0.2% | 0.7% | — | — | — | 2.0%* |
| 2023 | 0.2% | — | — | — | — | 1.8%* |

*Projected lifetime loss rates based on historical patterns and economic forecasts

---

### Example 3: HTM Debt Securities

**Facts:**
- Portfolio of corporate bonds rated BBB
- Remaining life: 5 years
- Historical 5-year default rate for BBB: 1.5%
- Recovery rate: 40%

**Expected Credit Loss:**
Loss given default = 1 - 40% = 60%
Expected credit loss rate = 1.5% × 60% = 0.9%

For $10,000,000 portfolio:
Allowance = $10,000,000 × 0.9% = $90,000

---

## Private Company Considerations

### Practical Expedients

Private companies may find these approaches helpful:
- **Trade receivables and contract assets:** Consider the [ASU 2025-05 expedient and subsequent-collections election](#asu-2025-05-relief-for-current-receivables-and-contract-assets), applied to an aging schedule
- **Reversion:** Immediate reversion to historical loss rates beyond the supportable forecast period is acceptable
- **Collateral-dependent:** Use the fair value of collateral expedient when it applies

CECL still applies to private companies with only trade receivables. A zero allowance needs support.

### Common Challenges

1. **Data limitations** — May lack historical loss data
2. **Economic forecasts** — Consider publicly available forecasts
3. **Documentation** — Critical to document methodology and judgments

### Solutions

- Use industry data if entity-specific data is limited
- Consider trade association or peer group data
- Engage specialists if needed

---

## Common Implementation Issues

1. **Insufficient historical data** — Consider alternative sources, proxies
2. **Forecast period determination** — Document basis for length chosen
3. **Reversion method** — Straight-line vs. immediate; be consistent
4. **Pooling decisions** — Document risk characteristics used for pooling
5. **Collateral values** — Keep current; document appraisal methodology
6. **Disclosure completeness** — Allowance roll-forward and policy disclosures; vintage disclosures (public business entities)

---

## Comparison to IFRS 9

| Aspect | ASC 326 (CECL) | IFRS 9 |
|--------|----------------|--------|
| Initial recognition | Lifetime expected losses | 12-month expected losses (Stage 1) |
| Subsequent | Lifetime expected losses | Move to lifetime if credit deteriorates (Stages 2-3) |
| AFS securities | Separate model | Part of general model |

---

## Recent Updates

| ASU | Topic | Effective (annual periods beginning after) |
|-----|-------|-------|
| **ASU 2025-08** | Purchased seasoned loans: gross-up method | 12/15/2026, all entities |
| **[ASU 2025-05](https://storage.fasb.org/ASU%202025-05.pdf)** | Current receivables and contract assets: expedient and election | 12/15/2025, all entities |
| **[ASU 2022-02](https://storage.fasb.org/ASU%202022-02.pdf)** | Ends troubled debt restructuring accounting for creditors; adds modification disclosures | 12/15/2022 (with or after CECL adoption) |
| **ASU 2019-10** | Deferred CECL for entities other than larger SEC filers | n/a |

Source for dates: [FASB effective dates](https://www.fasb.org/standards/accounting-standard-updated-effective-date).

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 326](https://asc.fasb.org/)
- [FASB](https://www.fasb.org/) — search for: CECL Transition Resource Group
- [AICPA](https://www.aicpa.org/) — search for: Credit losses
- [KPMG Financial Reporting View](https://frv.kpmg.us/) — search for: Credit Impairment
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Loans and Investments
- [Deloitte Accounting Research Tool (DART)](https://dart.deloitte.com/USDART/home) — search for: Credit Losses
- [EY](https://www.ey.com/) — search for: CECL Implementation

---

## Navigation

← [Back to Assets (300s)](README.md) | [Back to Main Guide](../../README.md)
