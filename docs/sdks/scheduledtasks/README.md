# ScheduledTasks

## Overview

### Available Operations

* [list_scheduled_tasks](#list_scheduled_tasks) - List scheduled tasks
* [create_scheduled_task](#create_scheduled_task) - Create scheduled task
* [get_scheduled_task_capabilities](#get_scheduled_task_capabilities) - Get scheduled task capabilities
* [get_scheduled_task](#get_scheduled_task) - Get scheduled task
* [update_scheduled_task](#update_scheduled_task) - Update a scheduled task
* [delete_scheduled_task](#delete_scheduled_task) - Delete a scheduled task
* [trigger_scheduled_task_run](#trigger_scheduled_task_run) - Trigger force run

## list_scheduled_tasks

Use when listing or managing scheduled tasks in an admin UI. Returns all exports, including those without a connection; supports filtering and pagination.
report and analytics_view rows omit source_config when the caller lacks analytics read access.

### Example Usage

<!-- UsageSnippet language="python" operationID="listScheduledTasks" method="get" path="/tasks/scheduled" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.scheduled_tasks.list_scheduled_tasks()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `limit`                                                             | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | Limit                                                               |
| `offset`                                                            | *Optional[int]*                                                     | :heavy_minus_sign:                                                  | Offset                                                              |
| `connection_id`                                                     | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Filter by connection ID                                             |
| `entity_type`                                                       | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Filter by entity type                                               |
| `interval`                                                          | *Optional[str]*                                                     | :heavy_minus_sign:                                                  | Filter by interval                                                  |
| `enabled`                                                           | *Optional[bool]*                                                    | :heavy_minus_sign:                                                  | Filter by enabled status                                            |
| `origin`                                                            | [Optional[models.Origin]](../../models/origin.md)                   | :heavy_minus_sign:                                                  | Only exports created from this origin                               |
| `exclude_origin`                                                    | [Optional[models.ExcludeOrigin]](../../models/excludeorigin.md)     | :heavy_minus_sign:                                                  | Hide exports created from this origin                               |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ListScheduledTasksResponse](../../models/listscheduledtasksresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## create_scheduled_task

Use when setting up recurring data exports or other scheduled jobs. Ideal for report generation or syncing data on a schedule.
connection_id is optional. Without it the export is written to a Tirdad-managed bucket (managed_copy=true) and downloaded from the console; job_config may then only set export_metadata_fields and compression. job_config is required when connection_id is set.
interval is hourly, daily, weekly, monthly or manual; 15MIN, 30MIN and custom are retired and rejected; a pre-existing export may still report one. Clients should tolerate new values. schedule ({hour, minute, day_of_week 0 (Sunday) to 6 (Saturday), day_of_month 1-28, timezone}) is required for weekly and monthly, optional for hourly and daily, and not allowed for manual; timezone is an IANA name and is required inside schedule. Weekly schedules require day_of_week and monthly schedules require day_of_month; each is rejected for other intervals. A schedule time that daylight saving skips or repeats in its timezone (for example 02:30 or 01:30 America/Los_Angeles) is rejected for daily, weekly and monthly exports.
Window = the previous full period before the scheduled time, in the schedule's timezone; weekly = the previous full ISO week (Monday 00:00 to the following Monday 00:00) whatever day_of_week is, so a Sunday run covers the week that ended six days earlier; monthly = previous calendar month; manual = previous UTC day unless a window is given.
email_config recipients are allowed only for daily, weekly, monthly and manual exports; hourly rejects them.
entity_type report or analytics_view exports a predefined report or a saved view and requires source_config ({report_key, report_params} for report, {view_id} for analytics_view); source_config cannot be changed later. Clients should tolerate new entity_type values.
origin is console (default) or customers_page; customers_page requires customer_filter. customer_filter inside source_config limits the export to matching customers, needs origin customers_page, and is allowed for customers, wallet_ledger, invoice, credit_topups, credit_usage and usage_analytics exports and for reports with a customer dimension; entity_type customers requires it. Until customer filtered exports are enabled for the deployment, customer_filter and entity_type customers return 400.
An empty customer_filter exports published customers only; add a status filter to include archived ones. Supported customer_filter fields are filters, metadata, email, billing_entity_id and status; unknown fields and customer id lists are rejected, and limit, offset and sort are ignored.
A customers export is a snapshot of the customer list at run time and ignores the run window; it allows interval daily, weekly, monthly or manual.
run_now (manual exports only) starts a run right after creation, optionally over run_window; the response then carries run.workflow_id. If the run cannot start, the request fails and the export is deleted best-effort; if that delete fails, the error names the export id.
source_config is required for report and analytics_view exports and for customers exports; other entity types accept only customer_filter in it, and only when it is allowed for them. run_window needs both start_time and end_time.
Report sources allow interval daily, weekly, monthly or manual; schedule is required unless manual. The window is the period before the scheduled time's date in the schedule's timezone, as whole UTC days (a Dec 1 00:30 Asia/Kolkata monthly run covers November UTC), and a custom run window must be whole UTC days and its end is exclusive (Nov 1 to Nov 10 excludes Nov 10). A timeseries report grain (or the report's default grain) may not be coarser than the interval: week or month on daily and month on weekly are rejected. export_metadata_fields is not allowed. These exports also need analytics read access.

### Example Usage

<!-- UsageSnippet language="python" operationID="createScheduledTask" method="post" path="/tasks/scheduled" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.scheduled_tasks.create_scheduled_task(entity_type="usage_analytics", interval="weekly")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                 | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `entity_type`                                                             | [models.ScheduledTaskEntityType](../../models/scheduledtaskentitytype.md) | :heavy_check_mark:                                                        | N/A                                                                       |
| `interval`                                                                | [models.ScheduledTaskInterval](../../models/scheduledtaskinterval.md)     | :heavy_check_mark:                                                        | N/A                                                                       |
| `connection_id`                                                           | *Optional[str]*                                                           | :heavy_minus_sign:                                                        | N/A                                                                       |
| `destinations`                                                            | List[[models.ExportDestination](../../models/exportdestination.md)]       | :heavy_minus_sign:                                                        | Storage targets; excludes connection_id.                                  |
| `email_config`                                                            | [Optional[models.ExportEmailConfig]](../../models/exportemailconfig.md)   | :heavy_minus_sign:                                                        | N/A                                                                       |
| `enabled`                                                                 | *Optional[bool]*                                                          | :heavy_minus_sign:                                                        | N/A                                                                       |
| `job_config`                                                              | [Optional[models.S3JobConfig]](../../models/s3jobconfig.md)               | :heavy_minus_sign:                                                        | N/A                                                                       |
| `name`                                                                    | *Optional[str]*                                                           | :heavy_minus_sign:                                                        | N/A                                                                       |
| `origin`                                                                  | [Optional[models.ExportOrigin]](../../models/exportorigin.md)             | :heavy_minus_sign:                                                        | N/A                                                                       |
| `run_now`                                                                 | *Optional[bool]*                                                          | :heavy_minus_sign:                                                        | Manual exports only; starts a run right after creation.                   |
| `run_window`                                                              | [Optional[models.ExportRunWindow]](../../models/exportrunwindow.md)       | :heavy_minus_sign:                                                        | N/A                                                                       |
| `schedule`                                                                | [Optional[models.ExportSchedule]](../../models/exportschedule.md)         | :heavy_minus_sign:                                                        | N/A                                                                       |
| `source_config`                                                           | [Optional[models.ExportSourceConfig]](../../models/exportsourceconfig.md) | :heavy_minus_sign:                                                        | N/A                                                                       |
| `retries`                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)          | :heavy_minus_sign:                                                        | Configuration to override the default retry behavior of the client.       |

### Response

**[models.ScheduledTaskResponse](../../models/scheduledtaskresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400                              | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_scheduled_task_capabilities

Use when building the export form to learn whether email delivery is available and the recipient limit.

### Example Usage

<!-- UsageSnippet language="python" operationID="getScheduledTaskCapabilities" method="get" path="/tasks/scheduled/capabilities" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.scheduled_tasks.get_scheduled_task_capabilities()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ScheduledTaskCapabilitiesResponse](../../models/scheduledtaskcapabilitiesresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## get_scheduled_task

Use when you need to load a single scheduled task (e.g. to show details in a UI or check its configuration).
report and analytics_view exports need analytics read access; without it this returns 403.

### Example Usage

<!-- UsageSnippet language="python" operationID="getScheduledTask" method="get" path="/tasks/scheduled/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.scheduled_tasks.get_scheduled_task(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Scheduled Task ID                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ScheduledTaskResponse](../../models/scheduledtaskresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 403, 404                    | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## update_scheduled_task

Use when pausing, resuming, renaming, rescheduling or changing the email recipients of a scheduled task. Send at least one of enabled, name, schedule or email_config. Email recipients are rejected for hourly exports.
Changing schedule.timezone (an export without a schedule runs in UTC) is rejected once the export has a completed run; create a new export instead. A schedule time that daylight saving skips in its timezone is rejected for daily, weekly and monthly exports.

### Example Usage

<!-- UsageSnippet language="python" operationID="updateScheduledTask" method="put" path="/tasks/scheduled/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.scheduled_tasks.update_scheduled_task(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                               | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `id`                                                                    | *str*                                                                   | :heavy_check_mark:                                                      | Scheduled Task ID                                                       |
| `destinations`                                                          | List[[models.ExportDestination](../../models/exportdestination.md)]     | :heavy_minus_sign:                                                      | Nil keeps; empty uses Tirdad storage.                                |
| `email_config`                                                          | [Optional[models.ExportEmailConfig]](../../models/exportemailconfig.md) | :heavy_minus_sign:                                                      | N/A                                                                     |
| `enabled`                                                               | *Optional[bool]*                                                        | :heavy_minus_sign:                                                      | N/A                                                                     |
| `name`                                                                  | *Optional[str]*                                                         | :heavy_minus_sign:                                                      | N/A                                                                     |
| `schedule`                                                              | [Optional[models.ExportSchedule]](../../models/exportschedule.md)       | :heavy_minus_sign:                                                      | N/A                                                                     |
| `retries`                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)        | :heavy_minus_sign:                                                      | Configuration to override the default retry behavior of the client.     |

### Response

**[models.ScheduledTaskResponse](../../models/scheduledtaskresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## delete_scheduled_task

Use when removing a scheduled task from the active roster. Archives the task and removes it from the scheduler (soft delete).

### Example Usage

<!-- UsageSnippet language="python" operationID="deleteScheduledTask" method="delete" path="/tasks/scheduled/{id}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    tirdad.scheduled_tasks.delete_scheduled_task(id="<id>")

    # Use the SDK ...

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Scheduled Task ID                                                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## trigger_scheduled_task_run

Use when you need to run a scheduled export immediately (e.g. on-demand report or catch-up). Supports optional custom time range.
Without a requested time range, manual exports and exports with a schedule omit start_time and end_time from the response; other exports return the calculated range.
Returns 400 when the export is paused (enabled is false); turn it on first.
A custom window's end_time is exclusive: a window from Nov 1 to Nov 10 excludes Nov 10. A customers export is a snapshot of the customer list and ignores the window.

### Example Usage

<!-- UsageSnippet language="python" operationID="triggerScheduledTaskRun" method="post" path="/tasks/scheduled/{id}/run" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.scheduled_tasks.trigger_scheduled_task_run(id="<id>", customer_external_ids=[
        "<value 1>",
    ])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `id`                                                                          | *str*                                                                         | :heavy_check_mark:                                                            | Scheduled Task ID                                                             |
| `customer_external_ids`                                                       | List[*str*]                                                                   | :heavy_check_mark:                                                            | Limits a wallet_ledger export to these customers; empty means every customer. |
| `end_time`                                                                    | [date](https://docs.python.org/3/library/datetime.html#date-objects)          | :heavy_minus_sign:                                                            | N/A                                                                           |
| `start_time`                                                                  | [date](https://docs.python.org/3/library/datetime.html#date-objects)          | :heavy_minus_sign:                                                            | N/A                                                                           |
| `retries`                                                                     | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)              | :heavy_minus_sign:                                                            | Configuration to override the default retry behavior of the client.           |

### Response

**[models.TriggerForceRunResponse](../../models/triggerforcerunresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |