# UpdateScheduledTaskRequest


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `destinations`                                                       | List[[models.ExportDestination](../models/exportdestination.md)]     | :heavy_minus_sign:                                                   | Nil keeps; empty uses Tirdad storage.                             |
| `email_config`                                                       | [Optional[models.ExportEmailConfig]](../models/exportemailconfig.md) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `enabled`                                                            | *Optional[bool]*                                                     | :heavy_minus_sign:                                                   | N/A                                                                  |
| `name`                                                               | *Optional[str]*                                                      | :heavy_minus_sign:                                                   | N/A                                                                  |
| `schedule`                                                           | [Optional[models.ExportSchedule]](../models/exportschedule.md)       | :heavy_minus_sign:                                                   | N/A                                                                  |