# ASC 910: Contractors—Construction

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> Specialized accounting for construction contractors including long-term contracts and project accounting.

## Overview

ASC 910 provides industry-specific guidance for construction contractors, supplementing the general revenue recognition guidance in ASC 606. Construction contracts often span multiple reporting periods and involve significant estimates, making proper accounting critical.

> **Core Principle (paraphrased):** Construction contractors recognize revenue over time when they create or enhance an asset the customer controls, or create an asset with no alternative use and have an enforceable right to payment.

---

## Scope

### Applies To

- General contractors
- Subcontractors
- Engineering firms
- Construction managers
- Specialty trade contractors
- Design-build contractors

### Contract Types

| Type | Description |
|------|-------------|
| **Fixed-price** | Agreed price regardless of costs |
| **Cost-plus** | Reimbursable costs plus fee |
| **Time-and-materials** | Labor rates plus materials |
| **Unit-price** | Price per unit of output |

---

## Revenue Recognition Under ASC 606

### Over-Time Recognition Criteria

Construction revenue is typically recognized **over time** when:

1. **Customer controls asset** — Work performed on customer's property, OR
2. **No alternative use** — Asset created has no alternative use AND contractor has enforceable right to payment for work completed

### Measuring Progress

| Method | Basis | When Used |
|--------|-------|-----------|
| **Cost-to-cost** | Costs incurred / Total estimated costs | Most common |
| **Units delivered** | Units completed / Total units | Unit-price contracts |
| **Survey of work** | Engineering estimates | Complex projects |
| **Time elapsed** | Time / Total duration | Service-type contracts |

### Cost-to-Cost Formula

```
Revenue Recognized = (Costs Incurred to Date / Total Estimated Costs) × Total Contract Price
```

---

## Practical Examples

### Example 1: Basic Cost-to-Cost Method

**Contract Information:**
- Fixed-price contract: $10,000,000
- Estimated total costs: $8,000,000

**Year 1:**
- Costs incurred: $2,400,000

**Calculation:**
- Percentage complete: $2,400,000 / $8,000,000 = 30%
- Revenue: 30% × $10,000,000 = $3,000,000
- Gross profit: $3,000,000 − $2,400,000 = $600,000

**Journal Entries (assuming $2,500,000 billed to date):**
```
Dr. Accounts Receivable (billed)         $2,500,000
Dr. Contract Asset (unbilled)              $500,000
    Cr. Revenue                                $3,000,000

Dr. Contract Costs (Cost of Revenue)     $2,400,000
    Cr. Cash/Accounts Payable                  $2,400,000
```

### Example 2: Change in Estimate

**Year 2—Revised estimate:**
- Total estimated costs now: $8,500,000
- Cumulative costs incurred: $5,950,000

**Calculation:**
- New percentage: $5,950,000 / $8,500,000 = 70%
- Cumulative revenue: 70% × $10,000,000 = $7,000,000
- Previously recognized: $3,000,000
- Year 2 revenue: $7,000,000 − $3,000,000 = $4,000,000

---

## Contract Costs

### Costs to Include

| Include | Exclude |
|---------|---------|
| Direct materials | General & administrative |
| Direct labor | Selling costs |
| Subcontractor costs | Wasted materials (abnormal) |
| Equipment costs | Idle equipment |
| Allocated indirect costs | Unallocated overhead |
| Project insurance | General insurance |

### Pre-Contract Costs

| Cost Type | Treatment |
|-----------|-----------|
| **Bid costs** | Expense as incurred |
| **Costs incurred in anticipation** | Expense unless all ASC 340-40-25-5 criteria are met: relate directly to an existing or specifically anticipated contract, generate or enhance resources for future performance, and are expected to be recovered |
| **Mobilization costs** | Often setup activities; capitalize as fulfillment costs only if the same three criteria are met |

### Cost Incurred Journal Entry

```
Dr. Contract Costs                       $500,000
    Cr. Cash/Accounts Payable                   $500,000
```

---

## Contract Modifications

### Types

| Type | Description | Treatment |
|------|-------------|-----------|
| **Change order** | Change in scope, price, or both | Account for as a modification once enforceable (ASC 606-10-25-10); estimate the price if it is still open |
| **Claim** | Additional compensation sought | Include only if there is an enforceable right, and only the amount that passes the variable consideration constraint |
| **Back charges** | Charges to subcontractors | Reduce contract costs |

### Change Order Accounting

**When the change is approved, or the right to payment is otherwise enforceable:**

*Adjust transaction price:*
```
Revised Contract Price = Original Price + Change Order
```

*Recalculate percentage complete and revenue*

### Claims

**Recognition criteria:**
- The contract or law gives an enforceable right to the additional amount
- The amount can be estimated (expected value or most likely amount)
- It is **probable** that including it will not cause a significant reversal of cumulative revenue (ASC 606-10-32-11)
- Evidence supports the claim

**Note:** US GAAP uses "probable"; "highly probable" is IFRS 15 wording. The test is about reversal of revenue, not collection.

---

## Loss Contracts

### When Estimated Costs Exceed Contract Price

**Recognize total loss immediately** when identified (ASC 605-35-25-45 to 25-47, which survived when ASC 606 replaced the rest of ASC 605-35):

```
Expected Loss = Total Estimated Costs − Total Contract Price
```

### Example—Loss Recognition

**Contract price:** $5,000,000
**Total estimated costs:** $5,500,000
**Expected loss:** $500,000

**Costs incurred to date:** $2,000,000
**Revenue recognized to date:** $1,818,182 (36.36% × $5,000,000)
**Loss already in the income statement:** $2,000,000 − $1,818,182 = $181,818

**Provision still needed:** $500,000 − $181,818 = **$318,182**, which equals $500,000 × (1 − 36.36%)

**Journal Entry—Accrue the Remaining Loss:**
```
Dr. Contract Costs (Provision for Loss)   $318,182
    Cr. Provision for Contract Losses            $318,182
```

Total loss recognized to date is then $181,818 + $318,182 = $500,000. Accruing the full $500,000 on top of the loss already recognized would double count.

---

## Progress Billings

### Billing vs. Revenue

Progress billings may differ from revenue recognized:

| Situation | Balance Sheet |
|-----------|---------------|
| Revenue > Billings | Contract Asset (asset) |
| Billings > Revenue | Contract Liability |

### Journal Entries

**Progress billing to customer:**
```
Dr. Accounts Receivable                 $1,000,000
    Cr. Progress Billings                      $1,000,000
```

**Balance sheet presentation:**
```
If Revenue > Billings:
    Contract Asset = Revenue Recognized − Progress Billings

If Billings > Revenue:
    Contract Liability = Progress Billings − Revenue Recognized
```

---

## Retainage

### Definition

Portion of progress billing withheld by customer until contract completion.

### Accounting

**Classify first:**
- If payment depends on further performance, completion, or customer acceptance, retainage is **not** a receivable. It is part of the net contract asset or contract liability for that contract, even though it has been billed.
- If only the passage of time remains, it is a receivable (ASC 606-10-45-4).
- See the [FASB Staff Educational Paper on retainage (April 2025)](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf). It did not change GAAP.

**At billing (unconditional retainage; use Contract Asset in place of Retainage Receivable if conditional):**
```
Dr. Retainage Receivable                 $100,000
Dr. Accounts Receivable                  $900,000
    Cr. Progress Billings                      $1,000,000
```

**On collection:**
```
Dr. Cash                                 $100,000
    Cr. Retainage Receivable                   $100,000
```

### Balance Sheet Presentation

- **Current** if expected within one year or the operating cycle, if longer
- **Noncurrent** if collection is expected beyond that

---

## Joint Ventures and Combining Contracts

### Construction Joint Ventures

**Accounting depends on structure:**

| Structure | Accounting |
|-----------|------------|
| Separate legal entity | Equity method or consolidation |
| Undivided interest | Proportionate consolidation |
| Contractual arrangement | Gross or net, depending on control |

### Combining Contracts

Under ASC 606-10-25-9, combine contracts entered into at or near the same time with the same customer (or its related parties) if **any one** of these is met:
- Negotiated as a package with a single commercial objective
- Consideration in one contract depends on the price or performance of the other
- The promised goods or services are a single performance obligation

### Segmenting Contracts

The old ASC 605-35 segmenting criteria are superseded. Under ASC 606, split a contract by identifying its **performance obligations**: goods or services that are capable of being distinct and are distinct within the context of the contract. Separate proposals or pricing alone do not decide it.

---

## Contract Asset and Liability Presentation

### Balance Sheet

**Contract Assets:**
- Costs incurred plus recognized profits
- Less progress billings
- If positive: Asset

**Contract Liabilities:**
- Progress billings exceed recognized revenue
- Deferred revenue (unearned)

### Example Presentation

| Component | Amount |
|-----------|--------|
| Costs incurred | $3,000,000 |
| Recognized gross profit | $500,000 |
| Less: Progress billings | $(2,800,000) |
| **Contract Asset** | **$700,000** |

---

## Disclosure Requirements

### ASC 606 Contract Disclosures

1. **Revenue disaggregation** by type, geography, timing
2. **Contract balances** — assets and liabilities
3. **Performance obligations** — description and timing
4. **Significant judgments** — estimates, changes
5. **Contract costs** — capitalized amounts

### Private Company Relief

Nonpublic entities may elect to omit several items, including quantitative disaggregation (ASC 606-10-50-7), most contract balance detail (50-11), remaining performance obligations or backlog (50-16), and contract cost disclosures (340-40-50-4). Opening and closing receivables, contract assets, and contract liabilities are still required.

### Construction-Specific Disclosures

1. Methods of measuring progress
2. Backlog of uncompleted contracts (optional for nonpublic entities)
3. Claims and change orders
4. Loss contract provisions

### Example Disclosure

> **Revenue Recognition:** The Company recognizes revenue from construction contracts over time using the cost-to-cost method to measure progress. Under this method, revenue is recognized in proportion to actual costs incurred relative to total estimated costs. Contract modifications are included in the transaction price when they are approved or otherwise create enforceable rights and obligations. Unpriced change orders and claims are included only to the extent it is probable that a significant reversal of cumulative revenue will not occur.
>
> The Company had contract assets of $X million and contract liabilities of $X million as of December 31, 20XX. Contract assets represent revenue recognized in excess of billings, while contract liabilities represent billings in excess of revenue recognized.

---

## Private Company Considerations

### Common Issues

- Smaller contracts, simpler estimates
- Related party subcontracting
- Owner-managed projects
- Cash basis record keeping (conversion needed)

### Practical Approaches

1. Develop robust estimate process
2. Document percentage-of-completion calculations
3. Consider the ASU 2025-05 credit loss expedient for current receivables and contract assets (annual periods beginning after December 15, 2025; see [ASC 326](../300-assets/asc-326-credit-losses.md))
4. Monitor for loss contracts
5. Track change orders and claims

---

## Common Audit Issues

1. **Estimate accuracy** — Cost-to-complete underestimated
2. **Loss recognition** — Delayed recognition of losses
3. **Change orders** — Recognized before approval
4. **Claims** — Overly aggressive recognition
5. **Percentage calculation** — Inconsistent methods
6. **Cutoff** — Costs in wrong period
7. **Related parties** — Subcontractor relationships
8. **Backlog** — Incomplete or inaccurate

---

## Comparison: Pre and Post ASC 606

| Aspect | Legacy (ASC 605-35) | Current (ASC 606) |
|--------|---------------------|-------------------|
| Methods | Percentage-of-completion, Completed contract | Over time (commonly measured cost-to-cost) or point in time; no completed-contract method |
| Criteria | Different for each method | Uniform over-time criteria |
| Losses | Immediate recognition | Same (ASC 605-35-25-45 to 25-47 retained) |
| Modifications | Various approaches | Specific guidance |

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 910](https://asc.fasb.org/)
- [AICPA](https://www.aicpa.org/) — search for: Construction Contractors Guide
- [Construction Financial Management Association](https://www.cfma.org/)
- [KPMG Financial Reporting View](https://frv.kpmg.us/) — search for: Revenue for Construction

---

## Navigation

← [Back to Industry (900s)](README.md) | [Main Guide](../../README.md)
