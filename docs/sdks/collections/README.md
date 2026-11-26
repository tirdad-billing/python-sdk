# Collections

## Overview

### Available Operations

* [get_collections_board](#get_collections_board) - Get collections board
* [get_collections_board_column](#get_collections_board_column) - Get a page of a collections board column
* [list_reminder_drafts](#list_reminder_drafts) - List reminder drafts
* [bulk_update_reminder_drafts](#bulk_update_reminder_drafts) - Update reminders in bulk
* [update_reminder_draft](#update_reminder_draft) - Update reminder
* [get_reminder_draft](#get_reminder_draft) - Get reminder draft

## get_collections_board

Use when you need every open invoice by where it stands: sent but not due, overdue (one card per invoice, split by reminder status), and paid in the last 7 days. Counts and per-currency totals cover whole columns and follow the q and currency filters; by default no cards are returned (limit 0): each column carries count and totals, and has_more is true when the column has cards to fetch with GET /collections/board/columns/{key}. With limit above 0 the first page of cards is returned too, and has_more says more cards follow. available_currencies lists the currencies of open invoices and of the invoices the Paid column can show, before q and currency apply.

### Example Usage

<!-- UsageSnippet language="python" operationID="getCollectionsBoard" method="get" path="/collections/board" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.collections.get_collections_board()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `limit`                                                                                                                                                                        | *Optional[int]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | Cards per column in this response (0-200, default 0 = counts and totals only)                                                                                                  |
| `from_`                                                                                                                                                                        | *Optional[str]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | Start of the date range, YYYY-MM-DD (UTC, inclusive): open columns by due date, Paid by paid date. Without from and to, open columns are unbounded and Paid is the last 7 days |
| `to`                                                                                                                                                                           | *Optional[str]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | End of the date range, YYYY-MM-DD (UTC, inclusive); at most 5 years after from                                                                                                 |
| `q`                                                                                                                                                                            | *Optional[str]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | Keep receivables whose customer name, customer email or invoice number contains this text (case-insensitive, max 100 characters)                                               |
| `currency`                                                                                                                                                                     | *Optional[str]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | Keep receivables in this currency (case-insensitive)                                                                                                                           |
| `retries`                                                                                                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                               | :heavy_minus_sign:                                                                                                                                                             | Configuration to override the default retry behavior of the client.                                                                                                            |

### Response

**[models.CollectionsBoardResponse](../../models/collectionsboardresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 403                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_collections_board_column

Use when you need the cards of one board column, one page at a time, after the board call. Pages are numbered from 1 and ordered stably (not due by due date, overdue and held by remaining balance, chasing by newest approval first, paid by newest payment first); send the as_of of the board response, and the same from and to, with every page so the overdue boundary, the date range and the 7-day window do not move while you scroll. A row that changes between page requests can repeat or be skipped, so reset pages when the board changes. Page times limit may not exceed 5000.

### Example Usage

<!-- UsageSnippet language="python" operationID="getCollectionsBoardColumn" method="get" path="/collections/board/columns/{key}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.collections.get_collections_board_column(key="<key>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `key`                                                                                                                                                                          | *str*                                                                                                                                                                          | :heavy_check_mark:                                                                                                                                                             | Column key: not_due, overdue, chasing, held or paid_this_week                                                                                                                  |
| `page`                                                                                                                                                                         | *Optional[int]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | Page number, from 1 (default 1)                                                                                                                                                |
| `as_of`                                                                                                                                                                        | *Optional[str]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | as_of (RFC3339) of the board response; within the last 24 hours and not in the future                                                                                          |
| `limit`                                                                                                                                                                        | *Optional[int]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | Cards per page (1-200, default 15)                                                                                                                                             |
| `from_`                                                                                                                                                                        | *Optional[str]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | Start of the date range, YYYY-MM-DD (UTC, inclusive): open columns by due date, Paid by paid date. Without from and to, open columns are unbounded and Paid is the last 7 days |
| `to`                                                                                                                                                                           | *Optional[str]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | End of the date range, YYYY-MM-DD (UTC, inclusive); at most 5 years after from                                                                                                 |
| `q`                                                                                                                                                                            | *Optional[str]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | Keep receivables whose customer name, customer email or invoice number contains this text (case-insensitive, max 100 characters)                                               |
| `currency`                                                                                                                                                                     | *Optional[str]*                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                             | Keep receivables in this currency (case-insensitive)                                                                                                                           |
| `retries`                                                                                                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                               | :heavy_minus_sign:                                                                                                                                                             | Configuration to override the default retry behavior of the client.                                                                                                            |

### Response

**[models.CollectionsColumnPageResponse](../../models/collectionscolumnpageresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 403, 404                    | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## list_reminder_drafts

Use when you need the payment reminder of each overdue invoice with its tone, text and status. A reminder nobody acted on is rendered when read and stored nowhere; only edits and decisions are stored. The id of a reminder is its invoice id. The list is paged and nothing is sent. Order: status=approved lists the newest approval first (ties by invoice id); every other list puts the largest remaining balance first (ties by invoice id). Approvals made after as_of are left out of the list and the summary. from and to narrow the list and the summary by due date (invoices without a due date are left out when either is given); The summary (counts per status, totals per currency) follows from, to, currency and q like the board, and ignores status and customer_id so the status tabs count every status; available_currencies lists the currencies of open invoices and of invoices paid in the last 7 days, regardless of filters.

### Example Usage

<!-- UsageSnippet language="python" operationID="listReminderDrafts" method="get" path="/collections/reminders" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.collections.list_reminder_drafts()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                     | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `status`                                                                                      | *Optional[str]*                                                                               | :heavy_minus_sign:                                                                            | pending, approved, held or skipped                                                            |
| `q`                                                                                           | *Optional[str]*                                                                               | :heavy_minus_sign:                                                                            | Match customer name, email or invoice number                                                  |
| `customer_id`                                                                                 | *Optional[str]*                                                                               | :heavy_minus_sign:                                                                            | Customer ID                                                                                   |
| `currency`                                                                                    | *Optional[str]*                                                                               | :heavy_minus_sign:                                                                            | Currency code                                                                                 |
| `limit`                                                                                       | *Optional[int]*                                                                               | :heavy_minus_sign:                                                                            | Page size (1-100, default 15)                                                                 |
| `page`                                                                                        | *Optional[int]*                                                                               | :heavy_minus_sign:                                                                            | Page number, from 1 (default 1); page times limit may not exceed 5000                         |
| `from_`                                                                                       | *Optional[str]*                                                                               | :heavy_minus_sign:                                                                            | Start of the due date range, YYYY-MM-DD (UTC, inclusive); applies to the list and the summary |
| `to`                                                                                          | *Optional[str]*                                                                               | :heavy_minus_sign:                                                                            | End of the due date range, YYYY-MM-DD (UTC, inclusive); at most 5 years after from            |
| `as_of`                                                                                       | *Optional[str]*                                                                               | :heavy_minus_sign:                                                                            | as_of (RFC3339) of an earlier response; within the last 24 hours and not in the future        |
| `retries`                                                                                     | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                              | :heavy_minus_sign:                                                                            | Configuration to override the default retry behavior of the client.                           |

### Response

**[models.ListRemindersResponse](../../models/listremindersresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 403                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## bulk_update_reminder_drafts

Use when you want to apply one status (and optionally tone) change to up to 200 invoices at once, with the same rules as updating one reminder. Subject and body are not allowed. All or nothing: if any invoice cannot take the change (unknown or not overdue, a change not legal for its status, someone changed it meanwhile, or, where emails are on, an approval for a customer without an email address), the request fails and no invoice changes. The error details name the invoice. Approving queues each email for the dispatcher.

### Example Usage

<!-- UsageSnippet language="python" operationID="bulkUpdateReminderDrafts" method="put" path="/collections/reminders/bulk-update" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.collections.bulk_update_reminder_drafts()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                                                            | Type                                                                                                                                                                                                                                 | Required                                                                                                                                                                                                                             | Description                                                                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `body`                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `expected_body`                                                                                                                                                                                                                      | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `expected_subject`                                                                                                                                                                                                                   | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | ExpectedSubject and ExpectedBody are the text the reviewer saw. On an approval, the request fails with a conflict<br/>when the text that would be approved now differs (the invoice changed since the preview). Optional, approval only. |
| `invoice_ids`                                                                                                                                                                                                                        | List[*str*]                                                                                                                                                                                                                          | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `status`                                                                                                                                                                                                                             | [Optional[models.ReminderStatus]](../../models/reminderstatus.md)                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `status_reason`                                                                                                                                                                                                                      | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `subject`                                                                                                                                                                                                                            | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `tone`                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `retries`                                                                                                                                                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                                                                   | Configuration to override the default retry behavior of the client.                                                                                                                                                                  |

### Response

**[models.BulkUpdateRemindersResponse](../../models/bulkupdateremindersresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 403, 404, 409               | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## update_reminder_draft

Use when you need to approve, hold, skip or reopen (status pending) a reminder, edit its tone, subject or body, or both at once. The request decides: status is pending, approved, held or skipped (omit it to keep the current one); status_reason is required for held and optional for skipped. A tone change rewrites subject and body from that tone's template, then a subject or body in the same request is applied on top. Allowed moves: pending to approved, held or skipped; held to pending, approved or skipped; approved or skipped to pending. Mail can only be edited while pending or held. Where emails are on for the environment, approving queues the email and fails with 400 when the customer has no email address (customer_email is empty and no contact person lists invoice_payment_reminder in email_types) or the tenant has no reply-to email; where emails are off, approving only records the decision.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateReminderDraft" method="put" path="/collections/reminders/update/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.collections.update_reminder_draft(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                                                            | Type                                                                                                                                                                                                                                 | Required                                                                                                                                                                                                                             | Description                                                                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                                                                                                                                                 | *str*                                                                                                                                                                                                                                | :heavy_check_mark:                                                                                                                                                                                                                   | Invoice ID                                                                                                                                                                                                                           |
| `body`                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `expected_body`                                                                                                                                                                                                                      | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `expected_subject`                                                                                                                                                                                                                   | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | ExpectedSubject and ExpectedBody are the text the reviewer saw. On an approval, the request fails with a conflict<br/>when the text that would be approved now differs (the invoice changed since the preview). Optional, approval only. |
| `status`                                                                                                                                                                                                                             | [Optional[models.ReminderStatus]](../../models/reminderstatus.md)                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `status_reason`                                                                                                                                                                                                                      | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `subject`                                                                                                                                                                                                                            | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `tone`                                                                                                                                                                                                                               | *Optional[str]*                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                   | N/A                                                                                                                                                                                                                                  |
| `retries`                                                                                                                                                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                                                                   | Configuration to override the default retry behavior of the client.                                                                                                                                                                  |

### Response

**[models.InvoiceReminderResponse](../../models/invoicereminderresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 403, 404, 409               | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_reminder_draft

Use when you need the reminder of one overdue invoice. The id is the invoice id; 404 when the invoice is not open and overdue.

### Example Usage

<!-- UsageSnippet language="python" operationID="getReminderDraft" method="get" path="/collections/reminders/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.collections.get_reminder_draft(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Invoice ID                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.InvoiceReminderResponse](../../models/invoicereminderresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 403, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |