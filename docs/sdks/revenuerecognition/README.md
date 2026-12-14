# RevenueRecognition

## Overview

### Available Operations

* [recognize_revenue](#recognize_revenue) - Recognize revenue
* [get_revenue_recognition](#get_revenue_recognition) - Get revenue recognition run

## recognize_revenue

Use to recognize revenue now instead of waiting for the daily run, for one contract, one customer or the whole environment. Posts billing the hooks missed, then recomputes the non-finalized (preview and draft) recognition entries; finalized entries are never changed. Runs in the background; poll GET /revenue_recognition/recognize/{workflow_id}.

### Example Usage

<!-- UsageSnippet language="python" operationID="recognizeRevenue" method="post" path="/revenue_recognition/recognize" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.revenue_recognition.recognize_revenue()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `as_of`                                                             | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `contract_id`                                                       | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `customer_id`                                                       | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.RevenueRecognitionRunResponse](../../models/revenuerecognitionrunresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404, 409                    | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_revenue_recognition

Use to follow a run started from POST /revenue_recognition/recognize: queued, running, completed or failed.

### Example Usage

<!-- UsageSnippet language="python" operationID="getRevenueRecognition" method="get" path="/revenue_recognition/recognize/{workflow_id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.revenue_recognition.get_revenue_recognition(workflow_id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `workflow_id`                                                               | *str*                                                                       | :heavy_check_mark:                                                          | Workflow ID returned when the run started                                   |
| `run_id`                                                                    | *Optional[str]*                                                             | :heavy_minus_sign:                                                          | Run ID returned when the run started; omit for the workflow ID's latest run |
| `retries`                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)            | :heavy_minus_sign:                                                          | Configuration to override the default retry behavior of the client.         |

### Response

**[models.RevenueRecognitionRunResponse](../../models/revenuerecognitionrunresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 404                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |