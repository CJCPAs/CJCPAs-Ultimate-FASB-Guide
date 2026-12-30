# ASC 805: Business Combinations

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> Accounting for acquisitions using the acquisition method.

## Overview

ASC 805 requires that all business combinations be accounted for using the acquisition method. This approach results in recognizing the identifiable assets acquired and liabilities assumed at their fair values as of the acquisition date, with any excess purchase price over net assets recognized as goodwill.

**Core Principle (paraphrased):**
An acquirer of a business recognizes the identifiable assets acquired, the liabilities assumed, and any noncontrolling interest in the acquiree at their acquisition-date fair values.

---

## Scope

### Applies To:
- Transactions in which an acquirer obtains control of one or more businesses
- Combinations achieved by contract alone (stapling arrangements)
- Combinations achieved in stages (step acquisitions)

### Does NOT Apply To:
- Formation of joint ventures in the joint venture's own statements (ASC 805-60 applies to those formed on or after January 1, 2025, under ASU 2023-05: contributed net assets are recorded at fair value)
- Acquisition of assets that do not constitute a business
- Combinations of entities under common control (apply ASC 805-50)
- Not-for-profit combinations (apply ASC 958-805)

---

## Business vs. Asset Acquisition

### Definition of a Business

A business is an integrated set of activities and assets capable of being conducted and managed to provide goods or services to customers, generate investment income, or generate other income from ordinary activities.

### ASU 2017-01: Clarifying the Definition

**Screen Test (Required):**
If substantially all of the fair value of the **gross** assets acquired is concentrated in a single identifiable asset (or group of similar identifiable assets), the set is NOT a business and no further analysis is needed.

**If screen not met, evaluate:**
- Does the set include an input AND a substantive process that together significantly contribute to the ability to create outputs?

### Why It Matters

| Business Combination | Asset Acquisition |
|---------------------|-------------------|
| Goodwill recognized | No goodwill |
| Fair value allocation to all assets | Cost allocated based on relative fair value |
| Transaction costs expensed | Transaction costs capitalized |
| Contingent consideration at fair value | Contingent consideration generally recognized when the contingency is resolved and the amount is paid or payable (other GAAP, such as ASC 815, can require earlier recognition) |
| Deferred taxes recorded, affecting goodwill | Deferred taxes recorded, adjusting the assets' cost (simultaneous equations, ASC 740-10-25-51) |
| In-process R&D capitalized | In-process R&D expensed if no alternative future use |

---

## The Acquisition Method

### Step 1: Identify the Acquirer

The acquirer is the entity that obtains control of the acquiree.

**Factors to Consider:**
- Relative voting rights after combination
- Existence of large minority voting interest
- Composition of governing body
- Composition of senior management
- Terms of equity exchange
- Relative size
- If the acquiree is a VIE, the primary beneficiary is generally the acquirer. ASU 2025-03 changes this for deals effected mainly by exchanging equity when the legal acquiree is a VIE that is a business: use the general factors above (annual periods beginning after December 15, 2026, all entities)

### Step 2: Determine the Acquisition Date

The date on which the acquirer obtains control of the acquiree.

**Generally:** The closing date (when consideration transferred, assets acquired, liabilities assumed)

### Step 3: Recognize and Measure Identifiable Assets and Liabilities

**Recognition Criteria:**
Must meet definition of asset/liability at acquisition date (not necessarily recognition criteria under other GAAP).

**Measurement:**
Generally at fair value as of acquisition date.

**Exceptions to Fair Value:**
| Item | Measurement |
|------|-------------|
| Income taxes | ASC 740 (not fair value) |
| Contract assets and contract liabilities from customer contracts | ASC 606, as if the acquirer had originated the contract (ASU 2021-08; annual periods beginning after 12/15/2022 public, 12/15/2023 others) |
| Certain purchased loans | Fair value plus an allowance for credit losses ("gross-up") for PCD assets; ASU 2025-08 extends this to purchased seasoned loans (annual periods beginning after 12/15/2026) |
| Employee benefits | ASC 712, 715 |
| Indemnification assets | Same as indemnified item |
| Reacquired rights | Remaining contractual term (no renewals) |
| Share-based awards | ASC 718 for replacement awards |
| Assets held for sale | Fair value less costs to sell |
| Leases | Per ASC 842 |

### Step 4: Recognize and Measure Goodwill or Bargain Purchase Gain

**Goodwill Formula:**
```
Goodwill = Consideration Transferred
         + Fair Value of Noncontrolling Interest (if any)
         + Fair Value of Previously Held Equity Interest (if any)
         - Net Identifiable Assets Acquired at Fair Value
```

**Bargain Purchase:**
If the above calculation results in a negative number:
1. Reassess whether all assets and liabilities are identified
2. Review measurement procedures
3. If still negative, recognize gain in earnings

---

## Consideration Transferred

### Types of Consideration

| Type | Measurement |
|------|-------------|
| Cash | Amount paid |
| Equity instruments | Fair value at acquisition date |
| Contingent consideration | Fair value at acquisition date |
| Previously held equity interest | Fair value at acquisition date |

### Contingent Consideration

**Initial Recognition:**
Fair value at acquisition date (even if payment not probable)

**Subsequent Accounting:**

| Classification | Treatment |
|----------------|-----------|
| Liability (most common) | Remeasure to fair value; changes in earnings |
| Equity | No remeasurement |
| Asset | Remeasure under appropriate GAAP |

---

## Identifiable Intangible Assets

### Recognition Criteria

Intangible asset is identifiable if it:
1. Is separable (can be sold, licensed, transferred), OR
2. Arises from contractual or legal rights

### Common Intangibles Acquired

| Category | Examples |
|----------|----------|
| **Marketing-related** | Trademarks, trade names, domain names |
| **Customer-related** | Customer lists, customer relationships, backlog |
| **Artistic-related** | Copyrights, photographs |
| **Contract-based** | Licensing agreements, franchise agreements, employment contracts |
| **Technology-based** | Patents, trade secrets, software |

### Assembled Workforce

Generally NOT recognized separately (subsumed into goodwill) because it does not meet the separability or contractual-legal criterion.

---

## Noncontrolling Interest (NCI)

### Measurement Options

**US GAAP has one method:** NCI is measured at **fair value** at the acquisition date, which includes NCI's share of goodwill ("full goodwill"). When control is obtained, the acquirer recognizes 100% of goodwill.

**Not allowed under US GAAP:** Measuring NCI at its proportionate share of identifiable net assets ("partial goodwill"). That choice exists only under IFRS 3.

### Subsequent Accounting

- Present NCI in equity, separate from parent's equity
- Attribute net income/comprehensive income to NCI
- Changes in parent's ownership while retaining control → equity transactions

---

## Step Acquisitions

### Previously Held Equity Interest

When an acquirer obtains control through a step acquisition:

1. **Remeasure** previously held equity interest to fair value at acquisition date
2. **Recognize gain/loss** in earnings
3. Reclassify any amounts in AOCI related to the investment to earnings

**Journal Entry (simplified):**
```
Dr. Investment (to fair value)    $XXX
    Cr. Gain on Step Acquisition         $XXX
```

---

## Measurement Period

### Definition

Period after acquisition date during which acquirer may adjust provisional amounts.

**Maximum:** One year from acquisition date

### Requirements

- New information about facts and circumstances that existed at acquisition date
- Record the adjustment in the reporting period it is **determined**, including the catch-up effect on earnings (such as depreciation). Do **not** restate prior periods (ASU 2015-16)
- New information about events after the acquisition date is not a measurement period adjustment; account for it in the current period, generally in earnings

---

## Transaction Costs

### Treatment

**Expense as incurred** (not part of consideration transferred)

| Cost Type | Treatment |
|-----------|-----------|
| Investment banker fees | Expense |
| Legal fees | Expense |
| Accounting fees | Expense |
| Valuation fees | Expense |
| Costs to issue debt | Deduct from the debt's carrying amount and amortize (ASC 835-30) |
| Costs to issue equity | Reduce equity proceeds per ASC 505 |

---

## Pushdown Accounting

### Definition

Recording in the acquiree's separate financial statements the fair value adjustments from the acquisition.

### Requirements (ASU 2014-17)

- **Option** for acquired entity to apply pushdown accounting
- Can elect upon change-in-control event
- Once elected, cannot be reversed

---

## Practical Examples

### Example 1: Basic Acquisition with Goodwill

**Facts:**
- Acquirer pays $10,000,000 cash for 100% of Target
- Fair value of identifiable assets: $12,000,000
- Fair value of liabilities assumed: $4,000,000

**Calculation:**
Net identifiable assets: $12,000,000 - $4,000,000 = $8,000,000
Goodwill: $10,000,000 - $8,000,000 = $2,000,000

**Journal Entry:**
```
Dr. Identifiable Assets          $12,000,000
Dr. Goodwill                     $2,000,000
    Cr. Liabilities Assumed              $4,000,000
    Cr. Cash                             $10,000,000
```

---

### Example 2: Acquisition with Contingent Consideration

**Facts:**
- Cash paid at closing: $8,000,000
- Contingent payment: $2,000,000 if EBITDA exceeds $5M in Year 1
- Fair value of contingent consideration at acquisition: $1,200,000
- Net identifiable assets at fair value: $7,500,000

**Total Consideration:**
$8,000,000 + $1,200,000 = $9,200,000

**Goodwill:**
$9,200,000 - $7,500,000 = $1,700,000

**At Acquisition:**
```
Dr. Identifiable Assets          $XX,XXX,XXX
Dr. Goodwill                     $1,700,000
    Cr. Liabilities Assumed              $XX,XXX,XXX
    Cr. Cash                             $8,000,000
    Cr. Contingent Consideration Liability $1,200,000
```

**Year 1 (if EBITDA achieved and $2M paid):**
```
Dr. Contingent Consideration Liability $1,200,000
Dr. Change in Fair Value of Contingent 
    Consideration (Loss)         $800,000
    Cr. Cash                             $2,000,000
```

---

### Example 3: Acquisition with NCI (Full Goodwill Method)

**Facts:**
- Acquirer purchases 80% of Target for $8,000,000
- Fair value of 20% NCI: $2,000,000
- Fair value of identifiable net assets: $9,000,000

**Total Fair Value:**
$8,000,000 + $2,000,000 = $10,000,000

**Goodwill:**
$10,000,000 - $9,000,000 = $1,000,000

**Journal Entry:**
```
Dr. Identifiable Net Assets      $9,000,000
Dr. Goodwill                     $1,000,000
    Cr. Cash                             $8,000,000
    Cr. Noncontrolling Interest          $2,000,000
```

---

## Private Company Considerations

### PCC Alternatives

| Topic | Alternative |
|-------|-------------|
| **Goodwill** | Amortize straight-line over 10 years (or less); simplified impairment |
| **Intangibles** | Subsume noncompetes, and customer-related intangibles that cannot be sold or licensed independently, into goodwill (ASU 2014-18). **Requires electing the goodwill alternative** |

Both are also available to not-for-profit entities (ASU 2019-06), not to public business entities.

### Practical Implications

- Reduces complexity of intangible asset identification
- Reduces ongoing impairment testing burden
- Must be applied consistently

---

## Disclosure Requirements

### Required Disclosures

1. **Name and description** of acquiree
2. **Acquisition date**
3. **Percentage acquired**
4. **Primary reasons** for the combination
5. **How control was obtained**
6. **Fair value of consideration** (by type)
7. **Acquisition-date amounts** for major classes of assets/liabilities
8. **Contingent consideration** arrangements
9. **Goodwill:**
   - Amount expected to be tax deductible
   - Reporting unit(s) assigned
   - Qualitative factors contributing to goodwill
10. **Bargain purchase** (if applicable): Amount and reasons

### Measurement Period Adjustments

Disclose nature and amount of adjustments in period recognized.

---

## Common Implementation Issues

1. **Business definition** — Not applying screen test correctly
2. **Intangible identification** — Missing separable intangibles
3. **Contingent consideration** — Not remeasuring liability-classified amounts
4. **Transaction costs** — Capitalizing instead of expensing
5. **Measurement period** — Adjusting for events after acquisition date
6. **NCI measurement** — Using the proportionate share method, which US GAAP does not allow

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 805](https://asc.fasb.org/)
- [KPMG Financial Reporting View](https://frv.kpmg.us/) — search for: Business Combinations
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Business Combinations and Noncontrolling Interests Guide
- [Deloitte Accounting Research Tool (DART)](https://dart.deloitte.com/USDART/home) — search for: Accounting for Business Combinations
- [EY](https://www.ey.com/) — search for: Business Combinations Guide

---

## Navigation

← [Back to Broad Transactions (800s)](README.md) | [Back to Main Guide](../../README.md)
