# ASC 230: Statement of Cash Flows

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

> The comprehensive standard for preparing and presenting the statement of cash flows.

## Overview

ASC 230 establishes standards for the statement of cash flows, one of the primary financial statements. The statement reports cash receipts and payments during a period, classified by operating, investing, and financing activities.

**Core Principle (paraphrased):**
> A statement of cash flows shall explain the change during the period in cash and cash equivalents, classifying cash flows by operating, investing, and financing activities.

---

## Scope

### Applies To:
- All entities presenting a full set of financial statements
- Both business entities and not-for-profit organizations

### Exemptions:
- Defined benefit pension plans (ASC 960)
- Certain investment companies (ASC 946)
- Certain other investment funds (such as common trust funds) meeting specific criteria

---

## Cash and Cash Equivalents

### Definition

**Cash:** Currency on hand, demand deposits, and other accounts with characteristics of demand deposits.

**Cash Equivalents:** Short-term, highly liquid investments that are:
- Readily convertible to known amounts of cash
- So near maturity that they present insignificant risk of value change
- Generally, original maturity **to the entity** of **three months or less** (a 10-year note bought three months before maturity qualifies; one bought three years ago does not become a cash equivalent when three months remain)

### Examples

| Cash Equivalents | NOT Cash Equivalents |
|------------------|----------------------|
| Treasury bills (≤3 months) | Treasury bills (>3 months) |
| Commercial paper (≤3 months) | Equity securities |
| Money market funds | Restricted cash (may require separate presentation) |
| Bank CDs (≤3 months) | CDs >3 months |

### Restricted Cash

**ASU 2016-18 Requirements:**
- Include restricted cash/cash equivalents with cash in the reconciliation
- Provide reconciliation if balance sheet presents restricted cash separately
- Disclose the nature of restrictions

**Proposed, not GAAP:** The FASB proposed changes to the cash equivalents guidance on August 18, 2026 ([exposure documents](https://fasb.org/archive/exposure-documents)). Apply current rules until a final ASU is issued.

---

## Classification of Cash Flows

### Operating Activities

**Definition:** Cash flows from the entity's principal revenue-producing activities and other activities not classified as investing or financing.

| Cash Inflows | Cash Outflows |
|--------------|---------------|
| Cash receipts from customers | Payments to suppliers |
| Cash receipts from interest/dividends | Payments to employees |
| Insurance proceeds (operating) | Payments for taxes |
| Lawsuit settlements (operating) | Payments for interest |
| Refunds from suppliers | Payments for insurance |

### Investing Activities

**Definition:** Cash flows from acquiring and disposing of long-term assets and other investments not included in cash equivalents.

| Cash Inflows | Cash Outflows |
|--------------|---------------|
| Sale of PP&E | Purchase of PP&E |
| Sale of investments | Purchase of investments |
| Collection of loans made | Loans made to others |
| Sale of business segment | Acquisition of businesses |
| Insurance proceeds (casualty loss on PP&E) | Capitalized software costs |

### Financing Activities

**Definition:** Cash flows from activities that result in changes in equity capital and borrowings.

| Cash Inflows | Cash Outflows |
|--------------|---------------|
| Issuance of stock | Repurchase of treasury stock |
| Proceeds from debt | Repayment of debt |
| Proceeds from credit facility | Debt issuance costs |
| | Dividends paid |
| | Finance lease payments (principal) |

---

## Methods of Presentation

### Direct Method (Preferred)

Reports major classes of gross cash receipts and payments.

**Format:**
```
Cash flows from operating activities:
  Cash received from customers                    $XXX
  Cash paid to suppliers                         (XXX)
  Cash paid to employees                         (XXX)
  Interest paid                                  (XXX)
  Income taxes paid                              (XXX)
  Net cash provided by operating activities      $XXX
```

**Advantage:** More informative—shows actual cash flows
**Disadvantage:** Requires detailed records of cash transactions

### Indirect Method (More Common)

Starts with net income and adjusts for non-cash items and changes in working capital.

**Format:**
```
Cash flows from operating activities:
  Net income                                     $XXX
  Adjustments to reconcile net income to cash:
    Depreciation and amortization                 XXX
    Gain on sale of equipment                    (XXX)
    Loss on impairment                            XXX
    Deferred income taxes                         XXX
    Changes in operating assets and liabilities:
      (Increase) decrease in accounts receivable (XXX)
      (Increase) decrease in inventory           (XXX)
      Increase (decrease) in accounts payable     XXX
      Increase (decrease) in accrued expenses     XXX
  Net cash provided by operating activities      $XXX
```

### Reconciliation Requirement

If using direct method, must also provide reconciliation of net income to operating cash flows (effectively showing indirect method as supplementary).

---

## Common Adjustments (Indirect Method)

### Add to Net Income

| Item | Reason |
|------|--------|
| Depreciation and amortization | Non-cash expense |
| Impairment losses | Non-cash expense |
| Losses on disposal of assets | Non-operating, or non-cash portion |
| Amortization of bond discount | Non-cash interest expense |
| Stock-based compensation | Non-cash expense |
| Deferred tax expense | Non-cash (timing difference) |
| Decrease in operating assets | Cash received exceeded revenue |
| Increase in operating liabilities | Cash paid less than expense |

### Subtract from Net Income

| Item | Reason |
|------|--------|
| Gains on disposal of assets | Non-operating, or non-cash portion |
| Amortization of bond premium | Reduces cash interest paid |
| Equity in earnings of investee (undistributed) | Non-cash income |
| Deferred tax benefit | Non-cash |
| Increase in operating assets | Cash collected less than revenue, or cash paid exceeded expense |
| Decrease in operating liabilities | Cash paid exceeded expense |

---

## Working Capital Changes

### General Rules

| Change | Effect on Cash |
|--------|----------------|
| **Asset increases** | Cash outflow (subtract) |
| **Asset decreases** | Cash inflow (add) |
| **Liability increases** | Cash inflow (add) |
| **Liability decreases** | Cash outflow (subtract) |

### Common Working Capital Items

| Item | Increase → | Decrease → |
|------|------------|------------|
| Accounts receivable | Subtract (collected less than earned) | Add (collected more than earned) |
| Inventory | Subtract (purchased more than sold) | Add (sold more than purchased) |
| Prepaid expenses | Subtract (paid more than expensed) | Add (expensed more than paid) |
| Accounts payable | Add (paid less than expense) | Subtract (paid more than expense) |
| Accrued liabilities | Add (expensed more than paid) | Subtract (paid more than expensed) |
| Deferred revenue | Add (collected more than earned) | Subtract (earned more than collected) |

---

## Special Topics

### Interest and Dividends

| Item | Classification |
|------|----------------|
| Interest received | Operating |
| Dividends received | Operating |
| Interest paid | Operating |
| Dividends paid | **Financing** |

**Note:** Interest paid must be operating under U.S. GAAP (unless capitalized as part of an asset's cost, which is investing). IFRS has allowed other classifications; IFRS 18 changes those choices for periods beginning on or after January 1, 2027.

### Income Taxes

- **All income taxes paid are operating**, even tax on a gain from an investing or financing transaction. (Allocating taxes to investing or financing is IFRS, not U.S. GAAP. See [Deloitte's comparison](https://dart.deloitte.com/USDART/home/codification/presentation/asc230-10/roadmap-statement-cash-flow/appendix-e-differences-between-us-gaap/appendix-e-differences-between-us-gaap).)
- Disclose income taxes paid. Under [ASU 2023-09](https://storage.fasb.org/ASU%202023-09.pdf), all entities split the annual amount (net of refunds) into federal, state, and foreign: annual periods beginning after December 15, 2024 (public business entities) or December 15, 2025 (all others)

### Non-Cash Investing and Financing

**Do not include in statement** but **disclose separately:**

| Example | Disclosure Required |
|---------|---------------------|
| Conversion of debt to equity | Yes |
| Acquisition via stock issuance | Yes |
| Right-of-use assets obtained in exchange for finance and operating lease liabilities | Yes |
| Exchange of non-cash assets | Yes |
| Dividends declared but not paid | Yes |

### Business Combinations

| Cash Flow | Classification |
|-----------|----------------|
| Cash paid for acquisition | Investing (net of cash acquired) |
| Acquisition-related costs | Operating |
| Contingent consideration paid soon after the acquisition (about three months or less) | Investing |
| Contingent consideration paid later | Financing (up to acquisition-date fair value), Operating (excess) |

### Debt

| Transaction | Classification |
|-------------|----------------|
| Proceeds from issuance | Financing |
| Principal payments | Financing |
| Debt issuance costs | Financing |
| Interest payments | Operating |
| Refinancing (net or gross) | Financing |

### Leases (ASC 842)

| Payment Type | Lessee Classification |
|--------------|----------------------|
| Operating lease—fixed payments | Operating |
| Finance lease—principal | Financing |
| Finance lease—interest | Operating |
| Short-term lease payments | Operating |

---

## Gross vs. Net Presentation

### General Rule

Present cash flows **gross** (not netted).

### Exceptions (May Net)

Certain items may be presented net only if **all** apply:
- Turnover is quick
- Amounts are large
- Maturities are short (original maturity of three months or less)

| May Present Net (if all conditions met) |
|-----------------|
| Investments other than cash equivalents |
| Loans receivable |
| Debt |

A revolver with a term longer than three months is generally shown gross (borrowings and repayments separately), unless amounts are due on demand.

---

## Practical Examples

### Example 1: Indirect Method Preparation

**Given Information:**
- Net income: $500,000
- Depreciation: $75,000
- Amortization of intangibles: $25,000
- Gain on sale of equipment: $10,000
- Increase in accounts receivable: $30,000
- Decrease in inventory: $15,000
- Increase in accounts payable: $20,000
- Decrease in accrued wages: $5,000

**Operating Cash Flow Calculation:**

| Item | Amount |
|------|-------:|
| Net income | $500,000 |
| Add: Depreciation | 75,000 |
| Add: Amortization | 25,000 |
| Less: Gain on sale of equipment | (10,000) |
| Less: Increase in accounts receivable | (30,000) |
| Add: Decrease in inventory | 15,000 |
| Add: Increase in accounts payable | 20,000 |
| Less: Decrease in accrued wages | (5,000) |
| **Net cash from operating activities** | **$590,000** |

---

### Example 2: Classification Scenarios

**Scenario A: Sale of Equipment**
- Sold equipment with book value of $50,000 for $65,000 cash

**Classification:**
- Cash received ($65,000): Investing activity
- Gain ($15,000): Remove from operating (indirect method)

**Indirect Method Adjustment:**
```
Net income includes: $15,000 gain
Less: Gain on sale: ($15,000)  ← Remove from operating
```

**Investing Activities:**
```
Proceeds from sale of equipment: $65,000
```

---

**Scenario B: Bond Issuance with Discount**
- Issued $1,000,000 bonds at 98 (received $980,000)
- Bond discount: $20,000

**Classification:**
```
Financing Activities:
  Proceeds from issuance of bonds: $980,000
```

**Note:** The discount is not a separate cash flow; it reduces proceeds.

---

**Scenario C: Convertible Debt Conversion**
- Bondholders converted $500,000 bonds to common stock
- No cash exchanged

**Classification:** Non-cash transaction

**Disclosure:**
> During the year, bondholders converted $500,000 of convertible bonds into 50,000 shares of common stock.

---

### Example 3: Complete Cash Flow Statement

**XYZ Company Statement of Cash Flows (Indirect Method)**
**For the Year Ended December 31, 20X2**

```
CASH FLOWS FROM OPERATING ACTIVITIES
  Net income                                           $   350,000
  Adjustments:
    Depreciation expense                                   125,000
    Amortization of intangible assets                       30,000
    Stock-based compensation expense                        45,000
    Deferred income tax expense                             15,000
    Loss on disposal of equipment                            5,000
  Changes in operating assets and liabilities:
    Accounts receivable                                    (50,000)
    Inventory                                              (25,000)
    Prepaid expenses                                         8,000
    Accounts payable                                        35,000
    Accrued expenses                                        12,000
    Income taxes payable                                   (10,000)
  Net cash provided by operating activities                540,000

CASH FLOWS FROM INVESTING ACTIVITIES
  Purchase of property and equipment                      (200,000)
  Proceeds from sale of equipment                           25,000
  Purchase of investments                                  (75,000)
  Net cash used in investing activities                   (250,000)

CASH FLOWS FROM FINANCING ACTIVITIES
  Proceeds from issuance of long-term debt                 300,000
  Principal payments on long-term debt                    (150,000)
  Proceeds from stock issuance                              50,000
  Repurchase of treasury stock                             (40,000)
  Dividends paid                                           (80,000)
  Net cash provided by financing activities                 80,000

NET INCREASE IN CASH AND CASH EQUIVALENTS                  370,000
Cash and cash equivalents, beginning of year               230,000
CASH AND CASH EQUIVALENTS, END OF YEAR                 $   600,000

SUPPLEMENTAL DISCLOSURES:
  Interest paid                                        $    45,000
  Income taxes paid                                    $   110,000

SUPPLEMENTAL NON-CASH ACTIVITIES:
  Equipment acquired through finance lease             $    75,000
```

---

## Free Cash Flow (Non-GAAP)

### Common Calculation

**Free Cash Flow = Operating Cash Flow − Capital Expenditures**

### Variations

| Measure | Calculation |
|---------|-------------|
| **FCF (basic)** | Operating CF − CapEx |
| **FCF to Firm** | Operating CF + Interest(1-t) − CapEx |
| **FCF to Equity** | Operating CF − CapEx − Debt payments + Debt proceeds |

**Note:** Free cash flow is a non-GAAP measure. Keep it out of the GAAP financial statements. SEC registrants that present it elsewhere must reconcile it to the closest GAAP measure (Regulation G and Regulation S-K Item 10(e)).

---

## Disclosure Requirements

### Required Disclosures

| Disclosure | Description |
|------------|-------------|
| **Accounting policy** | Definition of cash equivalents |
| **Interest paid** | Total cash paid for interest |
| **Taxes paid** | Cash paid for income taxes, split federal, state, and foreign once ASU 2023-09 applies |
| **Non-cash activities** | Investing and financing activities not involving cash |
| **Restricted cash** | Reconciliation to balance sheet amounts |

### Restricted Cash Reconciliation

If restricted cash presented separately on balance sheet:

```
Cash and cash equivalents                    $500,000
Restricted cash—current                        50,000
Restricted cash—noncurrent                    100,000
Total cash, cash equivalents, and
  restricted cash (per cash flow statement)  $650,000
```

---

## Common Implementation Issues

### 1. Classification Errors
- Interest paid classified as financing (should be operating)
- Dividends received classified as financing (should be operating)
- Acquisition costs classified as investing (should be operating)

### 2. Working Capital Adjustments
- Forgetting to adjust for non-cash items in working capital
- Double-counting items
- Missing reclassifications

### 3. Non-Cash Transactions
- Including non-cash items in the statement
- Missing required supplemental disclosures
- Incomplete disclosure of terms

### 4. Restricted Cash
- Not including in cash reconciliation
- Missing separate disclosure

### 5. Business Combinations
- Gross vs. net of cash acquired
- Classification of contingent consideration
- Treatment of acquisition costs

---

## Preparing Cash Flow Statement—Checklist

### Operating Activities (Indirect Method)

- [ ] Start with net income
- [ ] Add back depreciation and amortization
- [ ] Add back impairment losses
- [ ] Remove gains (add back losses) on disposals
- [ ] Adjust for deferred taxes
- [ ] Add stock-based compensation
- [ ] Analyze all working capital accounts
- [ ] Exclude non-cash working capital changes
- [ ] Verify that operating + investing + financing equals the change in cash

### Investing Activities

- [ ] PP&E purchases (check for non-cash)
- [ ] PP&E sales (remove gain/loss from operating)
- [ ] Investment purchases and sales
- [ ] Loans made and collected
- [ ] Acquisitions (net of cash acquired)
- [ ] Capitalized costs

### Financing Activities

- [ ] Debt proceeds and payments
- [ ] Stock issuances and repurchases
- [ ] Dividend payments
- [ ] Debt issuance costs
- [ ] Finance lease payments (principal only)

### Supplemental Disclosures

- [ ] Interest paid
- [ ] Taxes paid (federal, state, foreign)
- [ ] Non-cash investing and financing activities
- [ ] Restricted cash reconciliation

---

## External Resources

> Most links below open a publisher's home page, not a specific document. Search there for the topic named. Some content needs a free or paid login.

- [FASB ASC 230](https://asc.fasb.org/)
- [KPMG Financial Reporting View](https://frv.kpmg.us/) — search for: Statement of Cash Flows
- [PwC Viewpoint](https://viewpoint.pwc.com/) — search for: Financial Statement Presentation
- [Deloitte Accounting Research Tool (DART)](https://dart.deloitte.com/USDART/home) — search for: Statement of Cash Flows
- [EY](https://www.ey.com/) — search for: Statement of Cash Flows

---

## Navigation

← [Back to Presentation (200s)](README.md) | [Back to Main Guide](../../README.md)
