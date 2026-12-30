# Construction Contractors — Industry Guide

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

[← Back to Main Guide](../../README.md) | [← Industry Guides](README.md)

> **Note:** This guide is for informational purposes only. Construction accounting involves significant judgment and complexity. Always verify current requirements with the [FASB Codification](https://asc.fasb.org/) and consult with qualified professionals for your specific situation.

---

## Table of Contents

1. [Overview](#overview)
2. [Applicable Standards](#applicable-standards)
3. [Revenue Recognition (ASC 606)](#revenue-recognition-asc-606)
4. [Contract Costs (ASC 340-40)](#contract-costs-asc-340-40)
5. [Balance Sheet Presentation](#balance-sheet-presentation)
6. [Loss Contracts](#loss-contracts)
7. [Change Orders and Claims](#change-orders-and-claims)
8. [Joint Ventures](#joint-ventures)
9. [Equipment and Fixed Assets](#equipment-and-fixed-assets)
10. [Bonding and Surety](#bonding-and-surety)
11. [Work-in-Progress (WIP) Schedules](#work-in-progress-wip-schedules)
12. [Financial Statement Presentation](#financial-statement-presentation)
13. [Disclosure Requirements](#disclosure-requirements)
14. [Tax vs. GAAP Differences](#tax-vs-gaap-differences)
15. [Key Financial Ratios](#key-financial-ratios)
16. [Common Audit Issues](#common-audit-issues)
17. [Private Company Considerations](#private-company-considerations)
18. [Sample Journal Entries](#sample-journal-entries)
19. [Sample Disclosures](#sample-disclosures)
20. [External Resources](#external-resources)

---

## Overview

Construction accounting is one of the most complex areas in U.S. GAAP due to the long-term nature of contracts, multiple performance obligations, variable consideration, and the need for significant estimates.

### What Makes Construction Unique

| Factor | Impact on Accounting |
|--------|---------------------|
| Long-term contracts | Revenue recognized over time |
| Progress billings | Billings often differ from revenue earned |
| Retainage | Portion of billings held until project completion |
| Change orders | Variable consideration requiring estimation |
| Claims | Complex recognition criteria |
| Joint ventures | Consolidation and equity method considerations |
| Bonding requirements | Financial statement presentation matters |
| Heavy equipment | Significant fixed asset accounting |

### Types of Construction Contracts

| Contract Type | Description | Risk Profile |
|--------------|-------------|--------------|
| **Fixed-Price (Lump Sum)** | Set price regardless of actual costs | High risk to contractor |
| **Cost-Plus** | Reimbursement of costs plus markup | Low risk to contractor |
| **Time and Materials** | Labor rates plus materials at cost | Medium risk |
| **Unit Price** | Fixed price per unit of work | Medium risk |
| **Guaranteed Maximum Price (GMP)** | Cost-plus with ceiling | Medium-high risk |

---

## Applicable Standards

| Standard | Topic | Key Relevance |
|----------|-------|---------------|
| **ASC 606** | Revenue from Contracts with Customers | Primary revenue recognition guidance |
| **ASC 340-40** | Other Assets and Deferred Costs—Contracts with Customers | Capitalizing costs to obtain or fulfill contracts |
| **ASC 605-35** | Provision for Losses (only this part survives) | Loss contracts |
| **ASC 310-10** | Receivables | Billed amounts and unconditional retainage |
| **ASC 326-20** | Credit Losses | Allowance on receivables and contract assets |
| **ASC 323** | Equity Method Investments | Investor accounting for joint ventures |
| **ASC 805-60** | Joint Venture Formations | A joint venture's own opening balance sheet (formations on or after January 1, 2025) |
| **ASC 360** | Property, Plant, and Equipment | Heavy equipment |
| **ASC 410** | Asset Retirement Obligations | Environmental remediation |
| **ASC 420** | Exit or Disposal Costs | Project wind-down |
| **ASC 450** | Contingencies | Claims and litigation |
| **ASC 460** | Guarantees | Guarantees of joint venture or affiliate debt or performance (a guarantee of the contractor's own performance is outside its scope) |
| **ASC 842** | Leases | Equipment leases |
| **ASC 910** | Contractors—Construction | Industry-specific guidance |

---

## Revenue Recognition (ASC 606)

### The Five-Step Model Applied to Construction

#### Step 1: Identify the Contract

**Contract Criteria (ALL must be met):**
- [ ] Parties have approved the contract
- [ ] Rights of each party are identifiable
- [ ] Payment terms are identifiable
- [ ] Contract has commercial substance
- [ ] Collection is probable

**Construction-Specific Considerations:**

```
Common Contract Forms:
- AIA (American Institute of Architects) contracts
- ConsensusDocs
- EJCDC (Engineers Joint Contract Documents Committee)
- Custom owner-contractor agreements

Red Flags for Contract Existence:
- Unsigned contracts with work already begun
- Verbal agreements for "extra work"
- Letters of intent without binding terms
- Contracts with customers having significant credit risk
```

#### Step 2: Identify Performance Obligations

**Single vs. Multiple Performance Obligations:**

Most construction contracts contain a **single performance obligation** because:
- The contractor provides a significant integration service
- Goods and services are highly interdependent
- The customer contracted for a combined output (the completed project)

**When Multiple Performance Obligations May Exist:**

| Scenario | Likely Separate? | Rationale |
|----------|-----------------|-----------|
| Building + parking structure | Maybe | Depends on integration |
| Construction + 2-year maintenance | Yes | Maintenance is distinct |
| Design + build | Maybe | Depends on contract terms |
| Multiple buildings, same site | Maybe | Depends on interdependence |
| Phased construction | Usually No | Continuous integration |

**Example Analysis:**

```
Contract: Build office building with 5-year HVAC maintenance agreement

Analysis:
1. Construction of building
   - Highly integrated service
   - Single performance obligation

2. HVAC maintenance
   - Customer could purchase separately
   - Does not significantly modify building
   - Separate performance obligation

Result: TWO performance obligations
- Allocate transaction price between construction and maintenance
- Recognize construction revenue over time
- Recognize maintenance revenue over 5 years
```

#### Step 3: Determine the Transaction Price

**Components of Transaction Price:**

| Component | Description | Construction Example |
|-----------|-------------|---------------------|
| Fixed consideration | Base contract price | $10,000,000 lump sum |
| Variable consideration | Amounts that may vary | Incentives, liquidated damages, claims |
| Constraining variable consideration | Limit on variable amounts | Include only to the extent a significant revenue reversal is **probable not to occur** (ASC 606-10-32-11) |
| Significant financing | Time value of money | Rare in construction |
| Noncash consideration | Non-monetary items | Land, equipment |
| Consideration payable to customer | Amounts paid or credited to customer | Rebates, credits, or payments not for a distinct good or service |

**Variable Consideration in Construction:**

```
Common Sources of Variable Consideration:
├── Incentive payments (early completion bonuses)
├── Penalty clauses (liquidated damages)
├── Performance bonuses (LEED certification)
├── Award fees
├── Claims
├── Unpriced change orders
└── Price escalation clauses

Estimation Methods:
1. Expected Value: Probability-weighted amounts (multiple outcomes)
2. Most Likely Amount: Single most likely outcome (binary outcomes)
```

**Example — Estimating Variable Consideration:**

```
Contract Details:
- Base contract: $5,000,000
- Early completion bonus: $200,000 if done by March 1
- Late penalty: $10,000/day after April 1

Management Assessment (as of December 31):
- 70% probability of completion by March 1 (bonus)
- 25% probability of completion March 2-31 (no bonus, no penalty)
- 5% probability of completion after April 1 (assume 15 days late)

Expected Value Calculation:
  $200,000 × 70%     = $140,000 (bonus)
  $0 × 25%           = $0
  ($150,000) × 5%    = ($7,500) (penalty)
                       --------
  Net variable       = $132,500

Constraint Analysis:
Is it probable that including $132,500 will NOT cause a significant
reversal of cumulative revenue?
- History of similar projects suggests yes
- Include $132,500 in transaction price

Total Transaction Price: $5,132,500
```

> **"Probable" vs. "highly probable":** US GAAP uses **probable** (likely to occur, as defined in ASC 450). "Highly probable" is IFRS 15 wording. The standard sets no percentage, and the test is about reversal of revenue, not collection.

#### Step 4: Allocate the Transaction Price

When multiple performance obligations exist, allocate based on **relative standalone selling prices**.

**Methods for Estimating Standalone Selling Price:**

| Method | Description | When to Use |
|--------|-------------|-------------|
| Adjusted market assessment | Market price for similar services | Competitive market exists |
| Expected cost plus margin | Cost + reasonable margin | Customized services |
| Residual approach | Transaction price less other SSPs | Highly variable pricing |

**Example — Allocation:**

```
Contract: Build hospital ($50M) + 3-year maintenance ($3M stated)

Standalone Selling Prices:
- Hospital construction: $50,000,000 (expected cost + margin)
- 3-year maintenance: $2,400,000 (market rate is $800K/year)

Total SSP: $52,400,000
Total Transaction Price: $53,000,000

Allocation:
- Hospital: $53M × ($50M ÷ $52.4M) = $50,572,519
- Maintenance: $53M × ($2.4M ÷ $52.4M) = $2,427,481
```

#### Step 5: Recognize Revenue

**Over Time Recognition (Most Construction Contracts)**

Construction contracts typically qualify for **over time** recognition because:

| Criterion | Test | Construction Application |
|-----------|------|-------------------------|
| **ASC 606-10-25-27(a)** | Customer simultaneously receives and consumes benefits | Rarely applies |
| **ASC 606-10-25-27(b)** | Contractor's performance creates/enhances asset customer controls | **Usually applies** — building on customer's land |
| **ASC 606-10-25-27(c)** | Asset has no alternative use + enforceable right to payment | Often applies for custom construction |

**Measuring Progress — Input vs. Output Methods**

| Method | Description | Pros | Cons |
|--------|-------------|------|------|
| **Cost-to-Cost (Input)** | Costs incurred ÷ Total estimated costs | Most common, objective | Front-loaded if materials purchased early |
| **Units of Delivery (Output)** | Units delivered ÷ Total units | Direct measure | May not reflect effort |
| **Surveys/Appraisals (Output)** | Third-party assessment | Independent | Costly, subjective |
| **Milestones (Output)** | Milestones achieved | Simple | May not reflect continuous progress |

### Cost-to-Cost Method (Most Common)

**Formula:**

```
                    Costs Incurred to Date
Percent Complete = ─────────────────────────────
                   Total Estimated Contract Costs

Revenue to Date = Percent Complete × Total Transaction Price

Current Period Revenue = Revenue to Date − Revenue Previously Recognized
```

**Comprehensive Example:**

```
ABC Construction — Highway Project
Contract Price: $10,000,000
Estimated Total Costs: $8,500,000
Contract Duration: 3 years

                          Year 1      Year 2      Year 3
                          ──────      ──────      ──────
Costs Incurred (Year)     $2,550,000  $3,400,000  $2,890,000
Cumulative Costs          $2,550,000  $5,950,000  $8,840,000
Est. Total Costs          $8,500,000  $8,500,000  $8,840,000

Percent Complete:
  $2,550,000 ÷ $8,500,000     30%
  $5,950,000 ÷ $8,500,000                70%
  $8,840,000 ÷ $8,840,000                           100%

Revenue Recognized:
  $10,000,000 × 30%       $3,000,000
  $10,000,000 × 70%                   $7,000,000
  $10,000,000 × 100%                              $10,000,000

Revenue (Current Period):
  Year 1: $3,000,000 − $0             = $3,000,000
  Year 2: $7,000,000 − $3,000,000     = $4,000,000
  Year 3: $10,000,000 − $7,000,000    = $3,000,000

Gross Profit:
  Year 1: $3,000,000 − $2,550,000     = $450,000
  Year 2: $4,000,000 − $3,400,000     = $600,000
  Year 3: $3,000,000 − $2,890,000     = $110,000
                                        ────────
  Total Gross Profit                  = $1,160,000

Verification: $10,000,000 − $8,840,000 = $1,160,000 ✓
```

### Costs to Exclude from Progress Measurement

**ASC 606-10-55-21** calls for adjusting an input method when a cost does not depict progress:

| Cost Type | Treatment | Example |
|-----------|-----------|---------|
| **Uninstalled materials** | Exclude from progress **and** recognize revenue equal to cost, only if all four conditions below are met | Elevators delivered but not installed |
| **Inefficiencies** | Expense as incurred | Rework, wasted materials |
| **Unexpected costs** | May indicate contract loss | Weather delays |
| **Subcontractor mobilization** | May need allocation | Payments before work |

**When the zero-margin adjustment applies (ASC 606-10-55-21(b)).** All four conditions must be met at contract inception:

1. The good is not distinct
2. The customer is expected to **obtain control** of it significantly before receiving the related services
3. Its cost is **significant** relative to total expected contract costs
4. The contractor buys it from a **third party** and is not significantly involved in designing and manufacturing it

This is not a blanket exclusion; many uninstalled materials will not meet the test ([Kreischer Miller](https://www.kmco.com/wp-content/uploads/Uninstalled-Materials-Whitepaper_Kreischer_Miller.pdf)). If control has **not** passed to the customer (for example, stock in your own warehouse that could go to another job), the material is **inventory**: no cost of revenue and no revenue.

**Example — Uninstalled Materials:**

```
Facts:
- Contract price: $5,000,000
- Total estimated costs: $4,000,000
- At year-end: $1,500,000 costs incurred
- Includes $400,000 of uninstalled materials that meet all four conditions
- Billed to date: $1,500,000

Calculation WITH Adjustment:
Costs for progress: $1,500,000 − $400,000 = $1,100,000
Percent complete: $1,100,000 ÷ ($4,000,000 − $400,000) = 30.56%

Remove the materials from the numerator, the denominator, AND the price:
Revenue from progress: ($5,000,000 − $400,000) × 30.56% = $1,405,556
Revenue from materials (at cost): $400,000
Total revenue: $1,805,556
Cost of revenue: $1,100,000 + $400,000 = $1,500,000
Gross profit: $305,556 (none of it from the materials)

Journal Entry:
Dr. Accounts Receivable (billed)    $1,500,000
Dr. Contract Asset (unbilled)         $305,556
    Cr. Contract Revenue                        $1,805,556
```
*(Computed with the unrounded percentage, 1.1 ÷ 3.6. The method follows Example 19, ASC 606-10-55-187 to 55-192.)*

---

## Contract Costs (ASC 340-40)

### Costs to Obtain a Contract

| Cost Type | Capitalize? | Rationale |
|-----------|-------------|-----------|
| Bid preparation costs | **No** | Incurred regardless of winning |
| Sales commissions | **Yes** | Incremental to obtaining contract |
| Legal fees to negotiate or draft | Usually **No** | Incurred whether or not the contract is won. Capitalize only a fee payable solely because the contract was obtained |
| Travel to bid | **No** | Would have been incurred anyway |

**Practical Expedient:** If the amortization period would be one year or less, costs to *obtain* a contract may be expensed as incurred (ASC 340-40-25-4). It does not cover costs to *fulfill* a contract.

### Costs to Fulfill a Contract

**Capitalize as an asset only if ALL criteria are met (ASC 340-40-25-5) and no other Topic applies:**
1. Costs relate directly to an existing or specifically anticipated contract
2. Costs generate/enhance resources to satisfy future performance obligations
3. Costs are expected to be recovered

**Most job costs are not capitalized.** On an over-time contract, the costs of work already performed are **expensed as cost of revenue** as performance occurs (ASC 340-40-25-8). The usual fulfillment asset is a setup cost, such as mobilization, that supports *future* performance.

**Construction Cost Categories:**

| Cost Category | Examples | Charge to the Job (Contract Cost)? |
|--------------|----------|-------------|
| **Direct materials** | Lumber, concrete, steel | Yes (inventory until used or controlled by the customer) |
| **Direct labor** | Carpenters, electricians | Yes |
| **Subcontractor costs** | Plumbing sub, electrical sub | Yes |
| **Equipment costs** | Crane rental, equipment depreciation | Yes (allocated) |
| **Insurance** | Builder's risk, workers comp | Yes (job-specific) |
| **Permits** | Building permits | Yes |
| **Engineering/architecture** | Plan review, as-built drawings | Yes |
| **Site supervision** | Project manager, superintendent | Yes |
| **Job office costs** | Trailers, utilities on site | Yes |
| **Mobilization and setup** | Moving equipment, site setup | Yes; capitalize and amortize if the three criteria are met |
| **G&A overhead** | Corporate office | **No** |
| **Selling costs** | Marketing | **No** |
| **Abnormal waste** | Rework from negligence | **No** |

### Pre-Contract Costs

```
Timing of Cost Recognition:

        Contract           Contract
        Pursuit            Award
           │                 │
           ▼                 ▼
    ───────┼─────────────────┼──────────────────►
           │                 │
    [Bid Costs]        [Project Costs]
    Expense as         Contract costs: expense as
    incurred           work is performed; defer only
                       qualifying fulfillment costs

Exception: Costs incurred before award may be deferred if they relate to
a specifically anticipated contract and meet all three fulfillment
criteria (ASC 340-40-25-5).
```

---

## Balance Sheet Presentation

### Contract Assets and Liabilities

**Definitions:**

| Term | Definition | Common Name |
|------|------------|-------------|
| **Contract Asset** | Right to consideration that is conditional on something other than the passage of time | Costs and estimated earnings in excess of billings; Underbillings |
| **Contract Liability** | Obligation to transfer goods/services for consideration received or due | Billings in excess of costs and estimated earnings; Overbillings |
| **Receivable** | Unconditional right to consideration (only time must pass) | Accounts receivable |
| **Retainage** | Amounts billed but held by customer | Receivable **only if unconditional**; otherwise part of the net contract asset or liability |

### Balance Sheet Presentation Example

```
                        ABC CONSTRUCTION COMPANY
                            BALANCE SHEET
                         December 31, 20X5

ASSETS
Current Assets:
  Cash and cash equivalents                    $   850,000
  Accounts receivable                            2,400,000
  Retainage receivable (unconditional)           1,200,000
  Contract assets (including conditional
    retainage of $X)                             1,850,000
  Inventory - construction materials               450,000
  Prepaid expenses                                 125,000
                                               ───────────
    Total current assets                         6,875,000

Property and Equipment:
  Construction equipment                         8,500,000
  Vehicles                                       1,200,000
  Office equipment                                 150,000
  Less: accumulated depreciation                (4,100,000)
                                               ───────────
    Total property and equipment, net            5,750,000

Other Assets:
  Retainage receivable (unconditional),
    noncurrent                                     800,000
                                               ───────────
    TOTAL ASSETS                               $13,425,000
                                               ===========

LIABILITIES AND STOCKHOLDERS' EQUITY
Current Liabilities:
  Accounts payable - trade                     $ 1,650,000
  Accounts payable - retainage                     620,000
  Contract liabilities (net of conditional
    retainage of $X)                             1,100,000
  Accrued expenses                                 380,000
  Current portion of equipment loans               450,000
                                               ───────────
    Total current liabilities                    4,200,000

Long-term Liabilities:
  Equipment loans, net of current portion        2,100,000
                                               ───────────
    Total liabilities                            6,300,000

Stockholders' Equity:
  Common stock                                     100,000
  Retained earnings                              7,025,000
                                               ───────────
    Total stockholders' equity                   7,125,000
                                               ───────────
    TOTAL LIABILITIES AND EQUITY               $13,425,000
                                               ===========
```

### Project-Level Presentation

**Important:** Contract assets/liabilities are determined at the **contract level**, not aggregated across all contracts.

```
Contract Analysis at Year-End:

Contract    Costs      Estimated    Revenue     Billings    Asset/
            to Date    Profit       to Date     to Date     (Liability)
────────    ────────   ─────────    ─────────   ─────────   ───────────
Project A   $2,000,000 $500,000     $2,500,000  $2,200,000  $300,000 Asset
Project B   $1,500,000 $300,000     $1,800,000  $2,100,000  ($300,000) Liab
Project C   $800,000   $200,000     $1,000,000  $900,000    $100,000 Asset
Project D   $3,000,000 $600,000     $3,600,000  $3,800,000  ($200,000) Liab
                                                            ───────────
                                                Contract Assets:  $400,000
                                                Contract Liabs:  ($500,000)

DO NOT net to ($100,000) liability!
Present gross on balance sheet.
```

### Retainage

**What is Retainage?**

Retainage (or retention) is a portion of billings (typically 5-10%) withheld by the customer until project completion or satisfaction of conditions.

**Step 1: Is it a receivable?**

| What must still happen before payment | Presentation |
|-----------|---------------|
| Further performance, completion, or customer acceptance (**conditional**) | Part of the **net** contract asset or contract liability for that contract, even though billed |
| Only the passage of time (**unconditional**) | Receivable |

Conditional retainage and overbilling on the *same* contract are netted. Gross amounts may be shown parenthetically or in a note. See the [FASB Staff Educational Paper on retainage (April 1, 2025)](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf), which explained existing GAAP without changing it. There is **no** private company alternative for retainage.

**Step 2: Current or noncurrent?**

| Condition | Classification |
|-----------|---------------|
| Due within one year or the operating cycle, if longer (contractors' cycles often exceed a year; disclose it) | Current asset |
| Due beyond that | Noncurrent asset |

**Journal Entries:**

```
Billing with 10% Retainage (unconditional):
Dr. Accounts Receivable            $900,000
Dr. Retainage Receivable           $100,000
    Cr. Billings on Contract                  $1,000,000
(If the retainage is conditional, keep the $100,000 in a subledger
account but present it in the net contract asset or liability.)

Collection of Retainage at Completion:
Dr. Cash                           $100,000
    Cr. Retainage Receivable                  $100,000
```

**Retainage Payable:**

Contractors often withhold retainage from subcontractors:

```
Subcontractor Invoice with 10% Retention:
Dr. Subcontractor Costs            $100,000
    Cr. Accounts Payable - Subs              $90,000
    Cr. Retainage Payable - Subs             $10,000
```

---

## Loss Contracts

### When to Recognize a Loss

**ASC 605-35-25-45 and 25-46:** When current estimates indicate a loss will be incurred on a contract, the **entire loss** must be recognized **immediately** — not spread over the contract term. When testing for a loss, estimate consideration under ASC 606 but **without** the variable consideration constraint (25-46A). Choose, as a policy, to test at the contract or the performance obligation level (25-47).

### Calculating Contract Loss

```
Formula:
Total Expected Loss = Total Estimated Costs − Total Contract Revenue

If loss is expected:
1. Continue recognizing revenue based on percent complete
2. Loss already recognized to date = costs to date − revenue to date
3. Provision = Total Expected Loss − loss already recognized
             = Total Expected Loss × (1 − percent complete)
   Accruing the FULL loss on a part-complete contract double counts.

Example:

Contract price: $5,000,000
Original estimated costs: $4,200,000
Original expected profit: $800,000

Year 1: 40% complete, $1,680,000 costs incurred
Revenue: $2,000,000 | Cost: $1,680,000 | Gross profit: $320,000

Year 2: Revised estimate - total costs now $5,400,000
Total expected loss: $5,400,000 − $5,000,000 = ($400,000)

Calculation at end of Year 2 (60% complete):
Costs to date: 60% × $5,400,000           = $3,240,000
Revenue to date: 60% × $5,000,000         = $3,000,000
Loss already recognized to date           =   $240,000
Provision: $400,000 − $240,000            =   $160,000
Check: $400,000 × (1 − 60%)               =   $160,000

Year 2 activity:
Actual costs: $3,240,000 − $1,680,000     = $1,560,000
Revenue: $3,000,000 − $2,000,000          = $1,000,000

Year 2 Journal Entry (costs and provision):
Dr. Contract Costs                $1,720,000
    Cr. Various (actual costs)              $1,560,000
    Cr. Provision for Contract Loss           $160,000

Proof:
Year 1 gross profit                          $320,000
Year 2: $1,000,000 − $1,720,000             ($720,000)
Cumulative = total expected loss            ($400,000)
```

In Year 3, costs of $2,160,000 less the $160,000 provision released equal revenue of $2,000,000, so gross profit is zero.

### Balance Sheet Presentation of Loss Provision

```
Provide whenever total estimated cost > total expected consideration,
no matter how much of the work is done.

Balance sheet:
  - Usually a separate liability, "Provision for contract losses"

Income statement:
  - Additional contract cost (cost of revenue), not a reduction
    of revenue

As work continues, release the provision against contract costs so
the remaining work shows no profit or loss.
```

---

## Change Orders and Claims

### Change Orders

**Definition:** Modifications to scope, price, or both.

**Types of Change Orders:**

| Type | Description | Revenue Recognition |
|------|-------------|---------------------|
| **Approved and priced** | Customer approved scope and price | Include in contract price |
| **Approved, not priced** | Scope approved, price TBD | Estimate as variable consideration (ASC 606-10-25-11) |
| **Unapproved** | Neither approved, or in dispute | Include only if the right to payment is legally enforceable |

**Accounting for Unapproved Change Orders:**

```
Decision Tree:

Is the change order approved (written, oral, or by customary practice)?
├── YES → Is the price fixed?
│         ├── YES → Include approved amount in contract price
│         └── NO  → Include estimated amount (constrained)
└── NO → Do the contract, law, and facts give an ENFORCEABLE
         right to payment for the changed work?
         ├── YES → Include estimated amount, only to the extent a
         │         significant revenue reversal is probable not to occur
         └── NO → Exclude from contract price
                  (but still include the costs in the estimate)
```

**Example — Unapproved Change Order:**

```
Facts:
- Original contract: $8,000,000
- Change order submitted: $500,000 for additional foundation work
- Customer disputes amount, offers $350,000
- Costs already incurred: $420,000
- Legal review: enforceable right to payment; 80% probability of
  recovering at least $400,000
- The added work is not distinct from the original project

Analysis:
1. Work was directed by the customer and the right to payment is
   enforceable
2. Variable consideration estimate: $400,000 (constrained)
3. Revised price: $8,000,000 + $400,000 = $8,400,000
4. Costs of $420,000 added to total estimated costs AND costs to date

Accounting (cumulative catch-up, ASC 606-10-25-13(b)):
Revenue adjustment = (revised % complete × $8,400,000)
                     − revenue already recognized

Dr. Contract Asset/Receivable     [adjustment]
    Cr. Contract Revenue                     [adjustment]

The entry equals $400,000 only by coincidence, or once the whole
contract is complete.

Note: the change adds $400,000 of revenue and $420,000 of cost, so it
lowers total contract profit by $20,000.
```

### Claims

**Definition:** Amounts sought from the customer for costs not included in the original contract price (delays, errors in specifications, disputed change orders).

**Recognition Criteria:**

Per **ASC 606-10-32-11**, include a claim only if there is an enforceable right to it, and only to the extent it is **probable** that a significant reversal of cumulative revenue will NOT occur.

**Factors to Consider:**

| Factor | Positive Indicator | Negative Indicator |
|--------|-------------------|-------------------|
| Legal basis | Strong contractual/legal right | Weak or unclear rights |
| Evidence | Detailed documentation | Limited support |
| Customer relationship | History of settling claims | History of disputes |
| Negotiation status | Advanced negotiations | Early stages |
| Similar claims | History of successful claims | Claims often denied |

**Claim Accounting Example:**

```
Facts:
- Claim submitted: $1,200,000 for owner-caused delays
- Actual costs incurred for delays: $1,100,000
- Legal counsel: "More likely than not" to prevail
- No settlement discussions yet
- The delayed work itself is complete

Year 1 Analysis:
- "More likely than not" (over 50%) is a lower bar than "probable"
  (likely to occur)
- Significant uncertainty remains
- Recognition: $0

Year 1 Entry:
Dr. Contract Costs                $1,100,000
    Cr. Cash/Payables                       $1,100,000
(No revenue recognized for claim)

Year 2:
- Mediation yields $900,000 settlement offer
- Management expects to settle at $950,000

Year 2 Analysis:
- Probable that $900,000 will not reverse (supported by the offer)
- The extra $50,000 management hopes for does not yet pass
- Constraint: Include $900,000

Year 2 Entry:
Dr. Contract Asset                $900,000
    Cr. Contract Revenue                     $900,000
```

---

## Joint Ventures

### Common Joint Venture Structures

| Structure | Accounting | When Used |
|-----------|-----------|-----------|
| **Corporate JV** | Equity method or consolidation | Large projects, liability protection |
| **Partnership/LLC** | Equity method typically | Flexible profit allocation |
| **Contractual JV** | Proportionate share | No separate entity, just agreement |
| **Unincorporated entity (construction industry)** | Equity method, or proportionate gross presentation as an industry option (ASC 810-10-45-14) | Common practice among contractors |
| **Consortium** | Separate contract accounting | Each party has separate scope |

### Equity Method Accounting (Most Common)

**When to Use:**

- JV partner has significant influence (typically 20-50% ownership)
- Not controlled (would require consolidation)

**Key Journal Entries:**

```
Initial Investment:
Dr. Investment in JV              $500,000
    Cr. Cash                                 $500,000

Share of JV Income:
Dr. Investment in JV              $75,000
    Cr. Equity in Earnings of JV            $75,000

Distribution from JV:
Dr. Cash                          $50,000
    Cr. Investment in JV                     $50,000

Share of JV Loss:
Dr. Equity in Loss of JV          $30,000
    Cr. Investment in JV                     $30,000
```

### Sponsor Accounting for JVs

When the contractor is the "sponsor" (managing partner):

| Item | Treatment |
|------|-----------|
| Management fees | Revenue when earned |
| Equipment rentals to JV | Revenue (eliminate in consolidation if consolidated) |
| Intercompany profit | Eliminate proportionate share |
| Guarantees of JV debt | Disclosure; possible liability |

> **Joint venture's own books:** a joint venture formed on or after January 1, 2025 measures the net assets contributed to it at **fair value** on formation (ASC 805-60, ASU 2023-05). This does not change the venturers' accounting above.

### Disclosure Requirements

```
Joint Venture Disclosures:
- Name and description of each significant JV
- Percentage of ownership
- Summarized financial information
- Carrying amount of investment
- Commitments and contingencies
- Related party transactions
```

---

## Equipment and Fixed Assets

### Capitalization Policies

**Typical Construction Equipment:**

| Asset Type | Useful Life | Depreciation Method |
|-----------|-------------|---------------------|
| Cranes | 10-15 years | Straight-line or units of production |
| Excavators | 7-10 years | Straight-line or units of production |
| Trucks | 5-7 years | Straight-line |
| Scaffolding | 5-10 years | Straight-line |
| Small tools | Expense or 3 years | May expense if < threshold |

### Equipment Costing to Jobs

**Methods for Allocating Equipment Costs:**

| Method | Description | Best For |
|--------|-------------|----------|
| **Owned equipment rates** | Internal hourly/daily rates | Diverse fleet |
| **Depreciation allocation** | Based on usage | Dedicated equipment |
| **Operating cost plus depreciation** | Full cost allocation | Cost-type contracts |

**Example — Equipment Allocation:**

```
Equipment: CAT 320 Excavator
Purchase price: $350,000
Useful life: 10,000 hours
Annual operating costs: $25,000

Hourly Rate Calculation:
Depreciation: $350,000 ÷ 10,000 hours = $35/hour
Operating: $25,000 ÷ 1,500 hours/year = $16.67/hour
Total internal rate: $51.67/hour (do not carry an internal
markup into GAAP contract costs)

Job Cost Entry:
Dr. Job Costs - Project Alpha      $5,167
    Cr. Equipment Allocation                 $5,167
(100 hours × $51.67)
```

### Idle Equipment

```
Treatment of Idle Equipment:

During normal business slowdowns:
- Continue depreciation
- Charge to overhead (not specific jobs)

Extended idle periods:
- Evaluate for impairment (ASC 360)
- Consider "held for sale" classification if applicable
- Disclose significant idle assets
```

---

## Bonding and Surety

### Types of Construction Bonds

| Bond Type | Purpose | Who is Protected |
|-----------|---------|-----------------|
| **Bid Bond** | Guarantees contractor will accept contract if awarded | Owner |
| **Performance Bond** | Guarantees completion of work | Owner |
| **Payment Bond** | Guarantees payment to subs and suppliers | Subs, suppliers |
| **Maintenance Bond** | Guarantees against defects | Owner |

### Financial Statement Impact

```
Bond Premiums:
- Often roughly 1-3% of contract value (rule of thumb; varies)
- Treat as a contract cost
- A premium paid up front that covers future performance is deferred
  and recognized over the contract period

Bond Capacity:
- Sureties limit total bonded work
- Rule of thumb: 10-20x working capital (each surety sets its own)
- Financial statement quality matters!

Formula (simplified):
Bonding Capacity = Working Capital × Multiplier (10-20x)

Example:
Working capital: $2,000,000
Multiplier: 15x
Capacity: $30,000,000 in bonded work
```

### Indemnity Agreements

**Personal Guarantees:**

Most sureties require personal indemnification from shareholders.

- The shareholders' personal indemnity is **their** obligation, not a contingent liability of the company. Consider related party disclosure (ASC 850)
- The company's own indemnity to the surety, and any guarantee it gives for affiliates, should be evaluated under ASC 450 and ASC 460
- Sureties commonly ask owners for personal financial statements; those go to the surety, not into the company's notes

---

## Work-in-Progress (WIP) Schedules

### Purpose and Importance

The WIP schedule is the **most critical document** for construction contractors because it:
- Summarizes all contracts in progress
- Shows over/underbillings
- Identifies profit fade or loss contracts
- Is scrutinized by banks, bonding companies, and auditors

### Standard WIP Format

```
                              ABC CONSTRUCTION COMPANY
                         WORK IN PROGRESS SCHEDULE
                            December 31, 20X5

                              (selected contracts)

                                               Revenue        Gross
Contract  Contract    Total       Costs        Earned    %     Profit     Billings    Over/
Number    Price       Est. Cost   Incurred     to Date   Compl to Date    to Date     (Under)
───────── ─────────── ─────────── ─────────── ─────────── ──── ────────── ─────────── ────────────
20X5-001   $2,500,000  $2,100,000  $1,680,000  $2,000,000  80%   $320,000  $1,850,000   ($150,000)
20X5-002   $4,200,000  $3,600,000  $1,800,000  $2,100,000  50%   $300,000  $1,700,000   ($400,000)
20X5-003   $1,800,000  $1,500,000    $750,000    $900,000  50%   $150,000    $950,000     $50,000
20X5-004   $6,000,000  $5,200,000  $4,160,000  $4,800,000  80%   $640,000  $4,500,000   ($300,000)
20X5-005   $3,100,000  $2,850,000  $2,137,500  $2,325,000  75%   $187,500  $2,000,000   ($325,000)
───────── ─────────── ─────────── ─────────── ─────────── ──── ────────── ─────────── ────────────
TOTALS    $17,600,000 $15,250,000 $10,527,500 $12,125,000      $1,597,500 $11,000,000 ($1,125,000)

Over/(Under) = Billings to Date − Revenue Earned to Date
(NOT billings minus costs)

Summary:
  Overbillings (contract liabilities):             $50,000
  Underbillings (contract assets):             ($1,175,000)
                                               ────────────
  Net Underbilling Position:                   ($1,125,000)

Present the $50,000 and the $1,175,000 separately; do not net them.
```

*This is a format example. It does not tie to the balance sheet and income statement elsewhere in this guide.*

### WIP Analysis Procedures

**Key Metrics to Review:**

| Metric | Formula | Red Flag |
|--------|---------|----------|
| **Gross profit %** | (Revenue - Costs) ÷ Revenue | Declining from bid |
| **Profit fade** | Original GP% - Current GP% | > 3-5% decline |
| **Over/underbilling %** | Over(under) ÷ Revenue to date | > 10-15% |
| **Backlog** | Contract price - Revenue to date | Declining without new work |

**Profit Fade Analysis:**

```
Contract 20X5-002 Analysis:

Original Estimate:
  Contract price:     $4,200,000
  Estimated costs:    $3,500,000
  Expected profit:    $700,000 (16.7% GP)

Current Estimate:
  Contract price:     $4,200,000
  Estimated costs:    $3,600,000
  Expected profit:    $600,000 (14.3% GP)

Profit Fade: 16.7% - 14.3% = 2.4%
Investigate: Why did costs increase by $100,000?
```

---

## Financial Statement Presentation

### Income Statement Formats

**Over-Time Revenue Recognition (often still called "percentage of completion"):**

```
                        ABC CONSTRUCTION COMPANY
                          INCOME STATEMENT
                   Year Ended December 31, 20X5

Contract revenues earned                        $24,500,000
Cost of revenues earned                         (20,825,000)
                                               ────────────
Gross profit                                      3,675,000

Selling, general & administrative expenses       (1,850,000)
                                               ────────────
Operating income                                  1,825,000

Other income (expense):
  Interest expense                                 (185,000)
  Equity in earnings of joint ventures               95,000
  Gain on sale of equipment                          35,000
                                               ────────────
Income before income taxes                        1,770,000
Income tax expense                                 (425,000)
                                               ────────────
Net income                                      $ 1,345,000
                                               ============
```

### Statement of Cash Flows Considerations

**Operating Activities (Indirect Method):**

```
Cash Flows from Operating Activities:
  Net income                                    $ 1,345,000
  Adjustments to reconcile net income:
    Depreciation                                    685,000
    Gain on sale of equipment                       (35,000)
    Equity in earnings of JV                        (95,000)
    Distributions from JV                            50,000
  Changes in operating assets and liabilities:
    (Increase) in accounts receivable              (350,000)
    (Increase) in retainage receivable             (180,000)
    (Increase) in contract assets                  (225,000)
    Decrease in inventory                            75,000
    Increase in accounts payable                    420,000
    Increase in contract liabilities                135,000
    Increase in accrued expenses                     85,000
                                               ────────────
Net cash provided by operating activities       $ 1,910,000
```

---

## Disclosure Requirements

### ASC 606 Required Disclosures

**Private company relief.** Nonpublic entities may elect to:

| Paragraph | Relief |
|-----------|--------|
| ASC 606-10-50-7 | Skip quantitative disaggregation, but still split revenue by timing of transfer and explain the economic factors qualitatively |
| ASC 606-10-50-11 | Skip most contract balance detail, but **still give opening and closing** receivables, contract assets, and contract liabilities |
| ASC 606-10-50-16 | Omit remaining performance obligations (backlog) entirely |
| ASC 606-10-50-21 | Omit some judgments |
| ASC 340-40-50-4 | Omit contract cost disclosures |

Source: [Deloitte Roadmap, nonpublic entity elections](https://dart.deloitte.com/USDART/home/codification/revenue/asc606-10/roadmap-revenue-recognition/chapter-16-nonpublic-entity-elections/16-2-disclosure-elections). Sureties and lenders often ask for backlog and WIP detail anyway. The samples below show the fuller version.

**1. Disaggregation of Revenue:**

```
The Company disaggregates revenue by contract type and geography:

                              Year Ended December 31,
                              20X5          20X4
                              ────          ────
By Contract Type:
  Fixed-price contracts       $15,500,000   $14,200,000
  Cost-plus contracts          7,200,000     6,800,000
  Time and materials           1,800,000     1,500,000
                              ───────────   ───────────
                              $24,500,000   $22,500,000

By Geography:
  Southeast region            $18,000,000   $16,500,000
  Northeast region             6,500,000     6,000,000
                              ───────────   ───────────
                              $24,500,000   $22,500,000
```

**2. Contract Balances:** (add opening and closing receivables, which are also required)

```
The following table provides information about contract assets and liabilities:

                              December 31,  December 31,
                              20X5          20X4          Change
                              ────          ────          ──────
Contract assets              $ 1,850,000   $ 1,625,000   $ 225,000
Contract liabilities           1,100,000       965,000     135,000

Revenue recognized during 20X5 that was included in contract
liabilities at December 31, 20X4: $890,000
```

**3. Remaining Performance Obligations (Backlog):**

```
As of December 31, 20X5, the Company had $42,500,000 of remaining
performance obligations (backlog). The Company expects to recognize
approximately:
  - 65% within the next 12 months ($27,625,000)
  - 30% in 13-24 months ($12,750,000)
  - 5% thereafter ($2,125,000)
```

**4. Significant Judgments:**

```
Revenue Recognition Timing:
The Company recognizes revenue over time using the cost-to-cost input
method. This method requires management to estimate total contract costs,
which includes assumptions about labor productivity, material costs, and
subcontractor performance.

Variable Consideration:
The Company includes variable consideration in the transaction price
to the extent it is probable that a significant reversal of cumulative
revenue will not occur.
Variable consideration primarily consists of incentive fees, penalties,
and claims. As of December 31, 20X5, the Company has included $1,200,000
of variable consideration in contract prices, of which $800,000 relates
to pending claims.
```

### Other Important Disclosures

**Related Party Transactions:**

```
The Company leases its office facility from XYZ Properties LLC, an
entity owned by the Company's majority shareholder. Rent expense
under this lease was $180,000 for the year ended December 31, 20X5.
```

**Commitments and Contingencies:**

```
The Company is contingently liable under standby letters of credit
totaling $2,500,000 at December 31, 20X5.

The Company has guaranteed the debt of ABC Joint Venture in the
amount of $1,000,000 (its proportionate 50% share of JV debt).

The Company is party to various legal proceedings. Management believes
the ultimate resolution will not have a material impact on the
financial statements.
```

---

## Tax vs. GAAP Differences

### Key Differences

| Item | GAAP Treatment | Tax Treatment |
|------|---------------|---------------|
| **Revenue method** | Over time in most cases | Percentage-of-completion under §460 unless an exemption applies; exempt contractors may use the completed contract or another permitted method |
| **Long-term contracts** | ASC 606 | IRC §460 |
| **Home and residential construction** | Over time or point in time, depending on control (homes built on the builder's own lots are commonly point in time) | Home construction contracts are exempt from §460. For contracts entered into in tax years beginning after July 4, 2025, the exemption also covers residential construction contracts such as apartments and condominiums |
| **Contract costs** | Expense as performance occurs; defer only qualifying fulfillment costs | Allocate to the contract under §460, or capitalize per §263A if it applies |
| **Retainage** | In the transaction price; earned as work is performed | Depends on the tax method (included in price under percentage-of-completion; other methods may defer it) |
| **Equipment depreciation** | GAAP useful lives | MACRS accelerated |
| **Warranty reserves** | Accrue when probable | Deduct when paid |

### Completed Contract Method (Tax)

**Eligibility for the small contractor exemption (IRC §460(e)); both must be met:**
- Average annual gross receipts for the **three prior tax years** at or below the §448(c) limit for the year the contract is entered into: $30 million (2024), $31 million (2025), **$32 million (2026)**, $33 million (2027). Sources: Rev. Procs. 2023-34, 2024-40, [2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf), and 2026-35. Related entities are aggregated
- The contract is expected to be completed **within two years** of when it starts (three years for residential construction contracts covered by the 2025 law change)

A "long-term contract" is one not completed in the tax year it is entered into. See [IRC §460](https://www.law.cornell.edu/uscode/text/26/460) and consult a tax advisor; aggregation rules, method changes, and the alternative minimum tax can change the answer.

**Tax Deferral Benefit:**

```
Example:
$10M price, $8.5M expected costs. Work starts in mid-Year 1 and is
expected to finish in early Year 3, within 24 months. The contractor
passes the gross receipts test. (A job expected to take more than two
years would not qualify, however small the contractor.)

GAAP (% Complete):           Tax (Completed Contract):
Year 1: $3.0M revenue        Year 1: $0 revenue
Year 2: $4.0M revenue        Year 2: $0 revenue
Year 3: $3.0M revenue        Year 3: $10.0M revenue

Deferred Tax Liability builds up in Years 1-2 under GAAP,
then reverses in Year 3.
```

### Book-Tax Reconciliation

```
Net Income per Books (GAAP)                    $1,345,000

Additions:
  Federal income tax expense per books            425,000
  Contract income (Tax > GAAP)                         —
  Warranty expense (GAAP accrual)                 125,000
                                               ──────────
                                                  550,000

Deductions:
  Contract income (GAAP > Tax)                   (850,000)
  Warranty payments (Tax deduction)               (95,000)
  Depreciation (Tax > GAAP - §179, bonus)        (420,000)
                                               ──────────
                                               (1,365,000)

Taxable Income                                 $  530,000
                                               ==========
```

*Simplified: treats all book tax expense as federal and ignores other differences, such as joint venture income. Income that GAAP recognizes before tax does is a **deduction** in this reconciliation.*

---

## Key Financial Ratios

*Targets and benchmarks in this section are illustrative rules of thumb, not sourced industry data. Use current survey data for your trade (for example, from CFMA) and your surety's own criteria.*

### Bonding Company Metrics

| Ratio | Formula | Target |
|-------|---------|--------|
| **Working Capital** | Current Assets − Current Liabilities | Positive, trending up |
| **Current Ratio** | Current Assets ÷ Current Liabilities | > 1.2 |
| **Debt to Equity** | Total Liabilities ÷ Equity | < 3.0 |
| **Backlog to Working Capital** | Backlog ÷ Working Capital | < 15-20x |

### Profitability Metrics

| Ratio | Formula | Benchmark |
|-------|---------|-----------|
| **Gross Profit Margin** | Gross Profit ÷ Revenue | 15-25% (varies by type) |
| **Net Profit Margin** | Net Income ÷ Revenue | 3-8% |
| **Return on Equity** | Net Income ÷ Avg. Equity | > 15% |
| **Revenue per Employee** | Revenue ÷ FTE Employees | Varies by trade |

### Operational Metrics

| Ratio | Formula | What It Tells You |
|-------|---------|-------------------|
| **Underbilling %** | Underbillings ÷ Total Revenue | Cash flow stress indicator |
| **Overbilling %** | Overbillings ÷ Total Revenue | Advance billing position |
| **Backlog Months** | Backlog ÷ (Annual Revenue ÷ 12) | Work pipeline |
| **Bid Success Rate** | Contracts Won ÷ Bids Submitted | Estimating accuracy |

### Example Ratio Analysis

```
ABC Construction Company — Ratio Analysis

                              20X5      20X4      Benchmark
                              ────      ────      ─────────
Liquidity:
  Current ratio               1.64      1.52      > 1.2 ✓
  Working capital             $2.68M    $2.25M    Positive ✓

Leverage:
  Debt to equity              0.88      0.95      < 3.0 ✓

Profitability:
  Gross profit margin         15.0%     14.2%     15-25% ✓
  Net profit margin           5.5%      5.1%      3-8% ✓

Operations:
  Underbilling %              7.6%      7.2%      < 5%  ✗ review
  Backlog months              20.8      n/a       6-18 mos ✗ review

20X5 underbilling: $1,850,000 ÷ $24,500,000 = 7.6%
20X5 backlog: $42,500,000 ÷ ($24,500,000 ÷ 12) = 20.8 months

Assessment: Solid liquidity, leverage, and margins. Underbillings are
high and rising, and backlog is large relative to annual revenue. Ask
whether underbillings hide unapproved change orders or cost overruns,
and whether the company has the capacity to perform the backlog.
```

---

## Common Audit Issues

### High-Risk Areas

| Area | Risk | Audit Procedures |
|------|------|-----------------|
| **Cost estimates** | Understated costs = overstated profit | Test estimate changes, compare to actual |
| **Percent complete** | Manipulation affects revenue | Independent verification, job site visits |
| **Unapproved change orders** | Overstated revenue | Review documentation, confirmation |
| **Claims** | Premature recognition | Legal letters, constraint analysis |
| **Job cost cutoff** | Wrong period | Test around period end |
| **Related party transactions** | Undisclosed or mispriced | Inquiry, review ownership |
| **Joint ventures** | Improper equity method | Confirm investment, review JV financials |

### Audit Procedures Checklist

```
Revenue Recognition:
☐ Review all contracts over $X threshold
☐ Test contract price to signed agreement
☐ Verify estimated costs with project manager interviews
☐ Compare original estimates to current estimates (profit fade)
☐ Test cost-to-cost percentage calculations
☐ Verify billings to approved applications
☐ Perform WIP analytical procedures

Contract Assets/Liabilities:
☐ Agree to WIP schedule
☐ Test for proper over/underbilling presentation
☐ Evaluate collectibility of contract assets
☐ Review for loss contracts

Change Orders & Claims:
☐ List all significant change orders and claims
☐ Evaluate recognition criteria
☐ Review legal correspondence
☐ Assess variable consideration constraint

Backlog:
☐ Obtain backlog schedule
☐ Agree to signed contracts
☐ Test for contract existence (approval, commercial substance)
```

### Common Peer Review Findings

| Finding | Issue | Prevention |
|---------|-------|------------|
| Inadequate cost estimate documentation | Cannot support estimates | Monthly estimate reviews |
| Change order revenue recognized prematurely | No enforceable right, or reversal not probable to be avoided | Document enforceability and the constraint analysis |
| Related party leases not disclosed | Missing disclosure | Related party questionnaires |
| WIP schedules not reconciled | Out of balance | Monthly reconciliations |
| Improper contract asset/liability netting across contracts | Understated assets and liabilities | Present at contract level |

---

## Private Company Considerations

### PCC Alternatives Applicable to Construction

| Alternative | Application to Construction |
|-------------|---------------------------|
| **Goodwill amortization** | Useful for acquisitions of other contractors |
| **VIE exemption (ASU 2018-17)** | Real estate or equipment entities under common control; elect for all or none |
| **Common control leases (ASU 2023-01)** | Yards, shops, or equipment leased from related parties under **written** terms |
| **Simplified hedge accounting** | Interest rate swaps on equipment loans |
| **Credit loss expedient (ASU 2025-05)** | Current receivables and current contract assets; not long-term retainage |

See the [PCC Alternatives Guide](../pcc-alternatives.md) for criteria.

### Practical Expedients

**There is no completed contract method in US GAAP.** ASC 606 has no small-contract or short-contract election. A contract is recognized at a **point in time** only if it meets none of the over-time criteria in ASC 606-10-25-27. (The completed contract method still exists for *tax*.)

**Relief that does exist:**

- **Early-stage contracts:** if the outcome cannot be reasonably measured but costs are expected to be recovered, recognize revenue only to the extent of costs until it can (ASC 606-10-25-37)
- **Portfolio approach:** apply ASC 606 to a group of similar contracts if the result would not differ materially (ASC 606-10-10-4)
- **Credit losses (ASU 2025-05):** for annual periods beginning after December 15, 2025, an entity may assume current conditions persist when estimating losses on *current* receivables and *current* contract assets. Entities other than public business entities that do so may also consider cash collected after year-end ([ASU 2025-05](https://storage.fasb.org/ASU%202025-05.pdf))
- **Disclosure:** the nonpublic elections listed under [Disclosure Requirements](#disclosure-requirements)

### Financial Statement Considerations for Bonding

```
What Sureties Look For:
├── Audited financial statements (preferred)
├── Working capital adequacy
├── Consistent profitability
├── Clean WIP with limited profit fade
├── Reasonable backlog
├── Low debt levels
├── Experienced management
└── Personal financial statements of owners

Private Company Challenges:
- May not have audited financials
- Owner compensation can distort profits
- Related party transactions common
- May need to normalize financials
```

---

## Sample Journal Entries

### Basic Contract Accounting

```
1. Incur Contract Costs:
Dr. Construction Costs - WIP         $500,000
    Cr. Cash/Accounts Payable                   $500,000

2. Record Billings:
Dr. Accounts Receivable              $450,000
Dr. Retainage Receivable              $50,000
    Cr. Billings on Construction Contract       $500,000

3. Recognize Revenue and Costs:
Dr. Construction Costs Expense       $500,000
Dr. Billings on Construction Contract $550,000
    Cr. Construction Costs - WIP                $500,000
    Cr. Contract Revenue                        $550,000
(Billings account now has a $50,000 debit balance: a contract asset.
If the $50,000 of retainage is conditional, present it with that
contract asset, not as a receivable.)

4. Collect Receivable:
Dr. Cash                             $450,000
    Cr. Accounts Receivable                     $450,000
```

### Loss Contract Recognition

```
Facts:
- Contract: 60% complete
- Costs to date: $660,000
- Revised total estimated costs: $1,100,000 ($660,000 ÷ $1,100,000 = 60%)
- Contract price: $1,000,000
- Expected loss: $100,000

Entry to Recognize Total Loss:
Dr. Contract Costs Expense           $700,000
    Cr. Construction Costs - WIP               $660,000
    Cr. Provision for Contract Losses          $40,000

Calculation (contract to date):
Revenue at 60%: $600,000
Loss from work performed: $660,000 - $600,000 = $60,000
Provision for remaining loss: $100,000 × (1 - 60%) = $40,000
Costs expensed: $660,000 actual + $40,000 provision = $700,000
Total loss: $700,000 - $600,000 = $100,000
```

### Equipment Depreciation Allocation

```
Allocate Depreciation to Jobs:
Dr. Construction Costs - Job A       $15,000
Dr. Construction Costs - Job B       $10,000
Dr. Construction Costs - Job C       $5,000
Dr. Equipment Overhead               $5,000
    Cr. Accumulated Depreciation - Equipment    $35,000
```

### Joint Venture Entries

```
1. Initial Investment in JV:
Dr. Investment in ABC JV             $250,000
    Cr. Cash                                    $250,000

2. Share of JV Income:
Dr. Investment in ABC JV             $45,000
    Cr. Equity in Earnings of JV               $45,000

3. Equipment Rental to JV:
Dr. Due from ABC JV                  $20,000
    Cr. Equipment Rental Revenue               $20,000

4. Eliminate Proportionate Profit (50% ownership):
Dr. Equipment Rental Revenue         $10,000
    Cr. Investment in ABC JV                   $10,000
(Assumes the whole $20,000 is profit and the JV still carries it in an
asset. In practice use the actual profit margin, and eliminate only
profit not yet realized through the JV's own expense or sales.)
```

---

## Sample Disclosures

### Revenue Recognition Policy

```
Note X — Revenue Recognition

The Company recognizes revenue from construction contracts over time
using the cost-to-cost input method. Under this method, the percentage
of completion is calculated by dividing total costs incurred to date
by total estimated costs. Revenue is then recognized by applying this
percentage to the total contract price (including approved change
orders and estimated variable consideration).

The Company includes variable consideration in the transaction price
to the extent it is probable that a significant reversal of cumulative
revenue will not occur. Variable consideration consists primarily of incentive
payments, penalty provisions, and claims. The Company estimates variable
consideration using the expected value method for incentives and
penalties, and the most likely amount method for claims.

Contract modifications are accounted for as a separate contract when
the scope increases by distinct goods or services at standalone selling
prices. Other modifications are accounted for as part of the existing
contract on a cumulative catch-up basis.

The Company does not adjust transaction prices for significant financing
components when the period between performance and payment is expected
to be one year or less.
```

### Contract Assets and Liabilities

```
Note X — Contract Assets and Liabilities

Contract assets represent revenue recognized in excess of billings
on contracts in progress, and include retainage that is conditional on
further performance. Contract liabilities represent billings in excess
of revenue recognized, net of conditional retainage on the same
contract. Retainage that is due with only the passage of time is
included in receivables. Contract assets and liabilities are reported
on a contract-by-contract basis at the end of each reporting
period and are classified as current based on the Company's operating
cycle.

Significant changes in contract assets and liabilities during the
period are as follows:

                                         Contract    Contract
                                         Assets      Liabilities
                                         ────────    ───────────
Balance, December 31, 20X4               $1,625,000  $  965,000
Revenue recognized in excess of billings   1,725,000          —
Transferred to receivables               (1,500,000)        —
Billings in excess of revenue recognized        —     1,025,000
Revenue recognized from beginning liability     —      (890,000)
                                         ────────    ───────────
Balance, December 31, 20X5               $1,850,000  $1,100,000
                                         ========    ==========

The Company recognized $890,000 of revenue during 20X5 that was
included in the contract liability balance at December 31, 20X4.
```

### Remaining Performance Obligations

```
Note X — Remaining Performance Obligations

The Company's remaining performance obligations represent the
transaction price of firm orders for which work has not been
performed (backlog). As of December 31, 20X5, the Company had
remaining performance obligations of approximately $42,500,000.

The Company expects to recognize revenue from these obligations as follows:

    Within 1 year                        $27,625,000     65%
    1 - 2 years                           12,750,000     30%
    Thereafter                             2,125,000      5%
                                         ───────────    ───
                                         $42,500,000    100%

The Company does not disclose information about remaining performance
obligations for contracts with an original expected duration of one
year or less.
```

*Nonpublic companies may omit this note entirely (ASC 606-10-50-16).*

---

## External Resources

### Authoritative Guidance

| Resource | Description |
|----------|-------------|
| [ASC 606](https://asc.fasb.org/606) | Revenue from Contracts with Customers |
| [ASC 340-40](https://asc.fasb.org/340-40) | Other Assets and Deferred Costs—Contracts with Customers |
| [FASB Staff Educational Paper: Retainage](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf) | April 2025 staff paper on presenting and disclosing retainage |
| [ASC 910](https://asc.fasb.org/910) | Contractors—Construction |
| [IRC §460](https://www.law.cornell.edu/uscode/text/26/460) | Tax rules for long-term contracts |

### Industry Resources

| Resource | Description |
|----------|-------------|
| [CFMA](https://www.cfma.org/) | Construction Financial Management Association |
| [AGC of America](https://www.agc.org/) | Associated General Contractors |
| [AICPA Construction Guide](https://www.aicpa.org/) | Audit & Accounting Guide |
| [Surety Association](https://www.surety.org/) | Bonding information |

### Big Four Publications

| Firm | Guide |
|------|-------|
| Deloitte | A Roadmap to Applying ASC 606 |
| EY | Revenue from contracts with customers (ASC 606) |
| KPMG | Handbook: Revenue Recognition |
| PwC | Revenue from contracts with customers (ASC 606) |

---

## Quick Reference Checklist

### Monthly Close Procedures

- [ ] Update cost estimates on all active contracts
- [ ] Calculate percent complete for each contract
- [ ] Prepare WIP schedule
- [ ] Reconcile WIP to general ledger
- [ ] Review for loss contracts
- [ ] Accrue costs for work performed not yet billed
- [ ] Review change order and claim status
- [ ] Reconcile billings to project manager reports

### Year-End Procedures

- [ ] Obtain signed contracts for all jobs in WIP
- [ ] Document cost estimate methodology
- [ ] Perform profit fade analysis
- [ ] Review contract assets for collectibility
- [ ] Evaluate variable consideration constraints
- [ ] Prepare revenue disaggregation
- [ ] Calculate remaining performance obligations (optional disclosure for nonpublic entities)
- [ ] Split retainage into conditional and unconditional amounts
- [ ] Decide on the ASU 2025-05 credit loss expedient and document the choice
- [ ] Review related party transactions
- [ ] Update disclosure checklist

---

[← Back to Main Guide](../../README.md) | [← Industry Guides](README.md)
