# ASC 718: Compensation—Stock Compensation

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> Accounting for share-based payment transactions with employees and nonemployees.

## Overview

ASC 718 requires entities to recognize compensation cost for all share-based payment arrangements based on the fair value of the awards at the grant date. This includes stock options, restricted stock, restricted stock units (RSUs), stock appreciation rights (SARs), employee stock purchase plans (ESPPs), and other equity-based compensation.

**Core Principle (paraphrased):**
The cost of employee services received in exchange for an award of equity instruments should be measured based on the grant-date fair value of the award and recognized over the requisite service period.

---

## Scope

### Applies To:
- Stock options
- Restricted stock awards
- Restricted stock units (RSUs)
- Stock appreciation rights (SARs)
- Performance shares/units
- Employee stock purchase plans (ESPPs)
- Phantom stock (if settled in equity)
- Profits interests, when they meet the scope criteria in ASC 718-10-15-3 (illustrated by ASU 2024-01)

### Does NOT Apply To:
- Transactions with stockholders in their capacity as stockholders
- Contributions to employee benefit plans subject to ASC 960-965
- Awards under deferred compensation plans covered by ASC 710

---

## Effective Dates

| Standard | Entity Type | Effective Date |
|----------|-------------|----------------|
| Original ASC 718 | Public entities | Fiscal years beginning after 6/15/2005 |
| | Nonpublic entities | Fiscal years beginning after 12/15/2005 |
| [ASU 2024-01](https://storage.fasb.org/ASU%202024-01.pdf) (Profits interests) | Public business entities | Annual periods beginning after 12/15/2024 |
| | All other entities | Annual periods beginning after 12/15/2025 (2026 calendar years) |
| [ASU 2025-04](https://storage.fasb.org/ASU%202025-04.pdf) (Share-based consideration payable to a customer) | All entities | Annual periods beginning after 12/15/2026 |

---

## Key Concepts

### Grant Date

The date at which:
1. The employer and employee have a mutual understanding of the key terms and conditions of the award
2. The employer is contingently obligated to issue equity instruments or transfer assets

**If approval required:**
- Board approval → grant date is date of board meeting
- Shareholder approval → grant date is date of shareholder approval (if required)

### Measurement Date

| Award Type | Measurement Date |
|------------|------------------|
| Equity awards | Grant date (fixed) |
| Liability awards | Each reporting date until settlement (remeasured at fair value; nonpublic entities may elect intrinsic value) |

### Service Period

The requisite service period is the period during which an employee is required to provide service in exchange for an award. It's often the vesting period, but may differ based on:
- Explicit service periods
- Derived service periods (for market conditions)
- Non-substantive vesting conditions

---

## Award Classification

### Equity vs. Liability

| Classification | Characteristics |
|----------------|-----------------|
| **Equity** | Settlement in equity instruments; generally fixed at grant date |
| **Liability** | Settlement in cash, or in cash at the **holder's** option; remeasured each period. An issuer's choice of settlement is generally equity unless the issuer cannot settle in shares or has a practice of paying cash |

### Key Distinctions

| Feature | Equity-Classified | Liability-Classified |
|---------|------------------|---------------------|
| Settlement | Shares issued | Cash paid |
| Fair value | Fixed at grant date | Remeasured each reporting date |
| Credit side of entry | APIC | Liability |
| Total cost | Known at grant | Known at settlement |

---

## Fair Value Measurement

### Stock Options

**Valuation Models:**

| Model | Description | Considerations |
|-------|-------------|----------------|
| **Black-Scholes-Merton** | Closed-form model | Assumes European-style exercise; simpler |
| **Binomial/lattice** | Multi-step model | Allows for American-style early exercise; more complex |
| **Monte Carlo** | Simulation | For complex features (market conditions) |

**Key Inputs:**

| Input | Description | Source |
|-------|-------------|--------|
| Exercise price | Strike price | Award terms |
| Current stock price | Price at grant date | Market |
| Expected term | Expected time to exercise | Historical data, models |
| Expected volatility | Stock price volatility | Historical volatility, implied volatility |
| Risk-free rate | US Treasury rate matching expected term | Published rates |
| Expected dividends | Dividend yield | Company's dividend policy |

### Restricted Stock/RSUs

**Fair Value** = Stock price at grant date

**Adjustments:**
- Reduce for dividends not paid during vesting (if non-participating)
- Adjust for market conditions using pricing models

### Market Conditions

For awards with market conditions (e.g., stock price must reach $X):
- Include probability of achieving condition in fair value (via Monte Carlo)
- Recognize compensation cost regardless of whether condition is achieved
- Only reverse if service/performance condition not met

---

## Recognition of Compensation Cost

### Service Conditions

| Method | Description |
|--------|-------------|
| **Straight-line** | Total fair value recognized ratably over requisite service period |
| **Graded vesting** | Each tranche treated as separate award with own service period |

**Entity can choose** either method for service-condition awards with graded vesting (accounting policy election).

### Performance Conditions

| Probability | Treatment |
|-------------|-----------|
| Probable of achievement | Recognize full grant-date fair value over the service period |
| Not probable | Do not recognize cost |
| Reassess each period | Adjust cumulative compensation cost |

"Probable" means likely to occur. This is an all-or-nothing test: do **not** multiply the cost by the probability percentage.

**At vest:** True-up to actual outcome

### Market Conditions

- **Always recognize** compensation cost (even if market condition not achieved)
- Fair value at grant date reflects probability of achievement
- Derived service period used if no explicit service period

---

## Modifications

### When Modification Occurs

A modification is a change to any of the terms or conditions of an award. Modification accounting applies unless fair value, vesting conditions, and classification are all unchanged (ASU 2017-09).

### Accounting Treatment

1. Calculate fair value of original award immediately before modification
2. Calculate fair value of modified award immediately after modification
3. Recognize any incremental fair value as additional compensation cost

**Types of Modifications:**

| Modification | Treatment |
|--------------|-----------|
| Increase fair value | Recognize incremental cost |
| Decrease fair value | Continue recognizing original cost (no reduction), if the original vesting conditions were expected to be met |
| Equity to liability | Remeasure; recognize incremental value as compensation cost |
| Improbable to probable (Type III) | Disregard the original grant-date fair value; recognize the modified award's fair value at the modification date if it vests |

---

## Forfeitures

### Two Approaches

| Approach | Description |
|----------|-------------|
| **Estimate at grant** | Estimate expected forfeitures and adjust true-ups when actual differs |
| **Recognize when occur** | Recognize forfeitures as they occur (accounting policy election) |

**Policy Election:** Entity can elect to recognize forfeitures as they occur (simpler approach).

---

## Special Topics

### Reload Features

- Reload options are separate awards
- Recognize when new option is granted (triggering exercise)

### Employee Stock Purchase Plans (ESPPs)

**Non-compensatory if ALL met:**
1. Substantially all employees may participate
2. Plan does not have substantively optional features
3. Discount ≤ 5% of stock price (or justifiable for administrative costs)
4. Purchase price based solely on market price at the purchase date. A **look-back** feature is an option feature and makes the plan compensatory (ASC 718-50-25-1)

**If compensatory:** Recognize fair value as compensation cost

### Awards Settled in Cash

- Classify as liability
- Remeasure fair value each reporting period
- Cumulative compensation cost equals cash paid at settlement

### Profits Interests (ASU 2024-01)

ASU 2024-01 adds an illustrative example; it does not add a new test. Apply the existing scope guidance in ASC 718-10-15-3 to the substance of the award. It is in ASC 718 if the entity either:
1. Issues (or offers to issue) its shares or other equity instruments, OR
2. Incurs a liability based at least in part on the price of its shares, or that may require settlement in shares

An award that works like a cash bonus or profit share, with no residual equity interest, is usually in ASC 710. Read the operating agreement for vesting, forfeiture on termination, repurchase terms, and distribution rights.

---

## Tax Effects

### Book vs. Tax Differences

| Item | Book | Tax |
|------|------|-----|
| Stock options (ISOs) | Expense over service period | No deduction (unless disqualifying disposition) |
| Stock options (NQSOs) | Expense over service period | Deduct at exercise |
| RSUs | Expense over service period | Deduct when shares are delivered and taxed to the employee (often at vest) |

### Excess Tax Benefits/Deficiencies

| Outcome | Treatment |
|---------|-----------|
| Tax deduction > book expense | Excess tax benefit in income tax expense |
| Tax deduction < book expense | Tax deficiency in income tax expense |

**Note:** Per ASU 2016-09, all excess tax benefits and deficiencies are recognized in income tax expense (not APIC).

### Cash Flow Presentation

Cash paid to tax authorities when the employer **withholds shares** to cover employee taxes is classified as a financing activity.

---

## Practical Examples

### Example 1: Stock Option Grant

**Facts:**
- 10,000 options granted on 1/1/Year 1
- Exercise price: $50 (equals grant-date stock price); common stock par value: $1
- Vesting: 4-year cliff
- Fair value per option (Black-Scholes): $15
- No expected forfeitures

**Total Compensation Cost:** 10,000 × $15 = $150,000

**Annual Entry (Years 1-4):**
```
Dr. Compensation Expense          $37,500
    Cr. Additional Paid-In Capital        $37,500
```

**At Exercise (Year 5, stock price $80):**
Employee pays: 10,000 × $50 = $500,000
```
Dr. Cash                         $500,000
Dr. APIC (from compensation)     $150,000
    Cr. Common Stock                     $10,000
    Cr. APIC                             $640,000
```

---

### Example 2: Restricted Stock Units (RSUs)

**Facts:**
- 1,000 RSUs granted on 1/1/Year 1
- Grant-date stock price: $30
- Vesting: 3-year graded (1/3 each year)
- No dividends during vesting
- Entity uses graded vesting attribution

**Fair Value per RSU:** $30

**Compensation Schedule:**

| Tranche | Shares | Service Period | Annual Expense |
|---------|-------:|----------------|---------------:|
| 1 | 333 | 1 year | $9,990 |
| 2 | 333 | 2 years | $4,995 |
| 3 | 334 | 3 years | $3,340 |

**Year 1 Total:** $9,990 + $4,995 + $3,340 = $18,325
**Year 2 Total:** $4,995 + $3,340 = $8,335
**Year 3 Total:** $3,340

---

### Example 3: Performance-Based Award

**Facts:**
- 5,000 shares granted on 1/1/Year 1
- Vesting: 3 years, contingent on achieving 15% revenue growth
- Grant-date fair value: $20 per share
- Year 1: Achievement is **not probable**
- Year 2: Achievement becomes **probable**
- Year 3: Target is met

**Total cost if probable:** 5,000 × $20 = $100,000

**Year 1:**
Not probable, so cumulative cost = $0. No entry.

**Year 2:**
Cumulative cost: $100,000 × 2/3 = $66,667
Expense: $66,667 - $0 = $66,667 (cumulative catch-up)
```
Dr. Compensation Expense          $66,667
    Cr. APIC                             $66,667
```

**Year 3:**
Cumulative cost: $100,000 × 3/3 = $100,000
Expense: $100,000 - $66,667 = $33,333
```
Dr. Compensation Expense          $33,333
    Cr. APIC                             $33,333
```

If achievement had been probable from the start, cost would be $33,333 each year, whether management put the odds at 75% or 95%. If the target were ultimately missed, all recognized cost would be reversed.

---

## Private Company Considerations

### Practical Expedients

| Topic | Expedient |
|-------|-----------|
| **Expected term** | May use the midpoint: (vesting period + contractual term) / 2, for awards with a service condition or a probable performance condition (ASC 718-10-30-20A) |
| **Current share price** | May use a value from a reasonable application of a reasonable valuation method, such as a qualifying 409A valuation within 12 months, for equity-classified awards ([ASU 2021-07](https://storage.fasb.org/ASU_2021-07.pdf)) |
| **Volatility** | May use calculated value (industry sector index) when own volatility cannot practicably be estimated |
| **Liability awards** | May elect intrinsic value instead of fair value |
| **Forfeitures** | May elect to recognize as occur |

### Calculated Value Method

Calculated value is an option-pricing result that substitutes the **historical volatility of an appropriate industry sector index** for the company's own expected volatility. It is allowed only when it is not practicable to estimate the volatility of the company's own share price. If similar public companies let you make a reasonable estimate, use that estimate: it is a normal fair value measurement, not calculated value. Disclose the reasons, the index used, and how volatility was computed.

Source: [Deloitte Roadmap 4.12](https://dart.deloitte.com/USDART/home/codification/expenses/71x/asc718-10/roadmap-share-based-payments/chapter-4-measurement/4-12-valuation-nonpublic-entity-awards)

### Common Private Company Awards

1. **Phantom stock** — Often liability-classified
2. **Profits interests** — Evaluate whether in scope of ASC 718 or ASC 710 (ASU 2024-01 example)
3. **Book value awards** — May be liability or equity

---

## Disclosure Requirements

### Required Disclosures

1. **Method and significant assumptions** for fair value determination
2. **Total compensation cost** recognized during period
3. **Total compensation cost** related to nonvested awards not yet recognized
4. **Weighted-average period** over which unrecognized cost will be recognized
5. **Description of awards** (types, vesting requirements, terms)
6. **Activity tables:**
   - Options: Outstanding, exercisable, granted, exercised, forfeited
   - RSUs: Nonvested shares, weighted-average grant-date fair value

### Tax-Related Disclosures

1. Total tax benefit recognized related to stock compensation
2. Cash received from exercise of options
3. Tax benefit realized from exercise/vesting

---

## Common Implementation Issues

1. **Grant date determination** — Awards with approval contingencies
2. **Fair value inputs** — Inappropriate volatility or expected term
3. **Performance conditions** — Not reassessing probability each period
4. **Modifications** — Failure to recognize incremental cost
5. **Forfeitures** — Large true-ups indicating poor estimates
6. **Classification changes** — Not recognizing incremental cost when converting equity to liability

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 718](https://asc.fasb.org/)
- [FASB](https://www.fasb.org/) — search for: Stock Compensation Implementation Guidance
- [KPMG Financial Reporting View](https://frv.kpmg.us/) — search for: Share-based Payment
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Stock-based Compensation Guide
- [Deloitte Accounting Research Tool (DART)](https://dart.deloitte.com/USDART/home) — search for: Accounting for Share-Based Payment Awards
- [EY](https://www.ey.com/) — search for: Stock-based Compensation Guide

---

## Navigation

← [Back to Equity (500s)](README.md) | [Back to Main Guide](../../README.md)
