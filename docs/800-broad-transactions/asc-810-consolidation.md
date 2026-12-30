# ASC 810: Consolidation

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> The comprehensive standard for determining when and how to consolidate entities.

## Overview

ASC 810 provides guidance on when a reporting entity should consolidate another entity in its financial statements. It establishes two primary consolidation models: the Variable Interest Entity (VIE) model and the Voting Interest Entity model.

**Core Principle (paraphrased):**
> A reporting entity with a controlling financial interest in another entity should consolidate that entity.

---

## Scope

### Applies To:
- All legal entities (corporations, LLCs, partnerships, trusts)
- Variable interest entities
- Voting interest entities
- Limited partnerships and similar structures

### Does NOT Apply To:
- Employer's interest in employee benefit plans (ASC 712, 715)
- Investment companies (ASC 946) for investment accounting
- Governmental entities (GASB)

---

## The Consolidation Decision Framework

### Primary Question

**Does the reporting entity have a controlling financial interest?**

### Decision Tree

```
START: Is the entity a VIE?
        │
        ├── YES → Apply VIE Model
        │         Is reporting entity the Primary Beneficiary?
        │         │
        │         ├── YES → CONSOLIDATE
        │         └── NO → Do not consolidate (may need equity method)
        │
        └── NO → Apply Voting Interest Model
                  Does reporting entity have majority voting interest?
                  │
                  ├── YES → CONSOLIDATE
                  └── NO → Do not consolidate (may need equity method)
```

---

## Variable Interest Entity (VIE) Model

### What is a VIE?

A legal entity that has **ANY** of the following characteristics:

| Characteristic | Description |
|----------------|-------------|
| **Insufficient equity** | Equity investment at risk is insufficient to finance activities without additional subordinated financial support |
| **Lack of control** | Equity holders as a group lack power to direct activities that most significantly impact economic performance |
| **Lack of loss exposure or upside** | Equity holders are shielded from expected losses (e.g., by a guarantee) or their residual returns are capped |
| **Non-substantive voting rights** | Some investors' voting rights are disproportionate to their economics **and** substantially all activities involve or are conducted for an investor with disproportionately few votes |

### Equity Sufficiency Test

**Generally:** Equity < 10% of total assets = Rebuttable presumption of insufficient equity. The reverse is not true: 10% or more is **not** a safe harbor, and sufficiency must still be demonstrated.

**Factors to consider:**
- Entity's activities and assets
- Historical capital needs
- Comparison to similar entities
- Expected variability of future cash flows

### Variable Interests

**Definition:** Contractual, ownership, or other pecuniary interests that change with changes in the entity's net asset fair value.

| Variable Interests | Not Variable Interests |
|-------------------|------------------------|
| Equity investments | The entity's own operating assets |
| Debt the entity owes, especially subordinated (absorbs credit risk) | Trade payables/receivables at market |
| Guarantees | Operating leases at market |
| Certain service contracts | Fixed-price service contracts |
| Residual value guarantees | Typical employee relationships |
| Certain derivatives with entity (many plain swaps create, rather than absorb, variability) | |

### Primary Beneficiary Determination

The primary beneficiary is the party that has **BOTH**:

| Criterion | Description |
|-----------|-------------|
| **Power** | Power to direct the activities that most significantly impact the VIE's economic performance |
| **Economics** | Obligation to absorb losses OR right to receive benefits that could potentially be significant to the VIE |

### Key Activities Analysis

**Question:** Which activities most significantly impact economic performance?

| Entity Type | Typical Key Activities |
|-------------|------------------------|
| Real estate | Operating/leasing, selling property |
| Lending SPE | Managing/servicing loans, workout decisions |
| Securitization | Servicing, credit decisions, liquidation |
| Manufacturing JV | Production, sales, product development |

### Shared Power

If power is shared among multiple parties and both have economics:
- Determine if a single party has power
- Consider substantive participating rights
- If no single party → No primary beneficiary, unless the parties are related: a related party group with both characteristics needs further analysis

### Reconsideration Events

**Primary beneficiary:** Reassess continuously, every reporting period.

**VIE status:** Reassess only upon events such as:
- Changes in governing documents or contracts
- Changes in equity investment
- Changes in relationships between variable interest holders
- New variable interests or changes to existing ones

---

## Voting Interest Entity Model

### Majority Voting Interest

**General Rule:** Consolidate if >50% voting interest

### Exceptions to Majority Voting

| Exception | Description |
|-----------|-------------|
| **Noncontrolling shareholder rights** | Substantive participating rights may overcome majority ownership |
| **Bankruptcy/legal restrictions** | Control may be with court or trustee |
| **Contractual arrangements** | May transfer effective control to minority |

### Substantive Participating Rights

Rights that allow minority to participate in significant financial and operating decisions in ordinary course of business:

| Substantive Rights | Non-Substantive Rights |
|--------------------|------------------------|
| Approval of operating/capital budgets | Protective rights only |
| Selection of management | Rights exercisable only on trigger events |
| Setting compensation | Rights requiring super-majority |
| Establishing operating/financing policies | Rights subject to significant economic barriers |

### Limited Partnerships

**Special Rules (after ASU 2015-02):**
- The old presumption that the general partner controls a limited partnership was **eliminated**
- A limited partnership (or similar entity) is a **VIE** unless limited partners with at-risk equity have substantive:
  - Kick-out rights (a simple majority or less can remove the GP without cause), OR
  - Participating rights
- If it is not a VIE, a limited partner holding a majority of the kick-out rights generally consolidates; the GP generally does not

---

## Consolidation Procedures

### Initial Consolidation

**At Acquisition Date:**

1. Measure identifiable assets and liabilities at fair value
2. Measure noncontrolling interest (NCI) at fair value
3. Calculate goodwill or gain on bargain purchase
4. Eliminate intercompany investments

### Ongoing Consolidation

**Each Period:**

1. Add 100% of subsidiary assets, liabilities, revenues, expenses
2. Eliminate intercompany transactions:
   - Intercompany sales/purchases
   - Intercompany receivables/payables
   - Intercompany profit in inventory
   - Intercompany dividends
   - Intercompany interest
3. Attribute net income to controlling and noncontrolling interests
4. Present NCI in equity section

### Journal Entry Format

**Elimination of Investment:**
```
Dr. Common Stock—Subsidiary         $XXX
Dr. Retained Earnings—Subsidiary    $XXX
Dr. Goodwill                        $XXX
    Cr. Investment in Subsidiary            $XXX
    Cr. Noncontrolling Interest             $XXX
```

**Elimination of Intercompany Sale:**
```
Dr. Sales                           $XXX
    Cr. Cost of Goods Sold                  $XXX
```

**Elimination of Intercompany Profit in Inventory:**
```
Dr. Cost of Goods Sold              $XXX
    Cr. Inventory                           $XXX
```

---

## Noncontrolling Interest (NCI)

### Presentation

| Statement | Presentation |
|-----------|--------------|
| **Balance Sheet** | Separate component of equity, clearly identified |
| **Income Statement** | Net income attributable to NCI separately stated |
| **Statement of Changes in Equity** | NCI shown separately |

### Measurement Options (at acquisition)

US GAAP requires **fair value** (full goodwill recognized). The proportionate share method is an IFRS choice and is not available under US GAAP.

### Changes in Parent's Ownership

| Transaction | Accounting |
|-------------|------------|
| **Parent acquires additional shares (maintains control)** | Equity transaction—no gain/loss recognized |
| **Parent sells shares (maintains control)** | Equity transaction—no gain/loss recognized |
| **Parent sells shares (loses control)** | Deconsolidation—recognize gain/loss |

---

## Deconsolidation

### When to Deconsolidate

- Loss of controlling financial interest
- Subsidiary enters bankruptcy and control transferred
- Contractual loss of control

### Accounting Treatment

1. Derecognize subsidiary's assets and liabilities
2. Recognize any retained investment at fair value
3. Recognize gain or loss in income
4. Reclassify amounts in AOCI to income (if applicable)

### Gain/Loss Calculation

| Component | Amount |
|-----------|--------|
| Fair value of consideration received | $XXX |
| Fair value of retained investment | XXX |
| Carrying amount of NCI at deconsolidation (including its share of AOCI) | XXX |
| **Total** | $XXX |
| Less: Carrying amount of 100% of subsidiary's net assets | (XXX) |
| **Gain (Loss)** | $XXX |

---

## Practical Examples

### Example 1: VIE Analysis

**Facts:**
- Company A creates Entity B to lease equipment
- Entity B has:
  - $10 million in assets (equipment)
  - $1 million equity from unrelated investor
  - $9 million debt guaranteed by Company A
- Company A has option to purchase equipment at end of lease
- Unrelated investor receives fixed preferred return
- Company A directs all leasing decisions

**Step 1: Is Entity B a VIE?**

| Characteristic | Analysis |
|----------------|----------|
| Insufficient equity? | $1M / $10M = 10% → Not presumed insufficient, but not proven sufficient |
| Equity lacks power? | YES—Company A directs activities |
| Equity's returns capped? | YES—investor gets a fixed preferred return; Company A has the upside through its purchase option |
| Equity shielded from losses? | Analyze—the guarantee protects the lender, not necessarily the investor. One characteristic is enough, so the conclusion does not depend on this one |

**Conclusion:** Entity B is a VIE

**Step 2: Is Company A the Primary Beneficiary?**

| Criterion | Analysis |
|-----------|----------|
| Power? | YES—directs leasing activities (key activity) |
| Economics? | YES—absorbs losses via guarantee; receives benefits via purchase option |

**Conclusion:** Company A is primary beneficiary → **CONSOLIDATE**

---

### Example 2: Voting Interest with NCI

**Facts:**
- Parent Co. acquires 80% of Subsidiary for $800,000
- Fair value of Subsidiary's identifiable net assets: $900,000
- Fair value of NCI (20%): $200,000
- After acquisition, Parent eliminates $100,000 intercompany sale with $20,000 profit in ending inventory

**At Acquisition:**

NCI fair value: $200,000
Goodwill: ($800,000 + $200,000) - $900,000 = $100,000

**Consolidation Entries:**

*Investment elimination:*
```
Dr. Identifiable Net Assets         $900,000
Dr. Goodwill                        $100,000
    Cr. Investment in Subsidiary            $800,000
    Cr. Noncontrolling Interest             $200,000
```

*Intercompany sale elimination:*
```
Dr. Sales                           $100,000
    Cr. Cost of Goods Sold                  $100,000
```

*Intercompany profit elimination:*
```
Dr. Cost of Goods Sold              $20,000
    Cr. Inventory                           $20,000
```

---

### Example 3: Change in Ownership (Maintaining Control)

**Facts:**
- Parent owns 80% of Subsidiary
- NCI (20%) carrying amount: $150,000
- Parent acquires additional 10% for $90,000
- Fair value of 10% interest: $90,000

**Analysis:**
- Parent maintains control (80% → 90%)
- Equity transaction—no gain/loss

**Entry:**
```
Dr. Noncontrolling Interest         $75,000  (50% of $150,000)
Dr. Additional Paid-in Capital      $15,000  (plug)
    Cr. Cash                                 $90,000
```

---

### Example 4: Deconsolidation

**Facts:**
- Parent owns 100% of Subsidiary with net assets of $500,000
- Parent sells 70% for $420,000
- Fair value of retained 30%: $180,000
- No amounts in AOCI

**Calculation:**

| Component | Amount |
|-----------|-------:|
| Consideration received | $420,000 |
| Fair value of retained interest | 180,000 |
| Carrying amount of NCI (none; 100% owned) | 0 |
| **Total** | **$600,000** |
| Carrying amount of net assets | (500,000) |
| **Gain on deconsolidation** | **$100,000** |

**Entry:**
```
Dr. Cash                            $420,000
Dr. Investment in Former Subsidiary $180,000
    Cr. Net Assets of Subsidiary            $500,000
    Cr. Gain on Deconsolidation             $100,000
```

---

## Private Company Alternatives

### VIE Alternative for Common Control (ASU 2018-17)

[ASU 2018-17](https://storage.fasb.org/ASU%202018-17.pdf) replaced the older leasing-only alternative (ASU 2014-07). A private company may elect not to apply VIE guidance to a legal entity when **all** of these are met:
- The reporting entity and the legal entity are under common control
- The reporting entity and the legal entity are not under common control of a public business entity
- The legal entity is not a public business entity
- The reporting entity does not have a controlling financial interest in the legal entity under the **voting interest** model

It is not limited to leasing, and no guarantee or lease condition applies.

**If Elected:**
- Apply it to **all** qualifying entities under common control (all or nothing)
- The voting interest model still applies
- Give enhanced disclosures about involvement with, and exposure to, the entities not evaluated as VIEs
- Effective for private companies for fiscal years beginning after December 15, 2020

### Common Control Leasing Arrangements (Most Common Use)

**Practical Impact:**
- Avoids consolidating common-control lessors
- Particularly helpful for real estate owned by related parties
- Must disclose arrangement details, and evaluate guarantees of the lessor's debt under ASC 460

---

## Disclosure Requirements

### VIEs

**Primary Beneficiary:**
- Carrying amounts and classification of VIE assets and liabilities
- Lack of recourse to general credit of primary beneficiary

**Significant Variable Interest (not Primary Beneficiary):**
- Nature of involvement and when involvement began
- Nature, purpose, size of VIE
- Maximum exposure to loss
- Qualitative and quantitative information about involvement

### General Consolidation

- Consolidation policy
- Nature and effects of changes in ownership
- Terms of any restrictions on consolidated assets
- Information about NCI

### Collateralized Assets

If VIE assets can only be used to settle VIE obligations:
- Carrying amount of assets
- Carrying amount of liabilities with no recourse to general credit

---

## Common Implementation Issues

### 1. VIE Identification
- Not evaluating all relationships for variable interests
- Ignoring implicit variable interests
- Misapplying equity sufficiency test

### 2. Primary Beneficiary Analysis
- Focusing only on power OR economics (need both)
- Not identifying key activities correctly
- Ignoring related party relationships

### 3. Ongoing Reassessment
- Not reassessing the primary beneficiary every period, or VIE status upon reconsideration events
- Missing changes that trigger reassessment
- Improper documentation of conclusions

### 4. Consolidation Mechanics
- Incomplete intercompany eliminations
- Improper allocation of income to NCI
- Missing upstream/downstream transactions

### 5. Related Parties
- Not aggregating related party interests
- Ignoring de facto agent relationships
- Missing common control arrangements

---

## Related Party Considerations

### VIE Analysis with Related Parties

When determining primary beneficiary, consider:
- Whether a related party group together has both power and economics (then determine whether one member is the primary beneficiary)
- For decision-maker fees, indirect interests held through related parties under common control are weighed **proportionately** (ASU 2018-17)
- De facto agents (parties acting on behalf of others)
- Principal-agent relationships

### De Facto Agent Indicators

| Indicator |
|-----------|
| Party cannot finance its operations without subordinated financial support from the reporting entity |
| Party received its interests as a contribution or loan from the reporting entity |
| Party is an officer, employee, or governing board member of the reporting entity |
| Party cannot sell, transfer, or encumber its interests without the reporting entity's approval |
| Party has a close business relationship, such as a professional service provider and a significant client |

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 810](https://asc.fasb.org/)
- [KPMG Financial Reporting View](https://frv.kpmg.us/) — search for: Consolidation
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Consolidation and Equity Method of Accounting Guide
- [Deloitte Accounting Research Tool (DART)](https://dart.deloitte.com/USDART/home) — search for: Consolidation
- [EY](https://www.ey.com/) — search for: Financial Reporting Developments—Consolidation

---

## Navigation

← [Back to Broad Transactions (800s)](README.md) | [Back to Main Guide](../../README.md)
