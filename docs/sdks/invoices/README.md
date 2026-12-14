# Invoices

## Overview

### Available Operations

* [get_customer_invoice_summary](#get_customer_invoice_summary) - Get customer invoice summary
* [query_email](#query_email) - Search emails
* [create_invoice](#create_invoice) - Create one-off invoice
* [get_invoice_preview](#get_invoice_preview) - Get invoice preview
* [query_invoice](#query_invoice) - Query invoices
* [get_invoice](#get_invoice) - Get invoice
* [update_invoice](#update_invoice) - Update invoice
* [trigger_invoice_comms_webhook](#trigger_invoice_comms_webhook) - Trigger invoice communication webhook
* [compute_invoice](#compute_invoice) - Compute invoice
* [send_invoice_email](#send_invoice_email) - Email invoice to customer
* [list_invoice_emails](#list_invoice_emails) - List invoice emails
* [finalize_invoice](#finalize_invoice) - Finalize invoice
* [execute_invoice_modify](#execute_invoice_modify) - Execute invoice modification
* [update_invoice_payment_status](#update_invoice_payment_status) - Update invoice payment status
* [attempt_invoice_payment](#attempt_invoice_payment) - Attempt invoice payment
* [get_invoice_pdf](#get_invoice_pdf) - Get invoice PDF
* [recalculate_invoice](#recalculate_invoice) - Recalculate invoice (voided invoice)
* [recalculate_invoice_v2](#recalculate_invoice_v2) - Recalculate draft invoice (v2)
* [void_invoice](#void_invoice) - Void invoice

## get_customer_invoice_summary

Use when showing a customer's invoice overview (e.g. billing portal or balance summary). Includes totals and multi-currency breakdown.

### Example Usage

<!-- UsageSnippet language="python" operationID="getCustomerInvoiceSummary" method="get" path="/customers/{id}/invoices/summary" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.get_customer_invoice_summary(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Customer ID                                                         |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.CustomerMultiCurrencyInvoiceSummary](../../models/customermulticurrencyinvoicesummary.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## query_email

Use when reviewing emails sent to customers, for example every bounced email this month or every email to one customer. Filter by delivery status, trigger, customer, document and date. Newest first; paginated.

### Example Usage

<!-- UsageSnippet language="python" operationID="queryEmail" method="post" path="/emails/search" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.query_email()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `customer_ids`                                                              | List[*str*]                                                                 | :heavy_minus_sign:                                                          | N/A                                                                         |
| `delivery_statuses`                                                         | List[[models.EmailDeliveryStatus](../../models/emaildeliverystatus.md)]     | :heavy_minus_sign:                                                          | N/A                                                                         |
| `end_time`                                                                  | [date](https://docs.python.org/3/library/datetime.html#date-objects)        | :heavy_minus_sign:                                                          | N/A                                                                         |
| `entity_ids`                                                                | List[*str*]                                                                 | :heavy_minus_sign:                                                          | N/A                                                                         |
| `entity_type`                                                               | [Optional[models.SystemEntityType]](../../models/systementitytype.md)       | :heavy_minus_sign:                                                          | N/A                                                                         |
| `expand`                                                                    | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `limit`                                                                     | *Optional[int]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `offset`                                                                    | *Optional[int]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `order`                                                                     | [Optional[models.EmailLogFilterOrder]](../../models/emaillogfilterorder.md) | :heavy_minus_sign:                                                          | N/A                                                                         |
| `sort`                                                                      | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | N/A                                                                         |
| `start_time`                                                                | [date](https://docs.python.org/3/library/datetime.html#date-objects)        | :heavy_minus_sign:                                                          | N/A                                                                         |
| `status`                                                                    | [Optional[models.Status]](../../models/status.md)                           | :heavy_minus_sign:                                                          | N/A                                                                         |
| `triggers`                                                                  | List[[models.EmailTrigger](../../models/emailtrigger.md)]                   | :heavy_minus_sign:                                                          | N/A                                                                         |
| `retries`                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)            | :heavy_minus_sign:                                                          | Configuration to override the default retry behavior of the client.         |

### Response

**[models.ListEmailLogsResponse](../../models/listemaillogsresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## create_invoice

Use when creating a manual or one-off invoice (e.g. custom charge or non-recurring billing). Invoice is created in draft; finalize when ready.
Pass a `checkout` object to gate the invoice behind a hosted payment session: the invoice stays DRAFT with no invoice number, and the response carries `checkout_session.payment_action.url` for the customer to pay. It finalizes only when the payment webhook lands; if the session expires the invoice is voided and archived. Poll `GET /checkout/sessions/{id}` until `terminal` is true. One-off invoices only.

### Example Usage

<!-- UsageSnippet language="python" operationID="createInvoice" method="post" path="/invoices" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.create_invoice(amount_due="<value>", currency="Surinam Dollar", customer_id="<id>", subtotal="<value>", total="<value>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                                                                                                                                        | Type                                                                                                                                                                                                                                                                                             | Required                                                                                                                                                                                                                                                                                         | Description                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `amount_due`                                                                                                                                                                                                                                                                                     | *str*                                                                                                                                                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                                                                                               | amount_due is the total amount that needs to be paid for this invoice                                                                                                                                                                                                                            |
| `currency`                                                                                                                                                                                                                                                                                       | *str*                                                                                                                                                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                                                                                               | currency is the three-letter ISO currency code (e.g., USD, EUR) for the invoice                                                                                                                                                                                                                  |
| `customer_id`                                                                                                                                                                                                                                                                                    | *str*                                                                                                                                                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                                                                                               | customer_id is the unique identifier of the customer this invoice belongs to                                                                                                                                                                                                                     |
| `subtotal`                                                                                                                                                                                                                                                                                       | *str*                                                                                                                                                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                                                                                               | subtotal is the amount before taxes and discounts are applied                                                                                                                                                                                                                                    |
| `total`                                                                                                                                                                                                                                                                                          | *str*                                                                                                                                                                                                                                                                                            | :heavy_check_mark:                                                                                                                                                                                                                                                                               | total is the total amount of the invoice including taxes and discounts                                                                                                                                                                                                                           |
| `amount_paid`                                                                                                                                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | amount_paid is the amount that has been paid towards this invoice                                                                                                                                                                                                                                |
| `billing_period`                                                                                                                                                                                                                                                                                 | *Optional[str]*                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | billing_period is the period this invoice covers (e.g., "monthly", "yearly")                                                                                                                                                                                                                     |
| `billing_reason`                                                                                                                                                                                                                                                                                 | [Optional[models.InvoiceBillingReason]](../../models/invoicebillingreason.md)                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | N/A                                                                                                                                                                                                                                                                                              |
| `checkout`                                                                                                                                                                                                                                                                                       | [Optional[models.CheckoutParams]](../../models/checkoutparams.md)                                                                                                                                                                                                                                | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | N/A                                                                                                                                                                                                                                                                                              |
| `coupons`                                                                                                                                                                                                                                                                                        | List[*str*]                                                                                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | coupons                                                                                                                                                                                                                                                                                          |
| `description`                                                                                                                                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | description is an optional text description of the invoice                                                                                                                                                                                                                                       |
| `due_date`                                                                                                                                                                                                                                                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | due_date is the date by which payment is expected                                                                                                                                                                                                                                                |
| `force_sync_invoice`                                                                                                                                                                                                                                                                             | *Optional[bool]*                                                                                                                                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | force_sync_invoice, when true, attempts to synchronously sync this invoice to<br/>Moyasar (if enabled) before returning, instead of relying solely on the async<br/>Kafka + Temporal vendor-sync pipeline. Only honored by CreateOneOffInvoice.<br/>Best-effort: sync failures do not fail invoice creation. |
| `idempotency_key`                                                                                                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | idempotency_key is an optional key used to prevent duplicate invoice creation                                                                                                                                                                                                                    |
| `invoice_coupons`                                                                                                                                                                                                                                                                                | List[[models.InvoiceCoupon](../../models/invoicecoupon.md)]                                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | Invoice Coupons                                                                                                                                                                                                                                                                                  |
| `invoice_number`                                                                                                                                                                                                                                                                                 | *Optional[str]*                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | invoice_number is an optional human-readable identifier for the invoice                                                                                                                                                                                                                          |
| `invoice_pdf_url`                                                                                                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | invoice_pdf_url is the URL where customers can download the PDF version of this invoice                                                                                                                                                                                                          |
| `invoice_status`                                                                                                                                                                                                                                                                                 | [Optional[models.InvoiceStatus]](../../models/invoicestatus.md)                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | N/A                                                                                                                                                                                                                                                                                              |
| `invoice_type`                                                                                                                                                                                                                                                                                   | [Optional[models.InvoiceType]](../../models/invoicetype.md)                                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | N/A                                                                                                                                                                                                                                                                                              |
| `issue_date`                                                                                                                                                                                                                                                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | issue_date overrides the user-facing date of the invoice.<br/>Defaults to created_at if not provided.                                                                                                                                                                                            |
| `line_item_coupons`                                                                                                                                                                                                                                                                              | List[[models.InvoiceLineItemCoupon](../../models/invoicelineitemcoupon.md)]                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | Invoice Line Item Coupons                                                                                                                                                                                                                                                                        |
| `line_items`                                                                                                                                                                                                                                                                                     | List[[models.CreateInvoiceLineItemRequest](../../models/createinvoicelineitemrequest.md)]                                                                                                                                                                                                        | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | line_items contains the individual items that make up this invoice                                                                                                                                                                                                                               |
| `metadata`                                                                                                                                                                                                                                                                                       | Dict[str, *str*]                                                                                                                                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | N/A                                                                                                                                                                                                                                                                                              |
| `payment_status`                                                                                                                                                                                                                                                                                 | [Optional[models.PaymentStatus]](../../models/paymentstatus.md)                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | N/A                                                                                                                                                                                                                                                                                              |
| `period_end`                                                                                                                                                                                                                                                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | period_end is the end date of the billing period                                                                                                                                                                                                                                                 |
| `period_start`                                                                                                                                                                                                                                                                                   | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | period_start is the start date of the billing period                                                                                                                                                                                                                                             |
| `subscription_id`                                                                                                                                                                                                                                                                                | *Optional[str]*                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | subscription_id is the optional unique identifier of the subscription associated with this invoice                                                                                                                                                                                               |
| `tax_rate_overrides`                                                                                                                                                                                                                                                                             | List[[models.TaxRateOverride](../../models/taxrateoverride.md)]                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | tax_rate_overrides is the tax rate overrides to be applied to the invoice                                                                                                                                                                                                                        |
| `tax_rates`                                                                                                                                                                                                                                                                                      | List[*str*]                                                                                                                                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | tax_rates                                                                                                                                                                                                                                                                                        |
| `total_prepaid_applied`                                                                                                                                                                                                                                                                          | *Optional[str]*                                                                                                                                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | total_prepaid_applied is the total amount of prepaid applied to this invoice.                                                                                                                                                                                                                    |
| `retries`                                                                                                                                                                                                                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                                                                                                                                               | Configuration to override the default retry behavior of the client.                                                                                                                                                                                                                              |

### Response

**[models.InvoiceResponse](../../models/invoiceresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_invoice_preview

Use when showing a customer what they will be charged (e.g. preview before checkout or plan change). No invoice is created.

### Example Usage

<!-- UsageSnippet language="python" operationID="getInvoicePreview" method="post" path="/invoices/preview" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.get_invoice_preview(subscription_id="<id>", hide_zero_charges_line_items=False)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `subscription_id`                                                                   | *str*                                                                               | :heavy_check_mark:                                                                  | subscription_id is the unique identifier of the subscription to preview invoice for |
| `hide_zero_charges_line_items`                                                      | *Optional[bool]*                                                                    | :heavy_minus_sign:                                                                  | hide_zero_charges_line_items indicates whether to hide line items with zero cost    |
| `period_end`                                                                        | [date](https://docs.python.org/3/library/datetime.html#date-objects)                | :heavy_minus_sign:                                                                  | period_end is the optional end date of the period to preview                        |
| `period_start`                                                                      | [date](https://docs.python.org/3/library/datetime.html#date-objects)                | :heavy_minus_sign:                                                                  | period_start is the optional start date of the period to preview                    |
| `retries`                                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                    | :heavy_minus_sign:                                                                  | Configuration to override the default retry behavior of the client.                 |

### Response

**[models.InvoiceResponse](../../models/invoiceresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## query_invoice

Use when listing or searching invoices (e.g. admin view or customer history). Returns a paginated list; supports filtering by customer, status, date range.

### Example Usage

<!-- UsageSnippet language="python" operationID="queryInvoice" method="post" path="/invoices/search" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.query_invoice()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                        | Type                                                                                                                                                                             | Required                                                                                                                                                                         | Description                                                                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `amount_due_gt`                                                                                                                                                                  | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | amount_due_gt filters invoices with a total amount due greater than the specified value<br/>Useful for finding invoices above a certain threshold or identifying high-value invoices |
| `amount_remaining_gt`                                                                                                                                                            | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | amount_remaining_gt filters invoices with an outstanding balance greater than the specified value<br/>Useful for finding invoices that still have significant unpaid amounts     |
| `billing_entity_id`                                                                                                                                                              | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | billing_entity_id filters by the customer's billing entity                                                                                                                       |
| `billing_reason`                                                                                                                                                                 | [Optional[models.InvoiceBillingReason]](../../models/invoicebillingreason.md)                                                                                                    | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `currency`                                                                                                                                                                       | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | currency filters invoices by their currency (ISO 4217 code, e.g. "usd", "eur").<br/>Matches on the invoices.currency column exactly.                                             |
| `customer_id`                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | customer_id filters invoices for a specific customer using Tirdad's internal customer ID<br/>This is the ID returned by Tirdad when creating or retrieving customers       |
| `end_time`                                                                                                                                                                       | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                             | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `expand`                                                                                                                                                                         | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `external_customer_id`                                                                                                                                                           | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | external_customer_id filters invoices for a customer using your system's customer identifier<br/>This is the ID you provided when creating the customer in Tirdad             |
| `filters`                                                                                                                                                                        | List[[models.FilterCondition](../../models/filtercondition.md)]                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `finalized_at_gte`                                                                                                                                                               | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                             | :heavy_minus_sign:                                                                                                                                                               | finalized_at_gte filters invoices finalized at or after the given instant                                                                                                        |
| `invoice_ids`                                                                                                                                                                    | List[*str*]                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                               | invoice_ids restricts results to invoices with the specified IDs<br/>Use this to retrieve specific invoices when you know their exact identifiers                                |
| `invoice_status`                                                                                                                                                                 | List[[models.InvoiceStatus](../../models/invoicestatus.md)]                                                                                                                      | :heavy_minus_sign:                                                                                                                                                               | invoice_status filters by the current state of invoices in their lifecycle<br/>Multiple statuses can be specified to include invoices in any of the listed states                |
| `invoice_type`                                                                                                                                                                   | [Optional[models.InvoiceType]](../../models/invoicetype.md)                                                                                                                      | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `limit`                                                                                                                                                                          | *Optional[int]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `offset`                                                                                                                                                                         | *Optional[int]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `order`                                                                                                                                                                          | [Optional[models.InvoiceFilterOrder]](../../models/invoicefilterorder.md)                                                                                                        | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `payment_status`                                                                                                                                                                 | List[[models.PaymentStatus](../../models/paymentstatus.md)]                                                                                                                      | :heavy_minus_sign:                                                                                                                                                               | payment_status filters by the payment state of invoices<br/>Multiple statuses can be specified to include invoices with any of the listed payment states                         |
| `period_end_gt`                                                                                                                                                                  | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | period_end_gt filters invoices with period_end > value                                                                                                                           |
| `period_end_gte`                                                                                                                                                                 | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | period_end_gte filters invoices with period_end >= value                                                                                                                         |
| `period_end_lte`                                                                                                                                                                 | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | period_end_lte filters invoices with period_end <= value                                                                                                                         |
| `period_start_gte`                                                                                                                                                               | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | period_start_gte filters invoices with period_start >= value                                                                                                                     |
| `period_start_lt`                                                                                                                                                                | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | period_start_lt filters invoices with period_start < value                                                                                                                       |
| `period_start_lte`                                                                                                                                                               | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | period_start_lte filters invoices with period_start <= value                                                                                                                     |
| `skip_line_items`                                                                                                                                                                | *Optional[bool]*                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                               | SkipLineItems if true, will not include line items in the response.<br/>Pages that include line items are limited to MaxInvoiceListLimitWithLineItems invoices.                  |
| `sort`                                                                                                                                                                           | List[[models.SortCondition](../../models/sortcondition.md)]                                                                                                                      | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `start_time`                                                                                                                                                                     | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                             | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `status`                                                                                                                                                                         | [Optional[models.Status]](../../models/status.md)                                                                                                                                | :heavy_minus_sign:                                                                                                                                                               | N/A                                                                                                                                                                              |
| `subscription_customer_id`                                                                                                                                                       | List[*str*]                                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                               | subscription_customer_id filters invoices by the subscription owner's customer ID                                                                                                |
| `subscription_id`                                                                                                                                                                | *Optional[str]*                                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                               | subscription_id filters invoices generated for a specific subscription<br/>Only returns invoices that were created as part of the specified subscription's billing               |
| `updated_at_gte`                                                                                                                                                                 | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                             | :heavy_minus_sign:                                                                                                                                                               | updated_at_gte filters invoices updated at or after the given instant                                                                                                            |
| `voided_at_gte`                                                                                                                                                                  | [date](https://docs.python.org/3/library/datetime.html#date-objects)                                                                                                             | :heavy_minus_sign:                                                                                                                                                               | voided_at_gte filters invoices voided at or after the given instant                                                                                                              |
| `retries`                                                                                                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                 | :heavy_minus_sign:                                                                                                                                                               | Configuration to override the default retry behavior of the client.                                                                                                              |

### Response

**[models.ListInvoicesResponse](../../models/listinvoicesresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_invoice

Use when loading an invoice for display or editing (e.g. portal or reconciliation). Supports group_by for usage breakdown and force_runtime_recalculation.

### Example Usage

<!-- UsageSnippet language="python" operationID="getInvoice" method="get" path="/invoices/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.get_invoice(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                              | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                   | *str*                                                                                                                  | :heavy_check_mark:                                                                                                     | Invoice ID                                                                                                             |
| `expand_by_source`                                                                                                     | *Optional[bool]*                                                                                                       | :heavy_minus_sign:                                                                                                     | Include source-level price breakdown for usage line items (legacy)                                                     |
| `group_by`                                                                                                             | List[*str*]                                                                                                            | :heavy_minus_sign:                                                                                                     | Group usage breakdown by specified fields (e.g., source, feature_id, properties.org_id)                                |
| `expand`                                                                                                               | *Optional[str]*                                                                                                        | :heavy_minus_sign:                                                                                                     | Comma-separated related fields to include. Supports 'tax_applied.tax_rate' to attach rate details to each applied tax. |
| `retries`                                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                       | :heavy_minus_sign:                                                                                                     | Configuration to override the default retry behavior of the client.                                                    |

### Response

**[models.InvoiceResponse](../../models/invoiceresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 404                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## update_invoice

Use when updating invoice metadata or due date (e.g. PDF URL, net terms), or when recalculating this draft invoice's discount from its current standing coupon associations via apply_discount:true (idempotent, does not attach a new coupon). Allowed for invoices in draft or finalized status.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateInvoice" method="put" path="/invoices/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.update_invoice(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `id`                                                                                      | *str*                                                                                     | :heavy_check_mark:                                                                        | Invoice ID                                                                                |
| `apply_discount`                                                                          | *Optional[bool]*                                                                          | :heavy_minus_sign:                                                                        | When true, recalculates discount from existing coupon associations (draft invoices only). |
| `due_date`                                                                                | [date](https://docs.python.org/3/library/datetime.html#date-objects)                      | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `invoice_pdf_url`                                                                         | *Optional[str]*                                                                           | :heavy_minus_sign:                                                                        | invoice_pdf_url is the URL where customers can download the PDF version of this invoice   |
| `metadata`                                                                                | Dict[str, *str*]                                                                          | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `retries`                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                          | :heavy_minus_sign:                                                                        | Configuration to override the default retry behavior of the client.                       |

### Response

**[models.InvoiceResponse](../../models/invoiceresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## trigger_invoice_comms_webhook

Use when sending an invoice to the customer (e.g. trigger email or Slack). Payload includes full invoice details for your integration.

### Example Usage

<!-- UsageSnippet language="python" operationID="triggerInvoiceCommsWebhook" method="post" path="/invoices/{id}/comms/trigger" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.trigger_invoice_comms_webhook(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Invoice ID                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.SuccessResponse](../../models/successresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## compute_invoice

Use when a draft or skipped invoice needs its line items, discounts and totals brought up to date (e.g. after usage or subscription changes, before finalizing). Only draft or skipped invoices can be computed; any other status returns a validation error. Only subscription invoices are recomputed from current usage and prices: a one-off or credit invoice keeps its existing line items and amounts, and the compute still reports success. The invoice is not finalized and no payment is attempted. When a renewal invoice ends up skipped, the compute also tries to release the new period's held credit grants. This is best effort: if the release fails, the error is logged, the compute still succeeds and the grants can stay pending, so a successful compute does not confirm that they were applied.
By default the compute runs asynchronously: the response is 202 with workflow_id, run_id and message, and it confirms only that the workflow started, so fetch the invoice afterwards to see the result. Pass sync=true to compute within the request and get 200 with the invoice and a skipped flag.

### Example Usage

<!-- UsageSnippet language="python" operationID="computeInvoice" method="post" path="/invoices/{id}/compute" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.compute_invoice(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `id`                                                                                    | *str*                                                                                   | :heavy_check_mark:                                                                      | Invoice ID                                                                              |
| `sync`                                                                                  | *Optional[bool]*                                                                        | :heavy_minus_sign:                                                                      | Compute within the request and return the invoice (default: false, runs asynchronously) |
| `retries`                                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                        | :heavy_minus_sign:                                                                      | Configuration to override the default retry behavior of the client.                     |

### Response

**[models.ComputeInvoiceResponseResponse](../../models/computeinvoiceresponseresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## send_invoice_email

Use when you want Tirdad to email a finalized invoice to the customer, with a link to the hosted invoice and the PDF attached. Sends to the customer's email unless `to` is given. Returns the queued email; delivery happens in the background.

### Example Usage

<!-- UsageSnippet language="python" operationID="sendInvoiceEmail" method="post" path="/invoices/{id}/email" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.send_invoice_email(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Invoice ID                                                          |
| `cc`                                                                | List[*str*]                                                         | :heavy_minus_sign:                                                  | N/A                                                                 |
| `idempotency_key`                                                   | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `to`                                                                | List[*str*]                                                         | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.EmailLogResponse](../../models/emaillogresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## list_invoice_emails

Use when showing which emails were sent for an invoice and whether each was delivered. Newest first.

### Example Usage

<!-- UsageSnippet language="python" operationID="listInvoiceEmails" method="get" path="/invoices/{id}/emails" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.list_invoice_emails(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Invoice ID                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ListEmailLogsResponse](../../models/listemaillogsresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 404                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## finalize_invoice

Use when locking an invoice for payment (e.g. after review). Once finalized, line items are locked; invoice can be paid or voided.

### Example Usage

<!-- UsageSnippet language="python" operationID="finalizeInvoice" method="post" path="/invoices/{id}/finalize" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.finalize_invoice(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Invoice ID                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.SuccessResponse](../../models/successresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## execute_invoice_modify

Execute a modification on a draft or finalized invoice. Supports line item changes: add (bulk), update (one line item per call; the edit is versioned, so the line item id changes), and remove (bulk, soft delete). Totals are recalculated from the remaining line items; a manual edit marks the invoice as manually edited, which disables recompute. Modifying a FINALIZED invoice voids it and recreates it as a draft copy carrying all current data (description, billing period, due date, metadata, line items); the modification lands on the copy and the response returns the new draft — chain subsequent calls to the returned invoice id; a call that still targets the voided original is rejected with an error naming the replacement.

### Example Usage

<!-- UsageSnippet language="python" operationID="executeInvoiceModify" method="post" path="/invoices/{id}/modify/execute" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.execute_invoice_modify(id="<id>", type_="line_item")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `id`                                                                                        | *str*                                                                                       | :heavy_check_mark:                                                                          | Invoice ID                                                                                  |
| `type`                                                                                      | [models.InvoiceModifyType](../../models/invoicemodifytype.md)                               | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `line_item_params`                                                                          | [Optional[models.InvoiceModifyLineItemParams]](../../models/invoicemodifylineitemparams.md) | :heavy_minus_sign:                                                                          | N/A                                                                                         |
| `retries`                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                            | :heavy_minus_sign:                                                                          | Configuration to override the default retry behavior of the client.                         |

### Response

**[models.InvoiceModifyResponse](../../models/invoicemodifyresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## update_invoice_payment_status

Use when reconciling payment status from an external gateway or manual entry (e.g. mark paid after bank confirmation).

### Example Usage

<!-- UsageSnippet language="python" operationID="updateInvoicePaymentStatus" method="put" path="/invoices/{id}/payment" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.update_invoice_payment_status(id="<id>", payment_status="INITIATED")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Invoice ID                                                          |
| `payment_status`                                                    | [models.PaymentStatus](../../models/paymentstatus.md)               | :heavy_check_mark:                                                  | N/A                                                                 |
| `amount`                                                            | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | amount is the optional payment amount to record                     |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.InvoiceResponse](../../models/invoiceresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## attempt_invoice_payment

Use when paying an invoice with the customer's wallet balance (e.g. prepaid credits or balance applied at checkout).

### Example Usage

<!-- UsageSnippet language="python" operationID="attemptInvoicePayment" method="post" path="/invoices/{id}/payment/attempt" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.attempt_invoice_payment(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Invoice ID                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.SuccessResponse](../../models/successresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_invoice_pdf

Use when delivering an invoice PDF to the customer (e.g. email attachment or download). Use url=true for a presigned URL instead of binary. Use force_generate=true to regenerate and re-upload the PDF even if one already exists in S3.

### Example Usage

<!-- UsageSnippet language="python" operationID="getInvoicePdf" method="get" path="/invoices/{id}/pdf" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.get_invoice_pdf(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                             | Type                                                                                                                                                                  | Required                                                                                                                                                              | Description                                                                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                                                  | *str*                                                                                                                                                                 | :heavy_check_mark:                                                                                                                                                    | Invoice ID                                                                                                                                                            |
| `url`                                                                                                                                                                 | *Optional[bool]*                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                    | Return presigned URL from s3 instead of PDF                                                                                                                           |
| `force_generate`                                                                                                                                                      | *Optional[bool]*                                                                                                                                                      | :heavy_minus_sign:                                                                                                                                                    | Force regeneration of the PDF even if one already exists in S3 (default: false). Note: force_generate has no effect if invoice_pdf_url is already set on the invoice. |
| `retries`                                                                                                                                                             | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                      | :heavy_minus_sign:                                                                                                                                                    | Configuration to override the default retry behavior of the client.                                                                                                   |

### Response

**[httpx.Response](../../models/.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## recalculate_invoice

Starts an async workflow that creates a fresh replacement invoice for a voided SUBSCRIPTION invoice (same billing period). Returns workflow_id and run_id; poll workflow status or GET the new invoice via recalculated_invoice_id after completion.

### Example Usage

<!-- UsageSnippet language="python" operationID="recalculateInvoice" method="post" path="/invoices/{id}/recalculate" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.recalculate_invoice(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Invoice ID                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ModelsTemporalWorkflowResult](../../models/modelstemporalworkflowresult.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## recalculate_invoice_v2

Recalculates a draft SUBSCRIPTION invoice in-place (replaces line items, reapplies credits/coupons/taxes). Use when subscription or usage data changed before finalizing.

### Example Usage

<!-- UsageSnippet language="python" operationID="recalculateInvoiceV2" method="post" path="/invoices/{id}/recalculate-v2" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.recalculate_invoice_v2(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Invoice ID                                                          |
| `finalize`                                                          | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | Whether to finalize the invoice after recalculation (default: true) |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.InvoiceResponse](../../models/invoiceresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## void_invoice

Use when cancelling an invoice (e.g. order cancelled or duplicate). Only unpaid invoices can be voided.

### Example Usage

<!-- UsageSnippet language="python" operationID="voidInvoice" method="post" path="/invoices/{id}/void" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.invoices.void_invoice(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Invoice ID                                                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.SuccessResponse](../../models/successresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |