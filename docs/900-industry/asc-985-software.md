# ASC 985: Software

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> The comprehensive standard for accounting for software revenue and development costs.

## Overview

ASC 985 covers costs of software to be sold, leased, or otherwise marketed (ASC 985-20). Costs of **internal-use** software, including most software used to deliver SaaS, are in ASC 350-40, which this page also covers. Software revenue follows ASC 606.

> **Change ahead:** [ASU 2025-06](https://storage.fasb.org/ASU%202025-06.pdf) removes the project-stage model from ASC 350-40. It is effective for **all entities** for annual periods beginning after December 15, 2027, and interim periods within them. Early adoption is permitted as of the beginning of an annual period. The stage-based guidance below applies until you adopt it. ASC 985-20 keeps its technological feasibility model.

**Core Principle (summary, not a quotation):**
> Costs of developing software for sale should be capitalized after technological feasibility is established, while internal-use software costs should be capitalized during the application development stage (until ASU 2025-06 is adopted).

---

## Scope

### ASC 985-20 (Software to Be Sold, Leased, or Marketed)

**Applies To:**
- Software developed for sale, lease, or licensing
- Purchased software for resale
- Software components of products
- Hosted software **only if** the customer can take possession without significant penalty and could feasibly run it on its own (or a third party's) hardware

**Does NOT Apply To:**
- Internal-use software (ASC 350-40), which includes most SaaS platforms
- Software developed under contract for others
- Website development costs (ASC 350-50; ASU 2025-06 folds website guidance into ASC 350-40)

### ASC 350-40 (Internal-Use Software)

**Applies To:**
- Software developed or obtained for internal use
- Software components of internal systems
- Cloud computing arrangements (hosting)

---

## Software Costs—To Be Sold, Leased, or Marketed (ASC 985-20)

### Development Phase Model

| Phase | Treatment |
|-------|-----------|
| **Planning and design** | Expense as incurred |
| **Before technological feasibility** | Expense as incurred |
| **After technological feasibility** | Capitalize |
| **General release to customers** | Stop capitalization |

### Technological Feasibility

**Established when either:**

| Criterion | Description |
|-----------|-------------|
| **Detail program design** | Completed and documented |
| **OR Working model** | Completed and confirmed consistent with design |

**For most entities:** Working model criterion is used.

### Costs to Capitalize After Technological Feasibility

| Capitalize | Expense |
|------------|---------|
| Coding and testing | Research and development |
| Documentation for users | Marketing and training |
| Software production masters | General and administrative |
| Preparing for release | Maintenance and support |

### Journal Entry—Capitalize Software Costs

```
Dr. Capitalized Software Costs          $XXX
    Cr. Cash/Accounts Payable                  $XXX
```

### Amortization

**Begin when:** Product available for general release

**Method:** Greater of:
1. **Straight-line** over estimated useful life
2. **Revenue-based** (current period revenue ÷ total expected revenue)

**Formula:**
```
Amortization = MAX(Straight-line, Revenue-based)

Straight-line: Capitalized cost ÷ Useful life
Revenue-based: (Current revenue ÷ Total estimated revenue) × Capitalized cost
```

### Journal Entry—Amortization

```
Dr. Cost of Sales (or Amortization Expense)  $XXX
    Cr. Accumulated Amortization—Software         $XXX
```

### Impairment

At each balance sheet date:
- Compare carrying amount to **net realizable value (NRV)**
- NRV = Estimated future gross revenue less costs to complete/sell
- Write down if carrying amount > NRV
- **No recovery of previously written-off amounts**

### Journal Entry—Impairment

```
Dr. Impairment Loss—Software            $XXX
    Cr. Capitalized Software Costs             $XXX
```

---

## Internal-Use Software (ASC 350-40)

### Development Stage Model (Before ASU 2025-06)

| Stage | Treatment | Examples |
|-------|-----------|----------|
| **Preliminary project** | Expense | Conceptual design, vendor selection, requirements |
| **Application development** | Capitalize | Coding, configuration, testing, interfaces |
| **Post-implementation** | Expense | Training, maintenance, minor upgrades |

### Costs to Capitalize (Application Development Stage)

| Capitalize |
|------------|
| External direct costs (consultants, contractors) |
| Payroll costs for employees directly involved |
| Interest costs during development (if applicable) |
| Testing and quality assurance during development |
| Software developed or obtained to convert old data |

### Costs to Expense

| Expense |
|---------|
| Training costs |
| Data conversion itself (purging, cleansing, reconciling, creating, or migrating data), including for a new system |
| General and administrative overhead |
| Maintenance and minor enhancements |
| Preliminary project stage activities |

### Journal Entry—Capitalize Internal-Use Software

```
Dr. Internal-Use Software               $XXX
    Cr. Cash/Accounts Payable                  $XXX
```

### After Adopting ASU 2025-06

Stages no longer matter. Start capitalizing when both are met:

1. Management has authorized and committed to funding the project
2. It is probable the project will be completed and the software used as intended

Significant uncertainty in the development activities (for example, unproven novel functionality, or performance requirements that are not yet settled) means the second test is not met. Which costs qualify, including the treatment of training and data conversion, is largely unchanged. Transition options are set out in the ASU; read it before choosing one.

### Upgrades and Enhancements

| Type | Treatment |
|------|-----------|
| **Additional functionality** | Capitalize if criteria met |
| **Maintenance** | Expense |
| **Repairs** | Expense |
| **Minor enhancements** | Generally expense |

### Amortization

**Begin when:** Software ready for intended use
**Method:** Straight-line (typically)
**Period:** Estimated useful life

### Journal Entry—Amortization

```
Dr. Amortization Expense                $XXX
    Cr. Accumulated Amortization—Software    $XXX
```

### Impairment

Apply ASC 360 (long-lived assets):
- Test when indicators present
- Recoverability test (undiscounted cash flows)
- If impaired, measure at fair value

---

## Cloud Computing Arrangements (ASC 350-40)

### Hosting Arrangements

**Key Question:** Does the customer have a software license?

| Arrangement | Customer Control? | Accounting |
|-------------|-------------------|------------|
| **License + Hosting** | Yes—takes possession or runs on own hardware | Capitalize as software |
| **Hosting only (SaaS)** | No—vendor operates software | Service contract |

### Implementation Costs (ASU 2018-15)

For hosting arrangements **without software license**:

| Stage | Treatment |
|-------|-----------|
| **Preliminary project** | Expense |
| **Application development** | Capitalize as prepaid |
| **Post-implementation** | Expense |

### Journal Entry—Capitalize SaaS Implementation

```
Dr. Prepaid Implementation Costs        $XXX
    Cr. Cash/Accounts Payable                  $XXX
```

### Amortization of Implementation Costs

**Period:** Term of hosting arrangement (including reasonably certain renewals)
**Method:** Straight-line
**Presentation:** Same line as hosting fees

### Journal Entry—Amortize Implementation Costs

```
Dr. Hosting Expense                     $XXX
    Cr. Prepaid Implementation Costs          $XXX
```

---

## Software Revenue Recognition (ASC 606)

### Integration with ASC 606

Software revenue follows ASC 606's five-step model with specific application guidance.

### Performance Obligations

**Common software arrangements:**

| Element | Separate Obligation? |
|---------|---------------------|
| **Software license** | Yes, if distinct |
| **Implementation services** | Depends on significance |
| **Post-contract support (PCS)** | Yes, if distinct |
| **Hosting services** | Yes, if distinct |
| **Training** | Generally yes |

### License vs. Service

| Nature of Promise | Classification | Recognition |
|-------------------|----------------|-------------|
| **Right to use** (point-in-time) | License | At transfer of license |
| **Right to access** (over time) | Service | Over the access period |
| **SaaS arrangement** | Service | Ratably over service period |

### Determining License Type

| Indicator | Right to Use | Right to Access |
|-----------|--------------|-----------------|
| IP nature at grant | Significant standalone functionality | Requires ongoing support |
| Significant updates | Not expected | Expected and customer entitled |
| Customer benefit | From existing functionality | From ongoing activities |

### Practical Example—License Revenue

**Software license with standalone functionality:**
```
Dr. Accounts Receivable                 $500,000
    Cr. Software License Revenue              $500,000
```
Recognition: At point-in-time when license delivered.

### Practical Example—SaaS Revenue

**Annual SaaS subscription:**
```
Dr. Cash                                $120,000
    Cr. Deferred Revenue—SaaS                 $120,000

Monthly recognition:
Dr. Deferred Revenue—SaaS               $10,000
    Cr. SaaS Subscription Revenue             $10,000
```

---

## Practical Examples

### Example 1: Software Development Costs (ASC 985-20)

**Facts:**
- Company develops software product for sale
- Planning and design costs: $200,000
- Coding before technological feasibility: $400,000
- Technological feasibility achieved June 1
- Coding after feasibility: $500,000
- Testing and documentation: $150,000
- General release September 1
- Estimated useful life: 3 years
- Estimated total revenue: $5,000,000
- Year 1 revenue: $2,000,000

**Capitalization:**
```
Capitalize after technological feasibility:
  Coding after feasibility:     $500,000
  Testing and documentation:    $150,000
  Total capitalized:           $650,000
```

**Expense:**
```
Planning and design:           $200,000
Coding before feasibility:     $400,000
Total expensed:               $600,000
```

**Amortization (Year 1—4 months of sales):**
```
Straight-line: $650,000 ÷ 3 years × 4/12 = $72,222
Revenue-based: ($2,000,000 ÷ $5,000,000) × $650,000 = $260,000

Use greater: $260,000
```

**Journal Entry:**
```
Dr. Cost of Sales                       $260,000
    Cr. Accumulated Amortization              $260,000
```

---

### Example 2: Internal-Use Software (ASC 350-40)

**Facts:**
- Company implements new ERP system
- Preliminary stage (vendor selection): $50,000
- Application development (configuration): $800,000
- Data conversion (one-time data cleansing and migration): $100,000
- Training: $75,000
- Post-implementation support: $40,000
- Go-live date: January 1
- Estimated useful life: 7 years

**Capitalize:**
```
Application development:       $800,000
Total capitalized:            $800,000
```

**Expense:**
```
Preliminary stage:            $50,000
Data conversion:             $100,000
Training:                     $75,000
Post-implementation:          $40,000
Total expensed:              $265,000
```

**Annual Amortization:**
```
$800,000 ÷ 7 years = $114,286

Dr. Amortization Expense                $114,286
    Cr. Accumulated Amortization              $114,286
```

---

### Example 3: Cloud Computing Implementation (ASU 2018-15)

**Facts:**
- Company implements SaaS HR system
- Contract term: 3 years
- Annual subscription fee: $200,000
- Implementation costs:
  - Preliminary project: $25,000
  - Configuration and integration: $180,000
  - Training: $30,000
  - Data migration (new system): $45,000

**Capitalize (as prepaid):**
```
Configuration and integration: $180,000
Total capitalized:            $180,000
```

**Expense:**
```
Preliminary project:          $25,000
Training:                     $30,000
Data migration:               $45,000
Total expensed:             $100,000
```

**Amortization (annual):**
```
$180,000 ÷ 3 years = $60,000

Dr. Operating Expense (same line as SaaS fees)  $60,000
    Cr. Prepaid Implementation Costs                   $60,000
```

---

### Example 4: Multi-Element Software Arrangement

**Facts:**
- Total contract: $1,000,000
- Components:
  - Software license (SSP: $600,000)
  - Implementation services (SSP: $250,000)
  - 2-year PCS (SSP: $200,000)
- Implementation integrated with software

**Analysis:**

| Element | Distinct? | Recognition |
|---------|-----------|-------------|
| Software license | No (implementation significantly customizes it) | Combined with implementation |
| Implementation | No (integrated) | Combined with license; over the implementation period if an ASC 606-10-25-27 criterion is met, otherwise at completion |
| PCS | Yes | Over 2 years |

**Allocation:**
```
Combined license + implementation SSP: $850,000
PCS SSP: $200,000
Total SSP: $1,050,000

License + implementation: $1,000,000 × ($850,000 ÷ $1,050,000) = $809,524
PCS: $1,000,000 × ($200,000 ÷ $1,050,000) = $190,476
```

**Journal Entries:**

*License + implementation (cumulative amount once implementation is complete; recognize progressively if the over-time criteria are met):*
```
Dr. Accounts Receivable                 $809,524
    Cr. Software Revenue                      $809,524
```

*Monthly PCS recognition:*
```
Dr. Accounts Receivable                 $7,937
    Cr. PCS Revenue                           $7,937
    ($190,476 ÷ 24 months)
```

---

## Disclosure Requirements

### ASC 985-20 Disclosures

| Disclosure |
|------------|
| Unamortized software costs |
| Total amortization for period |
| Amount written down (if any) |

### Internal-Use Software Disclosures

| Disclosure |
|------------|
| Capitalized amounts |
| Amortization method and period |
| Accumulated amortization |

### Cloud Implementation Disclosures

| Disclosure |
|------------|
| Nature of hosting arrangement |
| Capitalized implementation costs |
| Amortization period |
| Line item presentation |

---

## Common Implementation Issues

### 1. Technological Feasibility Determination
- Subjective judgment required
- Documenting the milestone
- Different for agile development

### 2. Internal-Use vs. Commercial Software
- Dual-use situations
- Change in intended use
- Proper allocation

### 3. Cloud Arrangement Classification
- License vs. service determination
- Identifying implementation components
- Renewal periods

### 4. Revenue Recognition Timing
- License type (right to use vs. access)
- Performance obligation identification
- Variable consideration (usage-based)

### 5. Impairment Assessment
- NRV estimation
- Market condition changes
- Technology obsolescence

---

## Private Company Considerations

### Practical Expedients

Private companies should consider:
- Materiality of software costs
- Complexity vs. benefit of capitalization
- Consistency in application

### Common Approaches

| Approach | Consideration |
|----------|---------------|
| Expense all development | Simplicity (if immaterial) |
| Useful life | Must reflect management's actual estimate; do not shorten it just to be conservative |
| Detailed tracking | Required for significant investments |

---

## Recent Developments

### ASU 2025-06 (Internal-Use Software)

Issued September 2025 to fit iterative development. See [After Adopting ASU 2025-06](#after-adopting-asu-2025-06) for the new capitalization test and the effective date in the Overview.

### Agile Development

Technological feasibility (ASC 985-20) is hard to pinpoint in agile projects:
- Continuous development cycles
- Minimum viable product approach
- Consider working model criterion

### Artificial Intelligence/Machine Learning

| Component | Treatment |
|-----------|-----------|
| Training data acquisition | Generally expense |
| Algorithm development | Follow software guidance |
| Ongoing training | Generally expense |

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 985-20](https://asc.fasb.org/)
- [FASB ASC 350-40](https://asc.fasb.org/)
- [AICPA](https://www.aicpa.org/) — search for: Software Revenue Recognition Guide
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Software Revenue Recognition Guide
- [Deloitte Accounting Research Tool (DART)](https://dart.deloitte.com/USDART/home) — search for: Software Revenue Recognition

---

## Navigation

← [Back to Industry (900s)](README.md) | [Back to Main Guide](../../README.md)
