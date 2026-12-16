# Transactions

## Overview

### Available Operations

* [list_transactions](#list_transactions) - List transactions
* [list_statement_imports](#list_statement_imports) - List statement imports
* [commit_statement_import](#commit_statement_import) - Import a bank statement
* [preview_statement_import](#preview_statement_import) - Preview a bank statement
* [get_statement_import_progress](#get_statement_import_progress) - Get a statement import's progress
* [retry_statement_matching](#retry_statement_matching) - Retry matching for a statement's failed lines
* [get_bank_transaction](#get_bank_transaction) - Get a bank transaction
* [confirm_bank_transaction](#confirm_bank_transaction) - Confirm a bank transaction
* [ignore_bank_transaction](#ignore_bank_transaction) - Ignore a bank transaction
* [reopen_bank_transaction](#reopen_bank_transaction) - Reopen a bank transaction

## list_transactions

Use to list bank statement lines, newest money first. view picks a tab: needs_review is every pending line, matched is confirmed lines, excluded is ignored lines. q searches the payer, narration and amount; file_sha256 (repeated, from GET /transactions/imports) keeps only those files' lines. expand=summary adds tab counts and per-currency totals, never summed across currencies.

### Example Usage

<!-- UsageSnippet language="python" operationID="listTransactions" method="get" path="/transactions" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.transactions.list_transactions()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                         | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `classification`                                                                  | List[[models.Classification](../../models/classification.md)]                     | :heavy_minus_sign:                                                                | N/A                                                                               |
| `currency`                                                                        | *Optional[str]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `customer_id`                                                                     | *Optional[str]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `expand`                                                                          | *Optional[str]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `file_sha256`                                                                     | List[*str*]                                                                       | :heavy_minus_sign:                                                                | N/A                                                                               |
| `limit`                                                                           | *Optional[int]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `offset`                                                                          | *Optional[int]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `order`                                                                           | [Optional[models.ListTransactionsOrder]](../../models/listtransactionsorder.md)   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `q`                                                                               | *Optional[str]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `received_from`                                                                   | *Optional[str]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `received_to`                                                                     | *Optional[str]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `reconciliation_status`                                                           | [Optional[models.ReconciliationStatus]](../../models/reconciliationstatus.md)     | :heavy_minus_sign:                                                                | N/A                                                                               |
| `sort`                                                                            | *Optional[str]*                                                                   | :heavy_minus_sign:                                                                | N/A                                                                               |
| `status`                                                                          | [Optional[models.ListTransactionsStatus]](../../models/listtransactionsstatus.md) | :heavy_minus_sign:                                                                | N/A                                                                               |
| `view`                                                                            | [Optional[models.View]](../../models/view.md)                                     | :heavy_minus_sign:                                                                | N/A                                                                               |
| `retries`                                                                         | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                  | :heavy_minus_sign:                                                                | Configuration to override the default retry behavior of the client.               |

### Response

**[models.ListBankTransactionsResponse](../../models/listbanktransactionsresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## list_statement_imports

Use to list the statement files imported in this environment, newest first, with their lines, the lines still pending and their currencies. Filter GET /transactions by a file with file_sha256.

### Example Usage

<!-- UsageSnippet language="python" operationID="listStatementImports" method="get" path="/transactions/imports" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.transactions.list_statement_imports()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `limit`                                                             | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | Page size, default 50, at most 1000                                 |
| `offset`                                                            | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | Offset                                                              |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ListStatementImportsResponse](../../models/liststatementimportsresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## commit_statement_import

Use to import a statement after its preview: reads it again with the choices sent and writes its new credits as pending bank transactions, then suggests a customer and invoices for them in the background (poll GET /transactions/imports/{file_sha256}/progress). Rows already imported are skipped. Nothing reaches payments or invoices until a line is confirmed.

### Example Usage

<!-- UsageSnippet language="python" operationID="commitStatementImport" method="post" path="/transactions/imports/commit" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.transactions.commit_statement_import(file={
        "file_name": "example.file",
        "content": open("example.file", "rb"),
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `file`                                                                                               | [models.CommitStatementImportFile](../../models/commitstatementimportfile.md)                        | :heavy_check_mark:                                                                                   | Statement, CSV or .xlsx, up to 10 MB                                                                 |
| `mapping`                                                                                            | *Optional[str]*                                                                                      | :heavy_minus_sign:                                                                                   | Columns to set, as a JSON object of field to header name; fields not sent keep their detected column |
| `date_order`                                                                                         | *Optional[str]*                                                                                      | :heavy_minus_sign:                                                                                   | day_first or month_first                                                                             |
| `currency`                                                                                           | *Optional[str]*                                                                                      | :heavy_minus_sign:                                                                                   | Currency of the statement's amounts, when it does not say                                            |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[models.StatementImportResponse](../../models/statementimportresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## preview_statement_import

Use before importing, to show what importing a statement would do row by row. Reads CSV or .xlsx (the console converts other spreadsheets to .xlsx first), finds the header row, maps the columns and reads the bank account and currency. Rows already imported are marked already_imported. Nothing is stored: to change a choice, send the file again with it.

### Example Usage

<!-- UsageSnippet language="python" operationID="previewStatementImport" method="post" path="/transactions/imports/preview" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.transactions.preview_statement_import(file={
        "file_name": "example.file",
        "content": open("example.file", "rb"),
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `file`                                                                                               | [models.PreviewStatementImportFile](../../models/previewstatementimportfile.md)                      | :heavy_check_mark:                                                                                   | Statement, CSV or .xlsx, up to 10 MB                                                                 |
| `mapping`                                                                                            | *Optional[str]*                                                                                      | :heavy_minus_sign:                                                                                   | Columns to set, as a JSON object of field to header name; fields not sent keep their detected column |
| `date_order`                                                                                         | *Optional[str]*                                                                                      | :heavy_minus_sign:                                                                                   | day_first or month_first                                                                             |
| `currency`                                                                                           | *Optional[str]*                                                                                      | :heavy_minus_sign:                                                                                   | Currency of the statement's amounts, when it does not say                                            |
| `retries`                                                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                     | :heavy_minus_sign:                                                                                   | Configuration to override the default retry behavior of the client.                                  |

### Response

**[models.StatementImportResponse](../../models/statementimportresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_statement_import_progress

Use while an imported statement's lines are being classified, to drive a progress screen: total lines and how many are classified (lines a person already decided count as classified), with counts per classification.

### Example Usage

<!-- UsageSnippet language="python" operationID="getStatementImportProgress" method="get" path="/transactions/imports/{file_sha256}/progress" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.transactions.get_statement_import_progress(file_sha256="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `file_sha256`                                                       | *str*                                                               | :heavy_check_mark:                                                  | The file's file_sha256, from the import response                    |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.StatementImportProgressResponse](../../models/statementimportprogressresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 404                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## retry_statement_matching

Use when matching failed for some of an imported statement's lines (classification suggestion_failed), for example because the AI provider was out of credit or slow. Those lines go back to matching under the same 5-minute budget; poll the import's progress until classified equals total. Confirmed, ignored and person-edited lines are left alone. With all_pending, every pending line no person has handled (no customer or split chosen, not confirmed or ignored) goes back to matching, whatever matching made of it. A call with nothing to reset while some lines are still unclassified returns reset 0 and starts a run for them. When the run cannot be started the call fails with 503 and every reset line goes back to what it was, so it can be retried.

### Example Usage

<!-- UsageSnippet language="python" operationID="retryStatementMatching" method="post" path="/transactions/imports/{file_sha256}/retry" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.transactions.retry_statement_matching(file_sha256="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `file_sha256`                                                                             | *str*                                                                                     | :heavy_check_mark:                                                                        | The file's file_sha256, from the import response                                          |
| `all_pending`                                                                             | *Optional[bool]*                                                                          | :heavy_minus_sign:                                                                        | AllPending resets every pending line no person has handled, whatever matching made of it. |
| `retries`                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                          | :heavy_minus_sign:                                                                        | Configuration to override the default retry behavior of the client.                       |

### Response

**[models.RetryStatementMatchingResponse](../../models/retrystatementmatchingresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 403, 404                    | application/json                 |
| models.errors.ErrorResponse      | 503                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_bank_transaction

Use to show one bank statement line: the line as read, what matching suggests, and once confirmed the customer and the split.

### Example Usage

<!-- UsageSnippet language="python" operationID="getBankTransaction" method="get" path="/transactions/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.transactions.get_bank_transaction(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Bank transaction ID                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.BankTransactionResponse](../../models/banktransactionresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 404                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## confirm_bank_transaction

Use when a person settles which customer a pending line paid and how much goes to each invoice. Pays every invoice in lines through a succeeded offline payment, in one transaction; what the lines leave stays on the bank line as unapplied. Every invoice must be the customer's, finalized, in the line's currency and owe at least its amount. Confirming again with the same customer and lines returns the line; anything else on a confirmed or ignored line is a 409. Confirmed is final.

### Example Usage

<!-- UsageSnippet language="python" operationID="confirmBankTransaction" method="post" path="/transactions/{id}/confirm" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.transactions.confirm_bank_transaction(id="<id>", lines=[
        {
            "invoice_id": "<id>",
        },
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `id`                                                                    | *str*                                                                   | :heavy_check_mark:                                                      | Bank transaction ID                                                     |
| `lines`                                                                 | List[[models.BanktransactionLine](../../models/banktransactionline.md)] | :heavy_check_mark:                                                      | N/A                                                                     |
| `customer_id`                                                           | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | N/A                                                                     |
| `retries`                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)        | :heavy_minus_sign:                                                      | Configuration to override the default retry behavior of the client.     |

### Response

**[models.BankTransactionResponse](../../models/banktransactionresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 409                         | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## ignore_bank_transaction

Use for money that is not a customer payment (a processor payout, a refund, interest): sets a pending line aside with a reason. Ignoring an ignored line returns it; a confirmed line is a 409.

### Example Usage

<!-- UsageSnippet language="python" operationID="ignoreBankTransaction" method="post" path="/transactions/{id}/ignore" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.transactions.ignore_bank_transaction(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Bank transaction ID                                                 |
| `reason`                                                            | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.BankTransactionResponse](../../models/banktransactionresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 409                         | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## reopen_bank_transaction

Use to return an ignored line to pending, with a reason. Reopening a pending line returns it; a confirmed line is a 409.

### Example Usage

<!-- UsageSnippet language="python" operationID="reopenBankTransaction" method="post" path="/transactions/{id}/reopen" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.transactions.reopen_bank_transaction(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Bank transaction ID                                                 |
| `reason`                                                            | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.BankTransactionResponse](../../models/banktransactionresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 409                         | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |