# Checkout

## Overview

### Available Operations

* [create_checkout_session](#create_checkout_session) - Create checkout session
* [query_checkout_session](#query_checkout_session) - Query checkout sessions
* [get_checkout_session](#get_checkout_session) - Get checkout session
* [delete_checkout_session](#delete_checkout_session) - Delete checkout session
* [cancel_checkout_session](#cancel_checkout_session) - Cancel checkout session

## create_checkout_session

Create checkout session

### Example Usage

<!-- UsageSnippet language="python" operationID="createCheckoutSession" method="post" path="/checkout/sessions" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.checkout.create_checkout_session(action="pay_invoice", customer_external_id="<id>", payment_provider="razorpay")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `action`                                                                                        | [models.CheckoutAction](../../models/checkoutaction.md)                                         | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `customer_external_id`                                                                          | *str*                                                                                           | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `payment_provider`                                                                              | [models.CheckoutPaymentProvider](../../models/checkoutpaymentprovider.md)                       | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `cancel_url`                                                                                    | *Optional[str]*                                                                                 | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `configuration`                                                                                 | [Optional[models.CheckoutConfiguration]](../../models/checkoutconfiguration.md)                 | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `entity_creation_options`                                                                       | [Optional[models.EntityCreationOptions]](../../models/entitycreationoptions.md)                 | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `failure_url`                                                                                   | *Optional[str]*                                                                                 | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `idempotency_key`                                                                               | *Optional[str]*                                                                                 | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `metadata`                                                                                      | Dict[str, *str*]                                                                                | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `payment_provider_config`                                                                       | [Optional[models.CheckoutPaymentProviderConfig]](../../models/checkoutpaymentproviderconfig.md) | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `success_url`                                                                                   | *Optional[str]*                                                                                 | :heavy_minus_sign:                                                                              | N/A                                                                                             |
| `retries`                                                                                       | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                | :heavy_minus_sign:                                                                              | Configuration to override the default retry behavior of the client.                             |

### Response

**[models.CheckoutSessionResponse](../../models/checkoutsessionresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 409                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## query_checkout_session

Use when listing checkout sessions, e.g. a customer's sessions. Expand is not supported here; read one session with GET /checkout/sessions/{id}?expand=invoice,payment for its invoice, payment and attempts.

### Example Usage

<!-- UsageSnippet language="python" operationID="queryCheckoutSession" method="post" path="/checkout/sessions/search" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.checkout.query_checkout_session()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `actions`                                                                                   | List[[models.CheckoutAction](../../models/checkoutaction.md)]                               | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `checkout_invoice_ids`                                                                      | List[*str*]                                                                                 | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `checkout_payment_ids`                                                                      | List[*str*]                                                                                 | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `checkout_statuses`                                                                         | List[[models.CheckoutStatus](../../models/checkoutstatus.md)]                               | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `configuration`                                                                             | [Optional[models.CheckoutConfigurationFilter]](../../models/checkoutconfigurationfilter.md) | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `customer_ids`                                                                              | List[*str*]                                                                                 | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `expand`                                                                                    | *Optional[str]*                                                                             | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `expires_at_gt`                                                                             | *Optional[str]*                                                                             | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `expires_at_lt`                                                                             | *Optional[str]*                                                                             | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `limit`                                                                                     | *Optional[int]*                                                                             | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `offset`                                                                                    | *Optional[int]*                                                                             | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `order`                                                                                     | [Optional[models.CheckoutSessionFilterOrder]](../../models/checkoutsessionfilterorder.md)   | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `payment_providers`                                                                         | List[[models.CheckoutPaymentProvider](../../models/checkoutpaymentprovider.md)]             | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `sort`                                                                                      | *Optional[str]*                                                                             | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `status`                                                                                    | [Optional[models.Status]](../../models/status.md)                                           | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `retries`                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                            | :heavy_minus_sign:                                                                          | Configuration to override the default retry behavior of the client.                         |

### Response

**[models.ListCheckoutSessionsResponse](../../models/listcheckoutsessionsresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_checkout_session

Get checkout session

### Example Usage

<!-- UsageSnippet language="python" operationID="getCheckoutSession" method="get" path="/checkout/sessions/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.checkout.get_checkout_session(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Checkout session ID                                                 |
| `expand`                                                            | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Comma-separated fields to expand: invoice, payment                  |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.CheckoutSessionResponse](../../models/checkoutsessionresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## delete_checkout_session

Delete checkout session

### Example Usage

<!-- UsageSnippet language="python" operationID="deleteCheckoutSession" method="delete" path="/checkout/sessions/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    tirdad.checkout.delete_checkout_session(id="<id>")

    # Use the SDK ...

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Checkout session ID                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 404                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## cancel_checkout_session

Cancel checkout session

### Example Usage

<!-- UsageSnippet language="python" operationID="cancelCheckoutSession" method="post" path="/checkout/sessions/{id}/cancel" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.checkout.cancel_checkout_session(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Checkout session ID                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.CheckoutSessionResponse](../../models/checkoutsessionresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |