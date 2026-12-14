# ListScheduledTasksRequest


## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `limit`                                                      | *Optional[int]*                                              | :heavy_minus_sign:                                           | Limit                                                        |
| `offset`                                                     | *Optional[int]*                                              | :heavy_minus_sign:                                           | Offset                                                       |
| `connection_id`                                              | *Optional[str]*                                              | :heavy_minus_sign:                                           | Filter by connection ID                                      |
| `entity_type`                                                | *Optional[str]*                                              | :heavy_minus_sign:                                           | Filter by entity type                                        |
| `interval`                                                   | *Optional[str]*                                              | :heavy_minus_sign:                                           | Filter by interval                                           |
| `enabled`                                                    | *Optional[bool]*                                             | :heavy_minus_sign:                                           | Filter by enabled status                                     |
| `origin`                                                     | [Optional[models.Origin]](../models/origin.md)               | :heavy_minus_sign:                                           | Only exports created from this origin                        |
| `exclude_origin`                                             | [Optional[models.ExcludeOrigin]](../models/excludeorigin.md) | :heavy_minus_sign:                                           | Hide exports created from this origin                        |