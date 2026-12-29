---
title: "Polite email for missing close documents"
category: "Client communication"
free_sample: true
---

# Polite email for missing close documents

## Purpose

Ask for the remaining records in one short message without chasing items already received.

## Who uses it

Admin.

## Inputs required

Request log, upload list, client alias, period, agreed date and approved portal label.

Replace names with aliases. Remove SSNs, tax IDs, full account numbers and contact details. Use the firm's approved workspace.

## Prompt

```text
Draft a short email asking the client for only the records still missing from this month's close.
Client or file alias: [ALIAS]
Required records: Request log, upload list, client alias, period, agreed date and approved portal label.
Source data: [PASTE REDACTED RECORDS HERE]
Firm instructions or exceptions: [APPROVED NOTES OR NONE]

Subtract received items from the request. Draft a subject and a friendly message under 80 words. Name each missing period and the upload route. Ask for an ETA if needed. If complete, suppress the draft.
Use only the supplied facts. Flag missing evidence instead of guessing.
Return a draft for human review. Do not send, file, post or change records.
```

## Steps

1. Compare the portal activity log with the original request.
2. Remove identifiers, fill in the prompt and run it with the source records.
3. Have the admin check the result against the originals. Use the review points below.
4. Save the reviewed draft in the client thread or close the request.

## Sample input

All names and data are fictional. Client alias: Finch Hollow 03.

Mia, June close. Requested checking statement and card statement. Checking received. Due July 8 via Client Vault.

## Sample output

Subject: June card statement by July 8

Hi Mia, thanks for uploading the checking statement. Could you add the June card statement to Client Vault by July 8? If it will be ready later, please let me know when to expect it. Thanks!

## Human review points

Refresh the upload list and confirm the recipient has access to the correct folder.

## Risks and limits

An old request log can trigger a needless reminder.

This is not tax, legal or accounting advice. A qualified person must review the work before anything goes to a client or agency.

## Sources

- <https://quickbooks.intuit.com/learn-support/en-us/help-article/intuit-assist/request-information-transaction/L8ZXmgZYM_US_en_US>
- <https://quickbooks.intuit.com/learn-support/en-us/help-article/manage-client/month-end-reviews-finish-clients-open-tasks/L4GubaqKy_US_en_US>
