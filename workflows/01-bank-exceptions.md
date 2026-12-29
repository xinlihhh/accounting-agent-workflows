---
title: "Bank reconciliation exceptions at month-end"
category: "Bookkeeping and close"
free_sample: true
---

# Bank reconciliation exceptions at month-end

## Purpose

Find the items that keep the statement and the books from agreeing.

## Who uses it

Bookkeeper.

## Inputs required

Statement and register CSVs with dates, signed amounts, references and closing balances. Include prior open items and subsequent clearing dates.

Replace names with aliases. Remove SSNs, tax IDs, full account numbers and contact details. Use the firm's approved workspace.

## Prompt

```text
Compare the month-end bank statement with the check register. List the items the bookkeeper still needs to reconcile.
Client or file alias: [ALIAS]
Required records: Statement and register CSVs with dates, signed amounts, references and closing balances. Include prior open items and subsequent clearing dates.
Source data: [PASTE REDACTED RECORDS HERE]
Firm instructions or exceptions: [APPROVED NOTES OR NONE]

Match unique references and amounts first. List bank-only and book-only rows. Bridge each ending balance separately, show the residual and request evidence for each proposed adjustment. Never force a match.
Use only the supplied facts. Flag missing evidence instead of guessing.
Return a draft for human review. Do not send, file, post or change records.
```

## Steps

1. Export the full statement cycle and carry forward last month’s outstanding list.
2. Remove identifiers, fill in the prompt and run it with the source records.
3. Have the bookkeeper check the result against the originals. Use the review points below.
4. Leave unexplained items on the close checklist with their reference IDs.

## Sample input

All names and data are fictional. Client alias: Finch Hollow 01.

June 30 bank $10,400, books $10,780. All rows matched except bank fee F9 −$20 and book deposit D8 +$400. D8 cleared July 2. No prior open items.

## Sample output

Bank $10,400 + $400 in transit (D8, cleared July 2) = $10,800. Books $10,780 − $20 proposed fee (F9) = $10,760. Unexplained difference $40, bank higher. Check the opening reconciliation and F9 statement detail. Keep June open.

## Human review points

Trace deposits in transit to the next statement. Verify bank charges and compare opening balances with the prior reconciliation.

## Risks and limits

A deposit with the same amount may belong to another batch.

This is not tax, legal or accounting advice. A qualified person must review the work before anything goes to a client or agency.

## Sources

- <https://quickbooks.intuit.com/learn-support/en-us/help-article/statement-reconciliation/reconcile-account-quickbooks-online/L3XzsllsK_US_en_US>
- <https://www.irs.gov/publications/p583>
