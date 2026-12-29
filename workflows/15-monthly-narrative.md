---
title: "Monthly client report narrative"
category: "Management reporting"
free_sample: true
---

# Monthly client report narrative

## Purpose

Explain what changed in monthly profit and what the owner should check next.

## Who uses it

Staff accountant.

## Inputs required

Two comparable monthly income statements, reporting basis, close status and verified operating notes.

Replace names with aliases. Remove SSNs, tax IDs, full account numbers and contact details. Use the firm's approved workspace.

## Prompt

```text
Explain to the business owner why net profit changed between last month's income statement and this month's.
Client or file alias: [ALIAS]
Required records: Two comparable monthly income statements, reporting basis, close status and verified operating notes.
Source data: [PASTE REDACTED RECORDS HERE]
Firm instructions or exceptions: [APPROVED NOTES OR NONE]

Write a client paragraph under 100 words. Calculate revenue growth and each net margin. Bridge the profit change using expense movements. Distinguish facts from questions. Do not infer cash flow.
Use only the supplied facts. Flag missing evidence instead of guessing.
Return a draft for human review. Do not send, file, post or change records.
```

## Steps

1. Run both income statements on the same basis with identical filters.
2. Remove identifiers, fill in the prompt and run it with the source records.
3. Have the staff accountant check the result against the originals. Use the review points below.
4. Place the approved paragraph beside the statements for final review.

## Sample input

All names and data are fictional. Client alias: Finch Hollow 15.

Closed accrual reports. May revenue $40,000, total expenses $32,000 including labor $18,000. June revenue $44,000, total expenses $37,400 including labor $23,400. No other income or taxes. No staffing notes.

## Sample output

June revenue rose 10% to $44,000. Profit fell from $8,000 to $6,600, bringing net margin down from 20% to 15%. Labor rose $5,400, more than the $4,000 increase in sales. Other expenses held at $14,000. Did hours or pay rates change in June?

## Human review points

Recalculate both margins and check payroll cutoff before attributing the change to staffing.

## Risks and limits

A timing difference can look like a lasting change in profitability.

This is not tax, legal or accounting advice. A qualified person must review the work before anything goes to a client or agency.

## Sources

- <https://quickbooks.intuit.com/r/financial-management/5-financial-kpis-gauge-business-health/>
- <https://quickbooks.intuit.com/learn-support/en-us/help-article/manage-client/month-end-reviews-finish-clients-open-tasks/L4GubaqKy_US_en_US>
