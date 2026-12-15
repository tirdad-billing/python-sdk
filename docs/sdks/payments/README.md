# Payments

## Overview

### Available Operations

* [list_payments](#list_payments) - List payments
* [create_payment](#create_payment) - Create payment
* [get_setup_intent](#get_setup_intent) - Get setup intent
* [cancel_setup_intent](#cancel_setup_intent) - Cancel setup intent
* [get_payment](#get_payment) - Get payment
* [update_payment](#update_payment) - Update payment
* [delete_payment](#delete_payment) - Delete payment
* [process_payment](#process_payment) - Process payment

## list_payments

Use when listing or searching payments (e.g. reconciliation UI or customer payment history). Returns a paginated list; supports filtering by customer, invoice, status.

### Example Usage

<!-- UsageSnippet language="python" operationID="listPayments" method="get" path="/payments" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.payments.list_payments()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `bank_transaction_id`                                                       | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | BankTransactionID keeps the payments a confirmed bank statement line wrote. |
| `currency`                                                                  | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `destination_id`                                                            | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `destination_ids`                                                           | List[*str*]                                                                 | :heavy_minus_sign:                                                          | N/A                                                                         |
| `destination_type`                                                          | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `end_time`                                                                  | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `expand`                                                                    | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `gateway_payment_id`                                                        | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `gateway_tracking_id`                                                       | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | For filtering by gateway tracking ID                                        |
| `limit`                                                                     | *Optional[int]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `offset`                                                                    | *Optional[int]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `order`                                                                     | [Optional[models.ListPaymentsOrder]](../../models/listpaymentsorder.md)     | :heavy_minus_sign:                                                          | N/A                                                                         |
| `payment_gateway`                                                           | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `payment_ids`                                                               | List[*str*]                                                                 | :heavy_minus_sign:                                                          | N/A                                                                         |
| `payment_method_type`                                                       | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `payment_status`                                                            | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `sort`                                                                      | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `start_time`                                                                | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `status`                                                                    | [Optional[models.ListPaymentsStatus]](../../models/listpaymentsstatus.md)   | :heavy_minus_sign:                                                          | N/A                                                                         |
| `updated_at_gte`                                                            | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | UpdatedAtGTE bounds updated_at, which every lifecycle change bumps.         |
| `retries`                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)            | :heavy_minus_sign:                                                          | Configuration to override the default retry behavior of the client.         |

### Response

**[models.ListPaymentsResponse](../../models/listpaymentsresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## create_payment

Use when recording a payment against an invoice (e.g. after receiving funds via a gateway or manual entry).

### Example Usage

<!-- UsageSnippet language="python" operationID="createPayment" method="post" path="/payments" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.payments.create_payment(currency="Uganda Shilling", destination_id="<id>", destination_type="CUSTOMER", payment_method_type="CREDITS", process_payment=True, save_card_and_make_default=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `currency`                                                                                   | *str*                                                                                        | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `destination_id`                                                                             | *str*                                                                                        | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `destination_type`                                                                           | [models.PaymentDestinationType](../../models/paymentdestinationtype.md)                      | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `payment_method_type`                                                                        | [models.PaymentMethodType](../../models/paymentmethodtype.md)                                | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `amount`                                                                                     | *Optional[str]*                                                                              | :heavy_minus_sign:                                                                           | Amount defaults to the invoice's amount remaining for invoice payments when zero or omitted. |
| `cancel_url`                                                                                 | *Optional[str]*                                                                              | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `gateway_options`                                                                            | [Optional[models.PaymentGatewayOptions]](../../models/paymentgatewayoptions.md)              | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `idempotency_key`                                                                            | *Optional[str]*                                                                              | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `metadata`                                                                                   | Dict[str, *str*]                                                                             | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `payment_gateway`                                                                            | [Optional[models.PaymentGatewayType]](../../models/paymentgatewaytype.md)                    | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `payment_method_id`                                                                          | *Optional[str]*                                                                              | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `process_payment`                                                                            | *Optional[bool]*                                                                             | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `save_card_and_make_default`                                                                 | *Optional[bool]*                                                                             | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `success_url`                                                                                | *Optional[str]*                                                                              | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `retries`                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                             | :heavy_minus_sign:                                                                           | Configuration to override the default retry behavior of the client.                          |

### Response

**[models.PaymentResponse](../../models/paymentresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_setup_intent

Returns the live state of the customer's latest setup link. Razorpay only.

### Example Usage

<!-- UsageSnippet language="python" operationID="getSetupIntent" method="get" path="/payments/customers/{id}/setup/intent" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.payments.get_setup_intent(id="<id>", provider="razorpay")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `id`                                                                    | *str*                                                                   | :heavy_check_mark:                                                      | Customer ID                                                             |
| `provider`                                                              | [models.GetSetupIntentProvider](../../models/getsetupintentprovider.md) | :heavy_check_mark:                                                      | Payment provider                                                        |
| `retries`                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)        | :heavy_minus_sign:                                                      | Configuration to override the default retry behavior of the client.     |

### Response

**[models.SetupIntentResponse](../../models/setupintentresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## cancel_setup_intent

Cancels the customer's latest setup link if it hasn't been completed. Razorpay only.

### Example Usage

<!-- UsageSnippet language="python" operationID="cancelSetupIntent" method="post" path="/payments/customers/{id}/setup/intent/cancel" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.payments.cancel_setup_intent(id="<id>", provider="razorpay")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `id`                                                                          | *str*                                                                         | :heavy_check_mark:                                                            | Customer ID                                                                   |
| `provider`                                                                    | [models.CancelSetupIntentProvider](../../models/cancelsetupintentprovider.md) | :heavy_check_mark:                                                            | Payment provider                                                              |
| `retries`                                                                     | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)              | :heavy_minus_sign:                                                            | Configuration to override the default retry behavior of the client.           |

### Response

**[models.SetupIntentResponse](../../models/setupintentresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_payment

Use when you need to load a single payment (e.g. for a receipt view or reconciliation).

### Example Usage

<!-- UsageSnippet language="python" operationID="getPayment" method="get" path="/payments/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.payments.get_payment(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Payment ID                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.PaymentResponse](../../models/paymentresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## update_payment

Use when updating payment status or metadata (e.g. after reconciliation or adding a reference).

### Example Usage

<!-- UsageSnippet language="python" operationID="updatePayment" method="put" path="/payments/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.payments.update_payment(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                          | Type                                                                                                                                                               | Required                                                                                                                                                           | Description                                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                                                                               | *str*                                                                                                                                                              | :heavy_check_mark:                                                                                                                                                 | Payment ID                                                                                                                                                         |
| `error_message`                                                                                                                                                    | *Optional[str]*                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `failed_at`                                                                                                                                                        | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                               | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `gateway_payment_id`                                                                                                                                               | *Optional[str]*                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `gateway_tracking_id`                                                                                                                                              | *Optional[str]*                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                 | GatewayTrackingID is the pre-payment handle at the gateway — link, hosted page,<br/>invoice or order — recorded at checkout creation so the payment can be reconciled. |
| `metadata`                                                                                                                                                         | Dict[str, *str*]                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `payment_gateway`                                                                                                                                                  | *Optional[str]*                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `payment_method_id`                                                                                                                                                | *Optional[str]*                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `payment_status`                                                                                                                                                   | *Optional[str]*                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `refunded_at`                                                                                                                                                      | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                               | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `succeeded_at`                                                                                                                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                               | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `voided_at`                                                                                                                                                        | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                               | :heavy_minus_sign:                                                                                                                                                 | N/A                                                                                                                                                                |
| `retries`                                                                                                                                                          | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                   | :heavy_minus_sign:                                                                                                                                                 | Configuration to override the default retry behavior of the client.                                                                                                |

### Response

**[models.PaymentResponse](../../models/paymentresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## delete_payment

Use when removing or voiding a payment record (e.g. correcting erroneous entries). Returns 200 with success message.

### Example Usage

<!-- UsageSnippet language="python" operationID="deletePayment" method="delete" path="/payments/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.payments.delete_payment(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Payment ID                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.SuccessResponse](../../models/successresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## process_payment

Use when you need to charge or process a payment (e.g. trigger the payment provider to capture funds). Returns updated payment with status.

### Example Usage

<!-- UsageSnippet language="python" operationID="processPayment" method="post" path="/payments/{id}/process" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.payments.process_payment(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Payment ID                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.PaymentResponse](../../models/paymentresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |