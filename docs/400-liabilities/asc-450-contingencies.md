# ASC 450: Contingencies

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> The comprehensive standard for accounting for loss and gain contingencies.

## Overview

ASC 450 provides guidance on the recognition, measurement, and disclosure of contingencies—existing conditions or situations involving uncertainty about possible gains or losses that will be resolved when future events occur or fail to occur. The standard takes a conservative approach: accrue probable losses but do not recognize gains until realized.

**Core Principle (paraphrased):**
> An estimated loss from a loss contingency shall be accrued by a charge to income if it is probable that an asset has been impaired or a liability has been incurred and the amount can be reasonably estimated.

---

## Scope

### Applies To:
- Litigation, claims, and assessments
- Threat of expropriation
- Uncollectible receivables not covered by ASC 326 (most trade receivables and contract assets now follow the CECL model; [ASC 326](../300-assets/asc-326-credit-losses.md))
- Product warranties and guarantees
- Environmental remediation obligations
- Self-insurance

### Related Standards:
- ASC 410: Asset Retirement Obligations
- ASC 460: Guarantees
- ASC 720-20: Insurance Costs
- ASC 420: Exit or Disposal Cost Obligations

---

## Key Definitions

### Contingency

An existing condition, situation, or set of circumstances involving uncertainty as to possible gain or loss that will ultimately be resolved when one or more future events occur or fail to occur.

### Probability Levels

| Term | Definition | Rule of thumb (not GAAP) |
|------|------------|-----------|
| **Probable** | Likely to occur | Often cited as roughly 70-75% or more |
| **Reasonably possible** | More than remote but less than probable | Between the two |
| **Remote** | Slight chance of occurring | Often cited as roughly 5-10% or less |

**Note:** ASC 450 sets **no percentages**. The figures above are informal practice benchmarks, not authoritative guidance. Judgment is required based on facts and circumstances. "Probable" means likely to occur, a higher bar than "more likely than not."

---

## Loss Contingencies

### Recognition Criteria

Accrue a loss contingency when **BOTH**:

1. It is **probable** that an asset has been impaired or liability incurred at the balance sheet date
2. The amount can be **reasonably estimated**

### Decision Framework

```
                  Can Amount Be Estimated?
                     ↓
    YES                                    NO
     ↓                                      ↓
Is Loss Probable?                    Is Loss Probable?
 ↓           ↓                        ↓           ↓
YES         NO                       YES         NO
 ↓           ↓                        ↓           ↓
ACCRUE    Reasonably                DISCLOSE   Reasonably
          Possible?                 (nature)   Possible?
             ↓    ↓                              ↓    ↓
           YES   NO                            YES   NO
             ↓    ↓                              ↓    ↓
         DISCLOSE  Remote?                   DISCLOSE  No action
                    ↓
               No action
```

### Summary Matrix

| Probability | Estimable | Accounting Treatment |
|-------------|-----------|---------------------|
| Probable | Yes | Accrue and disclose |
| Probable | No | Disclose (nature and estimate if possible) |
| Reasonably possible | Yes or No | Disclose |
| Remote | — | No disclosure (except guarantees) |

### Estimating the Loss

**Range of Estimates:**
- If a range exists, accrue the best estimate within the range
- If no amount is better than another, accrue the **minimum** of the range
- Disclose that actual loss could exceed amount accrued

**Subsequent Events:**
- Consider information available before financial statements are issued (or, for most private companies, available to be issued)
- Recognize if condition existed at balance sheet date

---

## Common Loss Contingencies

### Litigation and Claims

**Evaluation Factors:**
- Nature of the claim
- Progress of the case
- Legal counsel's assessment
- Prior experience with similar matters
- Intent to vigorously defend or settle

**When to Accrue:**
- Unfavorable outcome probable
- Damages reasonably estimable
- Even if ultimate liability depends on judgment or settlement

### Environmental Remediation (ASC 410-30)

**Recognition:**
- Recognize when remediation is probable and estimable
- Often required when site investigation confirms contamination

**Measurement:**
- Estimate based on existing laws and technology
- Consider future events if probable
- Discounting permitted only if both the aggregate amount and the timing of payments are fixed or reliably determinable

### Product Warranties

**Recognition:**
- Accrue estimated warranty costs at time of sale
- Based on historical experience and expected claims

**Types:**
| Type | Treatment |
|------|-----------|
| **Assurance warranty** | Accrue as contingency (ASC 450) |
| **Service warranty** | Treat as performance obligation (ASC 606) |

### Self-Insurance

**Recognition:**
- Accrue for claims incurred but not reported (IBNR)
- Cannot accrue for future injuries that haven't occurred

**Measurement:**
- Use actuarial estimates
- Consider historical claims data
- Discounting is appropriate only if both amount and timing are fixed or reliably determinable

---

## Measurement Principles

### Best Estimate

If one amount within a range is a better estimate:
- Accrue that amount

### Minimum of Range

If no one amount is more likely:
- Accrue minimum of range
- Disclose range and nature of contingency

### Example: Range of Estimates

**Facts:**
- Litigation pending; probable loss
- Legal estimates: $500,000 to $2,000,000
- No amount more likely than another

**Accrual:** $500,000 (minimum of range)

**Disclosure:** Disclose that loss could be up to $2,000,000

---

## Disclosure Requirements

### Probable and Accrued

- Nature of contingency
- Amount accrued
- Statement that additional loss is possible (if applicable)
- Range of additional possible loss (if estimable)

### Probable but Not Estimable

- Nature of contingency
- Statement that estimate cannot be made
- Or that estimate would be misleading

### Reasonably Possible

- Nature of contingency
- Estimate of possible loss or range of loss
- Or statement that estimate cannot be made

### Disclosure Aggregation

May aggregate similar contingencies (e.g., product liability claims).

### Prejudicial Disclosure Exemption

**U.S. GAAP has no such exemption.** An entity may not omit a required ASC 450 disclosure because it could hurt its position in a dispute. The "seriously prejudicial" exception belongs to IFRS (IAS 37). In practice, entities work with counsel on wording and may aggregate similar matters, but the nature of the contingency and the estimate of possible loss (or a statement that no estimate can be made) are still required. Source: [Deloitte Roadmap, U.S. GAAP and IFRS differences](https://dart.deloitte.com/USDART/home/codification/liabilities/asc450-10/deloitte-s-roadmap-contingencies-loss-recoveries/appendix-a-differences-between-us-gaap?combine).

---

## Gain Contingencies

### Recognition

**Never accrue gain contingencies.** Only recognize when:
- Realized (all uncertainty resolved)
- Realizable (readily convertible to cash)

### Disclosure

May disclose gain contingencies but:
- Avoid misleading implications
- Don't suggest realization is probable

### Examples

| Gain Contingency | Treatment |
|------------------|-----------|
| Pending lawsuit (plaintiff) | Do not accrue; may disclose |
| Insurance recovery above the recognized loss | Do not accrue until realized or realizable (recovery **up to** the recognized loss: record when probable, see below) |
| Potential non-income-tax refund claim | Do not accrue until realized or realizable (income tax positions follow ASC 740, not ASC 450) |
| Pending sale (above book value) | Do not accrue until closed |

---

## Practical Examples

### Example 1: Probable and Estimable Litigation

**Facts:**
- Company is defendant in product liability case
- Legal counsel believes unfavorable outcome is probable
- Expected settlement: $750,000
- Insurance coverage: $500,000

**Analysis:**
- Probable? Yes
- Estimable? Yes ($750,000)

**Entry:**
```
Dr. Litigation Expense             $750,000
    Cr. Litigation Liability                $750,000
```

**Insurance Recovery (if probable):**
```
Dr. Insurance Receivable           $500,000
    Cr. Insurance Recovery (Income or offset) $500,000
```

**Note:** Record receivable and liability separately (no netting).

---

### Example 2: Probable but Not Estimable

**Facts:**
- Company received notice of patent infringement claim
- Legal counsel believes infringement occurred
- Damages could range from "immaterial to catastrophic"
- Unable to estimate specific amount

**Analysis:**
- Probable? Yes
- Estimable? No (range too broad)

**Accrual:** None

**Disclosure:**
> The Company is defendant in a patent infringement lawsuit. While an unfavorable outcome is probable, the Company is unable to reasonably estimate the potential loss at this time. The outcome of this matter could have a material adverse effect on the Company's financial position and results of operations.

---

### Example 3: Reasonably Possible

**Facts:**
- Company is defendant in employment discrimination case
- Legal counsel believes the company has valid defenses, but the outcome is uncertain
- Possible damages: $100,000 to $300,000

**Analysis:**
- Probability: Reasonably possible
- Range: $100,000 to $300,000

**Accrual:** None

**Disclosure:**
> The Company is defendant in an employment discrimination matter. While the Company believes it has valid defenses, an unfavorable outcome is reasonably possible. The Company estimates the range of possible loss to be $100,000 to $300,000.

---

### Example 4: Product Warranty Accrual

**Facts:**
- Company sells products with 2-year warranty
- Annual sales: $10,000,000
- Historical warranty claims: 2% of sales
- Current warranty liability balance: $150,000
- Claims paid during year: $180,000

**Warranty Expense for Year:**
```
Estimated claims = $10,000,000 × 2% = $200,000
```

**Journal Entries:**

*Record warranty expense:*
```
Dr. Warranty Expense               $200,000
    Cr. Warranty Liability                  $200,000
```

*Record claims paid:*
```
Dr. Warranty Liability             $180,000
    Cr. Cash/Parts Inventory                $180,000
```

**Ending Warranty Liability:**
$150,000 + $200,000 − $180,000 = $170,000

---

### Example 5: Environmental Remediation

**Facts:**
- Company discovers contamination at manufacturing site
- EPA demands remediation
- Remediation costs estimated: $5,000,000 over 10 years ($500,000 at each year-end)
- Discount rate: 5%
- Aggregate amount and timing of payments are reliably determinable

**Present Value Calculation:**
- Assume annual payments of $500,000 for 10 years
- PV factor (5%, 10 years): 7.722
- PV of remediation = $500,000 × 7.722 = $3,861,000

**Initial Entry (if discounting):**
```
Dr. Environmental Remediation Expense $3,861,000
    Cr. Environmental Liability              $3,861,000
```

**Annual Accretion:**
```
Dr. Accretion Expense              $193,050  ($3,861,000 × 5%)
    Cr. Environmental Liability              $193,050
```

---

## Subsequent Events and Contingencies

### Recognized vs. Non-Recognized

| Event Type | Description | Treatment |
|------------|-------------|-----------|
| **Recognized** | Condition existed at B/S date; evidence discovered after | Adjust financial statements |
| **Non-recognized** | Condition arose after B/S date | Disclose only (if significant) |

### Example

**Facts:**
- Balance sheet date: December 31
- Lawsuit filed against company: January 15 (next year)
- Events giving rise to claim: October (current year)

**Analysis:** The condition (events causing claim) existed at balance sheet date.

**Treatment:** Evaluate probability and estimability as of December 31. If probable and estimable, accrue.

---

## Insurance and Contingencies

### Insurance Recovery

**Can Offset?** No—must present liability and receivable separately.

**When to Recognize Recovery:**
- When realization is probable, and only up to the amount of loss recognized. A claim the insurer disputes generally does not meet this test
- May be simultaneous with loss accrual if coverage clear

### Deductibles and Coverage Gaps

Accrue full estimated liability, then separately evaluate insurance recovery.

### Example

| Item | Amount |
|------|-------:|
| Estimated loss | $1,000,000 |
| Insurance deductible | $100,000 |
| Policy limit | $750,000 |
| Expected recovery | $750,000 |
| Net exposure | $250,000 |

**Entries:**
```
Dr. Loss                           $1,000,000
    Cr. Liability                           $1,000,000

Dr. Insurance Receivable           $750,000
    Cr. Recovery of Loss                    $750,000
```

---

## Private Company Considerations

### Practical Expedients

No specific private company alternatives for contingencies, but:

| Area | Consideration |
|------|---------------|
| **Legal assessment** | May have less formal processes |
| **Estimation** | May rely more on legal counsel's judgment |
| **Materiality** | May aggregate smaller matters |
| **Disclosure** | Same requirements apply |

### Common Issues

- Late identification of contingencies
- Inadequate communication with legal counsel
- Insufficient documentation of conclusions
- Missing subsequent events evaluation

---

## Disclosure Examples

### Comprehensive Disclosure Note

> **Commitments and Contingencies**
>
> **Litigation**
> The Company is involved in various legal proceedings arising in the normal course of business. Management, after consultation with legal counsel, believes that the ultimate disposition of these matters will not have a material adverse effect on the Company's consolidated financial position, results of operations, or cash flows.
>
> **Environmental Matters**
> The Company is conducting environmental investigations and remediation activities at certain locations. A liability of $2.5 million has been recorded as of December 31, 20X2, representing the estimated costs of remediation. The ultimate costs could be higher or lower depending on regulatory requirements and actual site conditions.
>
> **Product Warranty**
> The Company provides a two-year warranty on products sold. The Company accrues estimated warranty costs at the time of sale based on historical claim rates. The warranty liability at December 31, 20X2 and 20X1 was $1.2 million and $1.0 million, respectively.

---

## Common Implementation Issues

### 1. Probability Assessment Errors
- Not updating assessment as facts change
- Inadequate documentation of probability conclusions
- Not distinguishing probable from reasonably possible

### 2. Estimation Challenges
- Using single point estimate when range exists
- Not considering high-end outcomes
- Ignoring inflation or time value of money

### 3. Disclosure Failures
- Inadequate description of contingencies
- Missing range of possible loss
- Aggregating unlike matters inappropriately

### 4. Legal Privilege Concerns
- Reluctance to document for fear of discovery
- Inadequate communication with auditors
- Missing attorney letter responses

### 5. Insurance Recovery
- Netting liability and recovery
- Recognizing recovery before realization is probable
- Missing deductibles or coverage gaps

---

## Attorney Letters (Audit Evidence)

### Purpose

Auditors request attorney letters to corroborate:
- Litigation identified by management
- Assessment of probable outcome
- Estimate of possible loss

### Management Responsibility

- Provide list of pending/threatened litigation to auditor
- Request attorney response to auditor inquiries
- Update for subsequent events

### Attorney Response

Attorneys typically:
- Confirm matters identified
- Provide assessment of outcome (if able)
- Note limitations on their opinion

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 450](https://asc.fasb.org/)
- [KPMG Financial Reporting View](https://frv.kpmg.us/) — search for: Contingencies, Commitments, and Guarantees
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Financial Statement Presentation Guide
- [Deloitte Accounting Research Tool (DART)](https://dart.deloitte.com/USDART/home) — search for: Contingencies and Loss Recoveries
- [EY](https://www.ey.com/) — search for: Financial Reporting Developments—Contingencies
- [AICPA](https://www.aicpa.org/) — search for: AU-C Section 501—Audit Evidence—Specific Considerations

---

## Navigation

← [Back to Liabilities (400s)](README.md) | [Back to Main Guide](../../README.md)
