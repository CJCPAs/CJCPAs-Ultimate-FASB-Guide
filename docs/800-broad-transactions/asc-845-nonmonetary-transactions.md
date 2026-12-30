# ASC 845: Nonmonetary Transactions

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> Accounting for exchanges and transfers of nonfinancial assets.

## Overview

ASC 845 provides guidance on accounting for nonmonetary transactions—exchanges of goods, services, or other nonfinancial assets without significant monetary consideration. The key issue is determining whether to recognize gain or loss based on fair value or carry over the book value.

> **Core Principle (paraphrased):** Nonmonetary exchanges should be measured at fair value unless the exchange lacks commercial substance, fair value is not determinable, or a specific scope exception applies.

---

## Scope

### Transactions Covered

- Exchanges of nonmonetary assets
- Nonreciprocal transfers (contributions, dividends in kind)
- Barter transactions

> **Check ASC 606 and ASC 610-20 first.** Since those standards took effect, most exchanges fall outside ASC 845. A transfer to a **customer** for noncash consideration follows ASC 606; a transfer of a nonfinancial asset to a **noncustomer** for noncash consideration generally follows ASC 610-20. ASC 845 mainly remains for exchanges that facilitate sales to other customers, certain inventory purchases and sales with the same counterparty, nonreciprocal transfers, and other exchanges those Topics do not reach. EY notes diversity in practice, so document the scope conclusion. Sources: [PwC, disposals other than by sale](https://viewpoint.pwc.com/dt/us/en/pwc/accounting_guides/property_plant_equip/property_plant_equip_US/chapter6assetdisposal_US/63disposalsother_US.html); [Deloitte, scope of ASC 610-20](https://dart.deloitte.com/USDART/home/codification/revenue/asc606-10/roadmap-revenue-recognition/chapter-17-sales-nonfinancial-assets-within/17-2-scope-asc-610-20).

### Exclusions

| Excluded Transaction | Applicable Guidance |
|---------------------|---------------------|
| Business combinations | ASC 805 |
| Transfers to customers for noncash consideration | ASC 606 |
| Transfers of nonfinancial assets to noncustomers for noncash consideration | ASC 610-20 (generally) |
| Transfers to owners (spin-offs) | ASC 505-60 |
| Stock issued for services | ASC 718 |
| Contributions to/from NFP | ASC 958 |
| Involuntary conversions | ASC 610-30 (formerly 605-40) |

---

## Key Concept: Commercial Substance

### Definition

A nonmonetary exchange has **commercial substance** if the entity's future cash flows are expected to **change significantly** as a result.

### Indicators of Commercial Substance

| Factor | Commercial Substance |
|--------|---------------------|
| Cash flows differ significantly in risk | Yes |
| Cash flows differ significantly in timing | Yes |
| Cash flows differ significantly in amount | Yes |
| Entity-specific value differs from FV | May indicate |
| Exchange for similar productive assets | Often no, but test the cash flows; "similar" alone is not the criterion |

### Two-Part Test

An exchange has commercial substance if either:
1. **Configuration of cash flows** differs significantly (risk, timing, amount), OR
2. **Entity-specific value** of assets received differs from assets given up, and the difference is significant relative to fair values

---

## Measurement Principles

### Fair Value Measurement (Commercial Substance)

**When exchange has commercial substance:**
- Measure at fair value of assets given up
- OR fair value of assets received (if more clearly evident)
- Recognize gain or loss

**Journal Entry Example:**
```
Dr. New Asset (at FV received)            $100,000
Dr. Accumulated Depreciation               $40,000
    Cr. Old Asset (at cost)                      $80,000
    Cr. Gain on Exchange                         $60,000
```

### Carrying Amount Measurement (No Commercial Substance)

**When exchange lacks commercial substance:**
- No gain recognized (except on boot received, below)
- An indicated loss **is** recognized: if fair value is below book value, write down first
- New asset = Book value of old asset + boot paid (or − boot received)
- Exception: If boot under 25% is received, partial gain recognized

**Journal Entry Example:**
```
Dr. New Asset (at BV of old)              $40,000
Dr. Accumulated Depreciation              $40,000
    Cr. Old Asset (at cost)                      $80,000
```

---

## Boot (Monetary Consideration)

### What Is Boot?

Cash or other monetary consideration exchanged as part of a nonmonetary transaction.

### Impact on Accounting

| Situation | Treatment |
|-----------|-----------|
| Boot paid | Add to basis of asset received |
| Boot received (< 25% of FV), exchange measured at carrying amount | Recognize proportional gain |
| Boot (≥ 25% of FV) | Treat as monetary transaction by both parties |

### Boot Threshold: 25% Rule

**Calculate:**
```
Boot Percentage = Boot Received ÷ (Boot Received + FV of Nonmonetary Assets Received)
```

**If boot percentage:**
- **< 25%:** Nonmonetary exchange rules apply; the receiver recognizes partial gain if the exchange lacks commercial substance (with commercial substance, the full gain is recognized anyway)
- **≥ 25%:** Fully monetary transaction; recognize full gain

---

## Practical Examples

### Example 1: Exchange with Commercial Substance

**Scenario:** Company A exchanges equipment for different equipment from Company B.

| Item | Company A | Company B |
|------|-----------|-----------|
| Asset given—Cost | $100,000 | $80,000 |
| Asset given—Accum Depr | $60,000 | $30,000 |
| Asset given—Book Value | $40,000 | $50,000 |
| Asset given—Fair Value | $75,000 | $75,000 |

**Company A's Journal Entry:**
```
Dr. Equipment (new)                       $75,000
Dr. Accumulated Depreciation              $60,000
    Cr. Equipment (old)                         $100,000
    Cr. Gain on Exchange                         $35,000
```

Gain = FV received ($75,000) − BV given ($40,000) = $35,000

### Example 2: Exchange WITHOUT Commercial Substance

**Scenario:** Similar trucks exchanged between delivery companies (same risk/timing of cash flows).

| Company A Data | Amount |
|----------------|--------|
| Truck given—Cost | $50,000 |
| Truck given—Accum Depr | $30,000 |
| Truck given—Book Value | $20,000 |
| Truck given—Fair Value | $25,000 |

**No commercial substance—defer gain:**
```
Dr. Truck (new, at BV)                    $20,000
Dr. Accumulated Depreciation              $30,000
    Cr. Truck (old)                             $50,000
```

### Example 3: Exchange with Boot (< 25%)

**Scenario:** Asset exchange, **without** commercial substance, plus $10,000 cash received.

| Data | Amount |
|------|--------|
| Asset given—BV | $30,000 |
| Asset given—FV | $50,000 |
| Asset received—FV | $40,000 |
| Boot received | $10,000 |

**Boot percentage:** $10,000 ÷ ($10,000 + $40,000) = 20% (< 25%)

**Total gain if fully recognized:** $50,000 − $30,000 = $20,000

**Gain recognized (proportional):** $20,000 × 20% = $4,000

**Journal Entry:**
```
Dr. New Asset                             $24,000
Dr. Cash                                  $10,000
    Cr. Old Asset (net of accum. depr.)         $30,000
    Cr. Gain on Exchange                        $4,000
```

New asset basis = $30,000 BV − $10,000 boot + $4,000 gain recognized = $24,000
(Check: $40,000 FV received − $16,000 deferred gain = $24,000)

### Example 4: Exchange with Boot (≥ 25%)

**Scenario:** Asset exchange plus $30,000 cash received.

| Data | Amount |
|------|--------|
| Asset given—FV | $100,000 |
| Asset received—FV | $70,000 |
| Boot received | $30,000 |

**Boot percentage:** $30,000 ÷ ($30,000 + $70,000) = 30% (≥ 25%)

**Treatment:** Fully monetary—recognize entire gain.

---

## Determining Fair Value

### Hierarchy for Nonmonetary Transactions

1. **Quoted prices** in active markets
2. **Similar assets** with observable prices
3. **Valuation techniques** (income, market, cost approaches)

### When FV Not Determinable

If fair value cannot be reasonably determined:
- Use carrying amount of asset given up
- No gain or loss recognized

---

## Special Situations

### Advertising Barter Transactions

**General Rule (ASC 606):** If the counterparty is a customer, measure revenue at the fair value of the advertising or other noncash consideration received. If that cannot be reasonably estimated, use the standalone selling price of the advertising given.

The older rule that required a history of cash sales of similar advertising was superseded by ASC 606. If the exchange has no commercial substance, there is no ASC 606 contract and no revenue.

### Inventory Exchanges

Purchases and sales of inventory with the **same counterparty** that are entered into in contemplation of one another are combined and treated as **one nonmonetary exchange**, even if each is invoiced and settled in cash:
- Common in commodities and oil and gas (buy/sell arrangements)
- Finished goods given for raw materials or work in process: fair value, if determinable and the exchange has commercial substance
- All other same-line-of-business inventory exchanges (such as finished goods for finished goods): carrying amount, so no gross-up of revenue

### Involuntary Conversions

Insurance proceeds received for destroyed assets:
- Generally results in gain/loss recognition
- Not subject to ASC 845; see ASC 610-30 and, for proceeds above the recognized loss, ASC 450-30

---

## Disclosure Requirements

### Required Disclosures

1. **Nature** of transaction
2. **Basis of accounting** for assets transferred
3. **Gains or losses** recognized
4. **Fair value** of assets involved (if determinable)

### Example Disclosure

> **Nonmonetary Transactions:** During 20XX, the Company exchanged manufacturing equipment with a net book value of $X million for similar equipment from another manufacturer. No gain or loss was recognized because the exchange lacked commercial substance. The fair value of the assets exchanged was approximately $X million.

---

## Private Company Considerations

### Common Situations

- Vehicle/equipment trade-ins
- Property exchanges
- Barter arrangements with vendors

### Practical Approach

1. Identify if transaction is monetary or nonmonetary
2. Assess commercial substance
3. Determine appropriate measurement basis
4. Document analysis

---

## Common Audit Issues

1. **Commercial substance** — Incorrectly concluding exchange has substance
2. **Fair value determination** — Inadequate support for values used
3. **Boot calculations** — Errors in percentage calculation
4. **Similar assets** — Not recognizing lack of commercial substance
5. **Gain recognition** — Recognizing gains when not appropriate
6. **Related party exchanges** — Additional scrutiny required
7. **Disclosure completeness** — Missing required disclosures

---

## Related Standards

| Standard | Relationship |
|----------|-------------|
| ASC 360 | PP&E recognition and measurement |
| ASC 820 | Fair value measurement |
| ASC 606 | Revenue from contracts with customers |
| ASC 610-20 | Gains from sales of nonfinancial assets |

---

## Summary Decision Tree

```
Is the transaction nonmonetary and outside ASC 606 and ASC 610-20?
│
├── No → Apply other GAAP (ASC 606, ASC 610-20, etc.)
│
└── Yes → Does it have commercial substance?
          │
          ├── Yes → Can FV be determined?
          │         │
          │         ├── Yes → Measure at FV; recognize gain/loss
          │         │
          │         └── No → Use carrying amount; no gain (recognize any indicated loss)
          │
          └── No → Was boot received?
                   │
                   ├── No → Use carrying amount; no gain (recognize any indicated loss)
                   │
                   └── Yes → Is boot ≥ 25%?
                             │
                             ├── Yes → Monetary transaction; full gain/loss
                             │
                             └── No → Proportional gain; limited recognition
```

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 845](https://asc.fasb.org/)
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Property, Plant, and Equipment Guide

---

## Navigation

← [Back to Broad Transactions (800s)](README.md) | [Main Guide](../../README.md)
