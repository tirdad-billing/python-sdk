# Contracts

## Overview

### Available Operations

* [query_contract](#query_contract) - Query contracts
* [upload_contract](#upload_contract) - Upload contract
* [get_contract](#get_contract) - Get contract
* [activate_contract](#activate_contract) - Activate contract
* [complete_contract_draft](#complete_contract_draft) - Complete draft contract
* [get_contract_review](#get_contract_review) - Get contract review
* [save_contract_review_step](#save_contract_review_step) - Save contract review step

## query_contract

Use when searching revenue recognition contracts by customer, subscription or contract status. Returns a paginated list.

### Example Usage

<!-- UsageSnippet language="python" operationID="queryContract" method="post" path="/contracts/search" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.contracts.query_contract()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `contract_ids`                                                              | List[*str*]                                                                 | :heavy_minus_sign:                                                          | N/A                                                                         |
| `contract_statuses`                                                         | List[[models.ContractStatus](../../models/contractstatus.md)]               | :heavy_minus_sign:                                                          | N/A                                                                         |
| `customer_ids`                                                              | List[*str*]                                                                 | :heavy_minus_sign:                                                          | N/A                                                                         |
| `end_time`                                                                  | [date](https://docs.python.org/3/library/datetime.html#date-objects)        | :heavy_minus_sign:                                                          | N/A                                                                         |
| `ended_at_gte`                                                              | [date](https://docs.python.org/3/library/datetime.html#date-objects)        | :heavy_minus_sign:                                                          | N/A                                                                         |
| `expand`                                                                    | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `filters`                                                                   | List[[models.FilterCondition](../../models/filtercondition.md)]             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `limit`                                                                     | *Optional[int]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `offset`                                                                    | *Optional[int]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `order`                                                                     | [Optional[models.ContractFilterOrder]](../../models/contractfilterorder.md) | :heavy_minus_sign:                                                          | N/A                                                                         |
| `sort`                                                                      | List[[models.SortCondition](../../models/sortcondition.md)]                 | :heavy_minus_sign:                                                          | N/A                                                                         |
| `start_time`                                                                | [date](https://docs.python.org/3/library/datetime.html#date-objects)        | :heavy_minus_sign:                                                          | N/A                                                                         |
| `status`                                                                    | [Optional[models.Status]](../../models/status.md)                           | :heavy_minus_sign:                                                          | N/A                                                                         |
| `subscription_ids`                                                          | List[*str*]                                                                 | :heavy_minus_sign:                                                          | N/A                                                                         |
| `retries`                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)            | :heavy_minus_sign:                                                          | Configuration to override the default retry behavior of the client.         |

### Response

**[models.ListContractsResponse](../../models/listcontractsresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## upload_contract

Use when you have a signed contract file to read. Stores the file, creates a draft contract with extraction_status pending and queues AI extraction. Poll GET /contracts/{id} until extraction_status is completed or failed.

### Example Usage

<!-- UsageSnippet language="python" operationID="uploadContract" method="post" path="/contracts/upload" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.contracts.upload_contract(file={
        "file_name": "example.file",
        "content": open("example.file", "rb"),
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `file`                                                              | [models.UploadContractFile](../../models/uploadcontractfile.md)     | :heavy_check_mark:                                                  | Contract file (PDF, PNG or JPG, up to 20 MB)                        |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ContractResponse](../../models/contractresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500, 503                         | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_contract

Use when you need to load a single revenue recognition contract with the subscriptions it covers. Contracts are derived from subscriptions and are read-only.

### Example Usage

<!-- UsageSnippet language="python" operationID="getContract" method="get" path="/contracts/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.contracts.get_contract(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Contract ID                                                         |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ContractResponse](../../models/contractresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## activate_contract

Use when a completed draft contract starts. Activates the contract and its draft subscriptions from term_start, which must not be before the term start it was completed with. With revenue recognition on, its performance obligations follow asynchronously: active, or satisfied once their service has ended.

### Example Usage

<!-- UsageSnippet language="python" operationID="activateContract" method="post" path="/contracts/{id}/activate" -->
```python
from tirdad_sdk import Tirdad
from tirdad_sdk.utils import parse_datetime


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.contracts.activate_contract(id="<id>", term_start=parse_datetime("2024-06-18T06:24:00.908Z"))

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                            | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `id`                                                                 | *str*                                                                | :heavy_check_mark:                                                   | Contract ID                                                          |
| `term_start`                                                         | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_check_mark:                                                   | N/A                                                                  |
| `retries`                                                            | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)     | :heavy_minus_sign:                                                   | Configuration to override the default retry behavior of the client.  |

### Response

**[models.ContractResponse](../../models/contractresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## complete_contract_draft

Use after reviewing a draft contract. Creates its subscription from the charges, and the given performance obligations, as drafts. With activate true, then activates the contract and its subscription; if activation fails the contract stays a completed draft to activate again. With revenue recognition on, its performance obligations follow asynchronously: active, or satisfied once their service has ended.

### Example Usage

<!-- UsageSnippet language="python" operationID="completeContractDraft" method="post" path="/contracts/{id}/complete-draft" -->
```python
from tirdad_sdk import Tirdad
from tirdad_sdk.utils import parse_datetime


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.contracts.complete_contract_draft(id="<id>", charges=[
        {
            "billing_terms": [
                {
                    "kind": "once",
                    "value_type": "fixed",
                },
            ],
        },
    ], currency="Baht", term_end=parse_datetime("2024-06-25T03:04:12.725Z"), term_start=parse_datetime("2024-10-25T19:15:07.262Z"))

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                         | Type                                                                                                                              | Required                                                                                                                          | Description                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                              | *str*                                                                                                                             | :heavy_check_mark:                                                                                                                | Contract ID                                                                                                                       |
| `charges`                                                                                                                         | List[[models.CreateContractChargeRequest](../../models/createcontractchargerequest.md)]                                           | :heavy_check_mark:                                                                                                                | Charges set the subscription's frequency: the shortest charge billing period, monthly when there is none.                         |
| `currency`                                                                                                                        | *str*                                                                                                                             | :heavy_check_mark:                                                                                                                | N/A                                                                                                                               |
| `term_end`                                                                                                                        | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                              | :heavy_check_mark:                                                                                                                | N/A                                                                                                                               |
| `term_start`                                                                                                                      | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                              | :heavy_check_mark:                                                                                                                | N/A                                                                                                                               |
| `activate`                                                                                                                        | *Optional[bool]*                                                                                                                  | :heavy_minus_sign:                                                                                                                | N/A                                                                                                                               |
| `contract_value`                                                                                                                  | *Optional[str]*                                                                                                                   | :heavy_minus_sign:                                                                                                                | ContractValue is the agreed total; the performance obligations' allocations must add up to it. Omitted means 0.                   |
| `customer`                                                                                                                        | [Optional[models.CreateCustomerRequest]](../../models/createcustomerrequest.md)                                                   | :heavy_minus_sign:                                                                                                                | Request object for creating a new customer in the system                                                                          |
| `customer_id`                                                                                                                     | *Optional[str]*                                                                                                                   | :heavy_minus_sign:                                                                                                                | N/A                                                                                                                               |
| `payment_terms_days`                                                                                                              | *Optional[int]*                                                                                                                   | :heavy_minus_sign:                                                                                                                | PaymentTermsDays is the days after the issue date an invoice falls due; only with DAYS.                                           |
| `payment_terms_type`                                                                                                              | [Optional[models.PaymentTermsType]](../../models/paymenttermstype.md)                                                             | :heavy_minus_sign:                                                                                                                | DAYS (due payment_terms_days after the issue date), DUE_ON_RECEIPT, END_OF_MONTH or END_OF_NEXT_MONTH.                            |
| `performance_obligations`                                                                                                         | List[[models.CreatePOBRequest](../../models/createpobrequest.md)]                                                                 | :heavy_minus_sign:                                                                                                                | N/A                                                                                                                               |
| `plan_id`                                                                                                                         | *Optional[str]*                                                                                                                   | :heavy_minus_sign:                                                                                                                | PlanID defaults to a shared plan with no prices.                                                                                  |
| `products`                                                                                                                        | List[[models.CreateProductRequest](../../models/createproductrequest.md)]                                                         | :heavy_minus_sign:                                                                                                                | N/A                                                                                                                               |
| `timezone`                                                                                                                        | *Optional[str]*                                                                                                                   | :heavy_minus_sign:                                                                                                                | Timezone is the IANA timezone the contract, its customer and subscription bill in.<br/>Omit to use the customer's timezone, else UTC. |
| `retries`                                                                                                                         | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                  | :heavy_minus_sign:                                                                                                                | Configuration to override the default retry behavior of the client.                                                               |

### Response

**[models.ContractResponse](../../models/contractresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_contract_review

Use to load the reviewer's working copy of an uploaded contract's terms, with derived values and what is left to check. Before the first save it is the extraction.

### Example Usage

<!-- UsageSnippet language="python" operationID="getContractReview" method="get" path="/contracts/{id}/review" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.contracts.get_contract_review(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Contract ID                                                         |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ContractReviewResponse](../../models/contractreviewresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## save_contract_review_step

Use to save one review step (overview, customer, charges, promises or terms) of an uploaded contract: edited term values, confirmed terms, on the customer step the customer decision, on the charges step added and removed charges, and on the promises step the performance obligations.

### Example Usage

<!-- UsageSnippet language="python" operationID="saveContractReviewStep" method="put" path="/contracts/{id}/review/{step}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.contracts.save_contract_review_step(id="<id>", step="promises")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                           | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                | *str*                                                                                                               | :heavy_check_mark:                                                                                                  | Contract ID                                                                                                         |
| `step`                                                                                                              | [models.Step](../../models/step.md)                                                                                 | :heavy_check_mark:                                                                                                  | Review step                                                                                                         |
| `add_charges`                                                                                                       | List[[models.AddCharge](../../models/addcharge.md)]                                                                 | :heavy_minus_sign:                                                                                                  | AddCharges appends a blank charge of each kind after the existing ones; charges step only.                          |
| `confirmed`                                                                                                         | List[*str*]                                                                                                         | :heavy_minus_sign:                                                                                                  | Confirmed replaces the step's confirmed term paths; omit it to keep them.                                           |
| `customer`                                                                                                          | [Optional[models.ContractReviewCustomer]](../../models/contractreviewcustomer.md)                                   | :heavy_minus_sign:                                                                                                  | N/A                                                                                                                 |
| `products`                                                                                                          | Dict[str, [models.ContractReviewProduct](../../models/contractreviewproduct.md)]                                    | :heavy_minus_sign:                                                                                                  | Products replaces the product decisions by charge path, e.g. "charges[0]"; charges step only.<br/>Omit it to keep them. |
| `promises`                                                                                                          | List[[models.ContractReviewPromise](../../models/contractreviewpromise.md)]                                         | :heavy_minus_sign:                                                                                                  | Promises replaces the performance obligations; promises step only. Omit it to keep them.                            |
| `removed_charges`                                                                                                   | List[*str*]                                                                                                         | :heavy_minus_sign:                                                                                                  | RemovedCharges replaces the removed charge paths, e.g. "charges[1]"; charges step only. Omit it to keep them.       |
| `values`                                                                                                            | Dict[str, *str*]                                                                                                    | :heavy_minus_sign:                                                                                                  | Values sets terms of this step by path, e.g. "charges[0].amount": "184000". "" clears a term.                       |
| `retries`                                                                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                    | :heavy_minus_sign:                                                                                                  | Configuration to override the default retry behavior of the client.                                                 |

### Response

**[models.ContractReviewResponse](../../models/contractreviewresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |