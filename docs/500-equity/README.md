# ASC 500-599: Equity

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> Accounting for stockholders' equity, stock compensation, and related transactions.

## Topic Overview

The 500 series covers accounting for equity instruments, stock-based compensation, and transactions affecting stockholders' equity.

| Topic | Title | Key Standards |
|-------|-------|---------------|
| [ASC 505](asc-505-equity.md) | **Equity** | Stock issuances, treasury stock, dividends |
| [ASC 718](asc-718-stock-compensation.md) | **Compensation—Stock Compensation** | Fair value of share-based payments |

---

## Key Standards

### ASC 718: Stock Compensation

📌 **Major Standard — Critical for entities issuing equity-based compensation**

See detailed guide: [ASC 718: Stock Compensation](asc-718-stock-compensation.md)

**Overview:**

ASC 718 requires entities to recognize compensation cost for share-based payment arrangements based on fair value at grant date.

**Scope:**
- Stock options
- Restricted stock/units
- Employee stock purchase plans (ESPPs)
- Performance shares
- Stock appreciation rights (SARs)
- Profits interests (clarified by ASU 2024-01)

**Key Principle:**
Recognize compensation cost equal to fair value of equity instruments granted, measured at grant date, over the requisite service period.

**Measurement:**

| Award Type | Measurement |
|------------|-------------|
| Equity-classified | Fair value at grant date (fixed) |
| Liability-classified | Fair value each reporting date (remeasured); nonpublic entities may elect intrinsic value |

**Fair Value Methods:**
- **Stock options** — Black-Scholes or binomial models
- **Restricted stock** — Stock price at grant date
- **Market-condition awards** — Monte Carlo simulation or similar. Performance conditions are not built into fair value; they affect whether cost is recognized

---

### ASC 505: Equity

See detailed guide: [ASC 505: Equity](asc-505-equity.md)

**Stock Issuances:**
- Record at fair value of consideration received
- Excess over par value → Additional Paid-In Capital (APIC)

**Treasury Stock:**

| Method | Balance Sheet Treatment |
|--------|------------------------|
| **Cost Method** | Debit treasury stock at cost; reduces total equity |
| **Par Value Method** | Reduces common stock and APIC |

**Dividends:**

| Type | Treatment |
|------|-----------|
| Cash dividends | Reduce retained earnings when declared |
| Stock dividends (small, <20-25%) | Transfer fair value from retained earnings |
| Stock dividends (large, ≥20-25%) | Transfer par value from retained earnings |
| Stock splits | No journal entry (adjust par value) |

---

## Recent Updates

All ASUs since 2022 are in the [ASU Effective Date Tracker](../asu-effective-dates.md).

FYBA = fiscal years beginning after.

| ASU | Topic | Public | Private | Summary |
|-----|-------|--------|---------|---------|
| [ASU 2026-01](https://storage.fasb.org/ASU%202026-01.pdf) | Paid-in-Kind Dividends on Equity-Classified Preferred Stock (505) | FYBA 12/15/2026 | Same | Initial measurement uses the PIK dividend rate stated in the preferred stock agreement; early adoption permitted |
| [ASU 2025-04](https://storage.fasb.org/ASU%202025-04.pdf) | Share-Based Consideration Payable to a Customer (718/606) | FYBA 12/15/2026 | Same | Clarifies vesting conditions, forfeitures, and the revenue constraint |
| [ASU 2024-01](https://storage.fasb.org/ASU%202024-01.pdf) | Profits Interest and Similar Awards (718) | FYBA 12/15/2024 | FYBA 12/15/2025 | Illustrative example on when these awards are in scope of ASC 718 |
| [ASU 2021-07](https://storage.fasb.org/ASU_2021-07.pdf) | Stock Compensation | N/A | FYBA 12/15/2021 | Nonpublic practical expedient for the **current share price** input of equity-classified awards |
| ASU 2018-07 | Stock Compensation to Nonemployees | FYBA 12/15/2018 | FYBA 12/15/2019 | Aligns employee and nonemployee accounting |

### ASU 2024-01: Profits Interest Awards

**What it does:** Adds an illustrative example showing how to apply the existing scope guidance in ASC 718-10-15-3 to profits interests and similar awards. It does not create a new test or measurement model.

**The scope question:** An award is in ASC 718 if the entity grants its shares or other equity instruments, or incurs a liability that is based at least in part on the price of its shares or that may require share settlement. An award that is in substance a cash bonus or profit-sharing arrangement is usually in ASC 710.

**Effective Date:** Annual periods beginning after December 15, 2024 (public business entities) or after December 15, 2025 (all other entities), including interim periods. For a calendar-year private company, that means 2026.

---

## Practical Examples

### Stock Option Grant

**Scenario:** Company grants 10,000 options to employees with fair value of $5 per option. Vesting period: 3 years.

**Total Compensation Cost:** $50,000

**Annual Journal Entry (Years 1-3):**
```
Dr. Compensation Expense          $16,667
    Cr. Additional Paid-In Capital        $16,667
```

### Restricted Stock Unit (RSU) Grant

**Scenario:** Company grants 1,000 RSUs to employee when stock price is $20. 4-year cliff vesting.

**Total Compensation Cost:** $20,000

**Annual Journal Entry (Years 1-4):**
```
Dr. Compensation Expense          $5,000
    Cr. Additional Paid-In Capital        $5,000
```

### Treasury Stock Purchase (Cost Method)

**Scenario:** Company repurchases 5,000 shares at $30 per share.

**Journal Entry:**
```
Dr. Treasury Stock               $150,000
    Cr. Cash                             $150,000
```

### Cash Dividend Declaration

**Scenario:** Company declares $0.50 per share dividend on 100,000 outstanding shares.

**At Declaration:**
```
Dr. Retained Earnings            $50,000
    Cr. Dividends Payable                $50,000
```

**At Payment:**
```
Dr. Dividends Payable            $50,000
    Cr. Cash                             $50,000
```

---

## Private Company Considerations

### PCC Alternatives

| Topic | Private Company Alternative |
|-------|---------------------------|
| **Share price input** | Can use a value from a reasonable application of a reasonable valuation method, such as a qualifying 409A valuation within 12 months (ASU 2021-07) |
| **Expected term** | Can use the midpoint expedient (ASC 718-10-30-20A) |
| **Nonemployee Awards** | Same accounting as employee awards |
| **Fair Value** | Can use calculated value (historical volatility of an appropriate **industry sector index**) only when it is not practicable to estimate the volatility of the company's own shares |

### Practical Expedient for Expected Term

Nonpublic entities may elect, as an entity-wide policy for qualifying awards (ASC 718-10-30-20A):
- **Service condition only, or performance condition that is probable:** midpoint of the requisite service period and the contractual term, that is, (Vesting period + Contractual term) ÷ 2
- **Performance condition that is not probable:** contractual term (if the service period is implied)

Source: [Deloitte Roadmap 4.13](https://dart.deloitte.com/USDART/home/codification/expenses/71x/asc718-10/roadmap-share-based-payments/chapter-4-measurement/4-13-practical-expedients-for-nonpublic)

---

## Stock Compensation: Step-by-Step Process

### 1. Determine Award Type
- Options, RSUs, performance shares, etc.

### 2. Identify Vesting Conditions

| Condition Type | Impact on Accounting |
|----------------|---------------------|
| **Service** | Recognize over service period |
| **Performance** | Recognize full cost over the service period if achievement is probable; zero if not. Do not multiply by the probability |
| **Market** | Always recognize (probability built into fair value) |

### 3. Measure Fair Value
- Grant date for equity awards
- Each reporting date for liability awards

### 4. Recognize Compensation Cost
- Straight-line over requisite service period (if no performance conditions)
- Graded vesting approach (if distinct vesting tranches)

### 5. Handle Forfeitures
- Estimate expected forfeitures at grant, OR
- Elect to recognize forfeitures as they occur

---

## Common Audit Issues

1. **Grant Date Determination** — Award terms not finalized
2. **Fair Value Inputs** — Inappropriate volatility or expected term assumptions
3. **Performance Conditions** — Not reassessing probability each period
4. **Modifications** — Failure to recognize incremental compensation cost
5. **Forfeiture Estimates** — Significant true-ups when actuals differ

---

## Disclosure Requirements

### ASC 718 Requires Disclosure Of:

1. **Method and assumptions** for fair value estimates
2. **Compensation cost** recognized during the period
3. **Unrecognized compensation cost** and weighted-average recognition period
4. **Award activity** (grants, exercises, forfeitures)
5. **Cash flows** from tax benefits and share repurchases

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 500 Topics](https://asc.fasb.org/)
- [FASB](https://www.fasb.org/) — search for: Stock Compensation Implementation Guidance
- [KPMG Financial Reporting View](https://frv.kpmg.us/) — search for: Share-based Payment
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Stock-based Compensation Guide
- [Deloitte Accounting Research Tool (DART)](https://dart.deloitte.com/USDART/home) — search for: Accounting for Share-Based Payment Awards

---

## Navigation

← [Previous: Liabilities (400s)](../400-liabilities/README.md) | [Back to Main Guide](../../README.md) | [Next: Revenue (600s) →](../600-revenue/README.md)
