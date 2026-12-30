# ASC 842: Leases

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> The comprehensive lease accounting standard requiring recognition of most leases on the balance sheet.

## Overview

ASC 842 fundamentally changed lease accounting by requiring lessees to recognize most leases on the balance sheet as a right-of-use (ROU) asset and lease liability. This provides more transparency about lease obligations.

**Core Principle (paraphrased):**
A lessee should recognize assets and liabilities for leases with a term of more than 12 months.

---

## Scope

### Applies To:
- Leases of property, plant, and equipment
- Subleases
- Sale and leaseback transactions

### Does NOT Apply To:
- Leases of intangible assets (ASC 350)
- Leases to explore for or use natural resources (ASC 930, 932)
- Leases of biological assets (ASC 905)
- Leases of inventory (ASC 330)
- Leases of assets under construction (ASC 360)
- Service concession arrangements (ASC 853)

---

## Effective Dates

| Entity Type | Effective Date |
|-------------|----------------|
| Public business entities (and certain not-for-profit conduit bond obligors) | Fiscal years beginning after 12/15/2018 |
| All other entities | Fiscal years beginning after 12/15/2021; interim periods within fiscal years beginning after 12/15/2022 |
| ASU 2023-01 (common control arrangements) | All entities: fiscal years beginning after 12/15/2023 |

---

## Key Definitions

### Lease Definition

A contract (or part of a contract) that conveys the right to control the use of identified property, plant, or equipment (an identified asset) for a period of time in exchange for consideration.

**Two Key Questions:**

| Question | Consideration |
|----------|---------------|
| Is there an identified asset? | Explicitly or implicitly specified; supplier cannot have substantive substitution right |
| Does customer control use? | Right to obtain substantially all economic benefits AND right to direct use |

### Lease Term

The non-cancelable period plus:
- Periods covered by renewal options the lessee is reasonably certain to exercise
- Periods covered by termination options the lessee is reasonably certain NOT to exercise
- Periods covered by an option to extend (or not to terminate) that the **lessor** controls, regardless of likelihood

### Lease Payments

Include:
- Fixed payments (less lease incentives)
- Variable payments based on index or rate
- Exercise price of purchase option (if reasonably certain)
- Payments for penalties for terminating (if lease term reflects termination)
- Amounts **probable** of being owed by the lessee under residual value guarantees

---

## Lessee Accounting

### Recognition

At commencement date, recognize:
1. **Right-of-Use (ROU) Asset** = Lease liability + Initial direct costs + Prepaid lease payments - Lease incentives received
2. **Lease Liability** = Present value of lease payments

### Classification

| Type | Criteria (any ONE) |
|------|-------------------|
| **Finance Lease** | Transfer of ownership at end |
| | Purchase option reasonably certain to be exercised |
| | Lease term is major part of remaining economic life (≈75%) |
| | Present value of payments is substantially all of fair value (≈90%) |
| | Asset is specialized with no alternative use to lessor |
| **Operating Lease** | Does not meet any finance lease criteria |

### Subsequent Measurement

**Finance Lease:**

| Component | Measurement |
|-----------|-------------|
| ROU Asset | Amortize (typically straight-line) |
| Lease Liability | Effective interest method |
| Expense Pattern | Front-loaded (interest + amortization) |

**Operating Lease:**

| Component | Measurement |
|-----------|-------------|
| ROU Asset | Calculated to achieve straight-line expense |
| Lease Liability | Effective interest method |
| Expense Pattern | Straight-line single lease expense |

### Journal Entries

**At Commencement (Operating Lease):**
```
Dr. Right-of-Use Asset           $XXX
    Cr. Lease Liability                  $XXX
```

**Monthly Payment (Operating Lease):**
```
Dr. Lease Expense                $XXX (straight-line cost)
Dr. Lease Liability              $XXX (payment less interest accretion)
    Cr. Right-of-Use Asset               $XXX (straight-line cost less interest accretion)
    Cr. Cash                             $XXX (payment)
```

**Note:** For operating leases, the ROU asset is adjusted so that lease expense is straight-line.

---

## Lessor Accounting

### Classification

| Type | Criteria |
|------|----------|
| **Sales-Type Lease** | Meets ANY finance lease criterion from lessee perspective |
| **Direct Financing Lease** | Does not meet sales-type criteria BUT present value of lease payments plus any residual value guaranteed by the lessee **or a third party** = substantially all of fair value AND collection is probable |
| **Operating Lease** | Does not meet sales-type or direct financing criteria |

### Accounting Treatment

**Sales-Type Lease:**
- Derecognize asset
- Recognize net investment in lease (receivable + unguaranteed residual)
- Recognize selling profit/loss upfront (if collectibility is probable)
- Recognize interest income over lease term

**Direct Financing Lease:**
- Derecognize asset
- Recognize net investment in lease
- Defer selling profit in net investment (recognize any selling loss immediately)
- Recognize interest income over lease term

**Operating Lease:**
- Continue to recognize asset
- Depreciate asset
- Recognize lease income (generally straight-line)

---

## Short-Term Lease Exception

### Policy Election

Lessees may elect to not recognize ROU assets and lease liabilities for leases with:
- Lease term of 12 months or less at commencement
- No purchase option the lessee is reasonably certain to exercise

**Apply:** By class of underlying asset

**If Elected:** Recognize lease payments as expense (generally straight-line)

---

## Practical Expedients

### Transition Practical Expedients (Package)

Entities may elect to not reassess:
1. Whether expired/existing contracts are or contain leases
2. Lease classification for expired/existing leases
3. Initial direct costs for existing leases

### Ongoing Practical Expedients

| Expedient | Description | Available To |
|-----------|-------------|--------------|
| **Combine lease and non-lease components** | Account for as single lease component | Lessees (by class of underlying asset); lessors, if timing and pattern of transfer match and the lease component would be an operating lease |
| **Risk-free discount rate** | Use risk-free rate instead of incremental borrowing rate, by class of underlying asset | Lessees that are not public business entities |
| **Portfolio approach** | Apply to portfolio of leases with similar characteristics | All entities |

---

## Variable Lease Payments

### Types

| Type | Treatment |
|------|-----------|
| **Based on index or rate** | Include in lease liability using the index or rate at commencement. Later changes are **expensed as incurred**; they do not by themselves remeasure the liability |
| **Based on usage or performance** | Recognize in expense when incurred |

### Common Examples

- **CPI adjustments** — Include in lease liability at the commencement-date index; expense later increases as incurred
- **Percentage of sales** — Expense as incurred (performance-based)
- **Property taxes/insurance passed through** — Not a separate component (no good or service is transferred). If variable, expense as incurred
- **Common area maintenance** — A non-lease component, unless the combining expedient is elected

---

## Lease Modifications

### Definition

A change not part of original terms—e.g., adding space, extending term, changing payments.

### Accounting

| Scenario | Treatment |
|----------|-----------|
| Grants an additional right of use **and** the price increase is commensurate with its standalone price | Account for as separate lease |
| Other modifications | Reassess classification, remeasure lease liability at a current discount rate, and adjust ROU asset |

### Remeasurement Events

- Change in lease term (reassess options)
- Change in probability of purchase option exercise
- Change in amounts probable of being owed under residual value guarantee
- Resolution of a contingency that makes variable payments fixed

**Not a remeasurement event:** a change in the index or rate alone (such as an annual CPI adjustment). U.S. GAAP differs from IFRS 16 here. When the liability is remeasured for another reason, use the index or rate at that date. Source: [Deloitte Roadmap 8.5](https://dart.deloitte.com/USDART/home/codification/broad-transactions/asc842-10/roadmap-leasing/chapter-8-lessee-accounting/8-5-remeasurement-lease-liability)

---

## Sale and Leaseback Transactions

### If Sale Qualifies (Transfer of Control Under ASC 606)

A transfer is **not** a sale if the leaseback would be a finance lease (seller-lessee) or sales-type lease (buyer-lessor), or if the seller-lessee holds a repurchase option, unless the option is at fair value and substantially similar assets are readily available.

**Seller-Lessee:**
- Derecognize asset
- Recognize the **full** gain or loss immediately, adjusted for off-market terms (excess proceeds are additional financing; a shortfall is prepaid rent)
- Recognize ROU asset and lease liability for the leaseback as for any other operating lease

U.S. GAAP does not limit the gain to the rights transferred; that is the IFRS 16 rule. Source: [KPMG comparison](https://kpmg.com/us/en/articles/2023/sale-leaseback-ifrs-accounting-standards-us-gaap.html)

**Buyer-Lessor:**
- Apply acquisition guidance
- Apply lessor accounting

### If Sale Does NOT Qualify

**Seller-Lessee:**
- Continue to recognize asset
- Account for proceeds as financing liability

---

## Disclosure Requirements

### Lessees

**Qualitative:**
- Nature of leases (description, basis for variable payments, existence of options)
- Significant assumptions and judgments

**Quantitative:**
- Finance lease cost (amortization, interest)
- Operating lease cost
- Short-term lease cost
- Variable lease cost
- Sublease income
- Cash paid for leases
- ROU assets obtained in exchange for lease liabilities
- Weighted-average remaining lease term
- Weighted-average discount rate
- Maturity analysis of lease liabilities

### Lessors

- Nature of leases
- Significant assumptions and judgments
- Table of lease income by component
- Maturity analysis of lease receivables
- Information about residual assets

---

## Practical Examples

### Example 1: Operating Lease Recognition

**Facts:**
- 5-year building lease
- Annual payments: $100,000 (paid at year-end)
- Lessee's incremental borrowing rate: 5%
- No purchase option, renewal option, or residual guarantee

**Calculate Lease Liability:**

Present value of 5 payments of $100,000 at 5%:
$100,000 × 4.3295 = $432,948

**At Commencement:**
```
Dr. Right-of-Use Asset           $432,948
    Cr. Lease Liability                  $432,948
```

**Year 1:**

| Period | Beginning Liability | Interest (5%) | Payment | Ending Liability |
|--------|--------------------:|-------------:|--------:|----------------:|
| Year 1 | $432,948 | $21,647 | $100,000 | $354,595 |

Annual Lease Expense (straight-line): $100,000

**Year 1 Entry:**
```
Dr. Lease Expense                $100,000
Dr. Lease Liability               $78,353
    Cr. Right-of-Use Asset               $78,353
    Cr. Cash                             $100,000
```

ROU asset reduction = straight-line expense $100,000 − interest accretion $21,647 = $78,353. The ROU asset and lease liability both end Year 1 at $354,595.

**Note:** The ROU asset adjustment ensures straight-line expense.

---

### Example 2: Finance Lease Recognition

**Facts:**
- 5-year equipment lease
- Annual payments: $50,000 (paid at year-end)
- Purchase option at end: $5,000 (reasonably certain to exercise)
- Lessee's incremental borrowing rate: 6%
- Fair value of equipment: $230,000
- Remaining useful life of equipment: 8 years

**Calculate Lease Liability:**

Present value at 6%:
- 5 payments of $50,000: $50,000 × 4.2124 = $210,618
- Purchase option: $5,000 × 0.7473 = $3,737
- **Total:** $214,355

**At Commencement:**
```
Dr. Right-of-Use Asset           $214,355
    Cr. Lease Liability                  $214,355
```

**Year 1:**

Interest: $214,355 × 6% = $12,861
Amortization: $214,355 / 8 years = $26,794
Reduction of liability: $50,000 − $12,861 = $37,139

```
Dr. Interest Expense             $12,861
Dr. Lease Liability              $37,139
Dr. Amortization Expense         $26,794
    Cr. Accumulated Amortization         $26,794
    Cr. Cash                             $50,000
```

**Why 8 years, not 5:** when ownership transfers or the lessee is reasonably certain to exercise a purchase option, the ROU asset is amortized over the asset's useful life. Otherwise use the shorter of the lease term and the useful life (ASC 842-20-35-8).

---

## Private Company Considerations

### Risk-Free Rate Practical Expedient

Private companies may use a risk-free discount rate (e.g., US Treasury rate) instead of incremental borrowing rate.

**Considerations:**
- Simpler to determine
- Generally results in higher lease liability (lower discount rate)
- Elect and disclose by class of underlying asset (ASU 2021-09)
- The rate implicit in the lease must still be used whenever it is readily determinable, even in an elected class ([Eide Bailly summary](https://www.eidebailly.com/insights/articles/2021/12/accounting-policy-election-to-use-the-risk-free-rate-in-asc-842-lessees))

### Common Control Lease Arrangements (ASU 2023-01)

**Issue 1, optional (private companies, and not-for-profits that are not conduit bond obligors):**
- Use written terms and conditions to determine whether a lease exists, and to classify and account for it, without assessing legal enforceability
- Elected arrangement by arrangement
- Not available if nothing is in writing. Then assess legally enforceable terms

**Issue 2, required (ALL entities):**
- A common control lessee amortizes leasehold improvements over their useful life to the common control group, as long as it controls use of the underlying asset. If the lessor itself leases the asset from an unrelated party, the period is capped at that lease's term
- When the lessee no longer controls use of the asset, the remaining balance is accounted for as a transfer through equity

Sources: [KPMG on Issue 1](https://kpmg.com/kpmg-us/content/dam/kpmg/frv/pdf/2023/defining-issues-asu-leases-common-control.pdf), [Grant Thornton on Issue 2](https://www.grantthornton.com/insights/articles/audit/2023/snapshot/april/new-leasing-guidance-for-entities-under-common-control)

### Related-Party Leases

Key considerations:
- Determine if arrangement is a lease
- Account for legally enforceable terms, or written terms if the ASU 2023-01 election is made
- Do not restate rent to a market rate; account for the stated terms and make related-party disclosures (ASC 850)

---

## Common Implementation Issues

1. **Lease Identification** — Missing embedded leases in service contracts
2. **Discount Rate** — Using wrong rate or inconsistent rates
3. **Lease Term** — Not properly evaluating renewal options
4. **Lease vs. Non-Lease Components** — Improper allocation
5. **Variable Payments** — Including usage-based payments in liability
6. **Modifications** — Not remeasuring when required

---

## Embedded Leases

### When Service Contract May Contain Lease

Evaluate if supplier provides use of identified asset that customer controls.

**Examples:**
- Dedicated equipment in outsourcing arrangements
- Specified data center space
- Vehicle in transportation contract

**If Embedded Lease Exists:**
- Separate lease and non-lease components
- Apply ASC 842 to lease component

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 842](https://asc.fasb.org/)
- [FASB](https://www.fasb.org/) — search for: Lease Implementation Q&As
- [KPMG Financial Reporting View](https://frv.kpmg.us/) — search for: Leases
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Leases Guide
- [Deloitte Accounting Research Tool (DART)](https://dart.deloitte.com/USDART/home) — search for: Applying the New Leasing Standard
- [EY](https://www.ey.com/) — search for: Lease Accounting Guide

---

## Navigation

← [Back to Liabilities (400s)](README.md) | [Back to Main Guide](../../README.md)
