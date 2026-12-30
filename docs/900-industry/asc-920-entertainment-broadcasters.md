# ASC 920: Entertainment—Broadcasters

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> Specialized accounting for television and radio broadcasters including license agreements and barter transactions.

## Overview

ASC 920 provides industry-specific guidance for television and radio broadcasters, addressing unique accounting issues including program license agreements, barter transactions, and network affiliation agreements.

> **Core Principle (paraphrased):** Broadcasters must properly account for the costs and revenues associated with program licensing, recognizing that programming rights represent valuable assets that are consumed over the license period.

---

## Scope

### Applies To

- Television broadcasters
- Radio broadcasters
- Cable networks (content aspects)
- Streaming services (certain aspects)
- Network affiliates

### Key Accounting Areas

| Area | Key Issues |
|------|------------|
| **Program licenses** | Asset recognition, amortization |
| **Barter transactions** | Revenue and expense measurement |
| **Network affiliation** | Revenue sharing, compensation |
| **Advertising revenue** | Recognition timing |

---

## Program License Agreements

### Asset Recognition

**Recognize program license asset when:**
1. License period has begun
2. Program is available for its first broadcast
3. Cost is known or reasonably determinable
4. Program material has been accepted

### Measurement

**Initial recognition:** Either the present value of the license payments or the gross amount of the liability, applied consistently

**Balance sheet classification:**
- ASU 2019-02 removed the old broadcaster rule that split the asset into current and noncurrent based on estimated time of usage. It is effective for all entities now ([Deloitte summary](https://www.iasplus.com/en/publications/us/eitf-snapshot/2019/january))
- No specific rule replaced it. Choose a supportable classification under general balance sheet guidance and apply it consistently
- Programs not yet available: no asset yet; disclose the commitment

### Journal Entry—License Agreement

**License terms:** 3-year license, $1,200,000, payable annually

**At inception (if available immediately):**
```
Dr. Program License Rights              $1,200,000
    Cr. Program License Liability              $1,200,000
```

**Note:** If the present value approach is used, record the discounted amount and accrete interest

---

## Program Amortization

### Methods

| Method | When Used |
|--------|-----------|
| **Per-play** | Limited plays, defined runs |
| **Straight-line** | Multiple plays over license period |
| **Accelerated** | Higher value for initial broadcasts |

### Per-Play Amortization

**Example:** Movie license for 5 plays, cost $500,000

| Play | Percentage | Amortization |
|------|------------|--------------|
| 1st | 50% | $250,000 |
| 2nd | 25% | $125,000 |
| 3rd | 12% | $60,000 |
| 4th | 8% | $40,000 |
| 5th | 5% | $25,000 |

**Journal Entry—First broadcast:**
```
Dr. Program Amortization Expense        $250,000
    Cr. Accumulated Amortization               $250,000
```

### Series/Syndication

**Off-network series:** Amortize based on estimated revenue or viewership

```
Amortization Rate = Estimated Revenue per Episode / Total Estimated Revenue
```

---

## Barter Transactions

### Definition

Exchange of advertising time for programming, merchandise, or services.

### Accounting Treatment

**General rule (ASC 606-10-32-21 and 32-22):** Measure noncash consideration at the estimated fair value, at contract inception, of the programming, goods, or services **received**

**When FV of what is received can be estimated:**
```
Dr. Program/Merchandise (at FV)          $50,000
    Cr. Deferred Barter Revenue                $50,000
```

**When it cannot be reasonably estimated:** Use the standalone selling price of the advertising time given up

> The older broadcaster rule (value the airtime surrendered first) was superseded by ASC 606. Swapping airtime for network programming, and similar exchanges, can need separate analysis; some broadcasters record no barter revenue for them.

### Barter Revenue Recognition

**Recognize when:**
- Advertising is broadcast
- At the amount measured above

### Example—Program Barter

**Terms:** Receive syndicated program in exchange for 30% of advertising time

**If the program received has a fair value of $100,000:**
```
Receive program:
Dr. Program Rights—Barter               $100,000
    Cr. Deferred Barter Revenue                $100,000

When advertising airs:
Dr. Deferred Barter Revenue             $100,000
    Cr. Barter Revenue                         $100,000

Amortize program:
Dr. Program Expense                     $100,000
    Cr. Program Rights—Barter                  $100,000
```

---

## Network Affiliation

### Types of Arrangements

| Arrangement | Description |
|-------------|-------------|
| **Affiliation agreement** | Local station carries network programming |
| **Network compensation** | Payment to affiliate for carrying programs |
| **Reverse compensation** | Affiliate pays network |

### Network Compensation Revenue

**Recognize when:**
- Earned (programming broadcast)
- Amount determinable

```
Dr. Network Compensation Receivable      $50,000
    Cr. Network Affiliation Revenue            $50,000
```

### Retransmission Fees

**Fees from cable/satellite operators:**
- Recognize over the service period
- Based on subscriber counts

---

## Advertising Revenue

### Recognition Principles

**Recognize when advertisements are broadcast:**

```
Dr. Accounts Receivable                 $100,000
    Cr. Advertising Revenue                    $100,000
```

### Agency Commissions

**Gross vs. Net:** When the agency acts for the advertiser and keeps its commission, the station is generally entitled only to the net amount, so revenue is commonly reported **net**. Analyze who the customer is and what the station is entitled to.

**Example ($100,000 gross spot, 15% agency commission):**
```
Dr. Accounts Receivable                  $85,000
    Cr. Advertising Revenue                     $85,000
```

### Make-Good Obligations

When audience guarantees not met:
- **Future spots:** Deferred revenue until provided
- **Cash refunds:** Reduce revenue

---

## Sports Broadcasting Rights

### Multi-Year Agreements

**Recognition:** Over the period rights are held/events occur

**Example—3-year sports package:**
```
Total cost: $30,000,000
Events per year: 50, 50, 50

Per-event cost: $200,000

As events broadcast:
Dr. Sports Programming Expense          $200,000
    Cr. Sports Rights Asset                    $200,000
```

### Advance Payments

```
Dr. Prepaid Sports Rights              $10,000,000
    Cr. Cash                                  $10,000,000
```

---

## Impairment

### Program License Impairment

Test for impairment when indicators present:
- Program cancelled or delayed
- Ratings significantly below expectations
- Market conditions change

**Impairment test:** Compare carrying amount to fair value, at the film-group level if the program is predominantly monetized with other programs (ASU 2019-02)

**Journal Entry—Impairment:**
```
Dr. Impairment Loss—Program Rights      $100,000
    Cr. Program License Rights                 $100,000
```

### Indicators of Impairment

| Indicator | Consideration |
|-----------|---------------|
| Ratings decline | Lower than expected viewership |
| Advertiser pullout | Reduced revenue potential |
| Program changes | Cast departures, content issues |
| Competitive pressure | New competing programming |

---

## Digital and Streaming

### Modern Considerations

| Topic | Treatment |
|-------|-----------|
| **Streaming rights** | Similar to broadcast licenses |
| **Digital advertising** | Same principles, impression-based |
| **Content libraries** | Capitalize, amortize over useful life |
| **Original content** | Capitalize if criteria met |

### Multiple Platform Rights

When rights span multiple platforms:
- Allocate cost based on relative value
- Amortize each component separately

---

## Practical Example: Local TV Station

### Monthly Accounting

**Program costs:**
```
Dr. Program License Amortization        $200,000
    Cr. Program Rights                        $200,000
```

**Advertising revenue:**
```
Dr. Accounts Receivable                 $800,000
    Cr. Advertising Revenue                   $800,000
```

**Network compensation:**
```
Dr. Network Receivable                   $50,000
    Cr. Network Affiliation Revenue            $50,000
```

**Retransmission consent:**
```
Dr. Retransmission Receivable           $100,000
    Cr. Retransmission Revenue                $100,000
```

---

## Disclosure Requirements

### Required Disclosures

1. **Program rights** accounting policy
2. **Amortization** methods used
3. **Barter transactions** policy and amounts
4. **Contractual commitments** for programming

### Example Disclosure

> **Program Rights:** The Company records program rights when the license period begins and the programs are available for broadcast. Program costs are amortized based on the expected pattern of use, typically on a per-play or straight-line basis over the license period. Barter transactions are recorded at the estimated fair value of the programming, goods, or services received. For the year ended December 31, 20XX, barter revenue and expense were each approximately $X million.

---

## Private Company Considerations

### Applicability

- Smaller market broadcasters
- Radio stations
- Regional sports networks

### Practical Issues

1. Program cost tracking
2. Barter transaction documentation
3. Fair value determination for barter
4. Impairment assessment

---

## Common Audit Issues

1. **Asset recognition timing** — Programs not yet available
2. **Amortization method** — Inappropriate method selection
3. **Barter fair value** — Unsupported valuations
4. **Impairment** — Failure to test when indicators present
5. **Contract commitments** — Incomplete disclosure
6. **Revenue cutoff** — Advertising recognized prematurely
7. **License liability** — Present value not applied

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 920](https://asc.fasb.org/)
- [National Association of Broadcasters](https://www.nab.org/)
- [AICPA](https://www.aicpa.org/) — search for: Entertainment Industry Guide

---

## Navigation

← [Back to Industry (900s)](README.md) | [Main Guide](../../README.md)
