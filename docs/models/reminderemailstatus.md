# ReminderEmailStatus


## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `sent_at`                                                                | [date](https://docs.python.org/3/library/datetime.html#date-objects)     | :heavy_minus_sign:                                                       | N/A                                                                      |
| `status`                                                                 | [Optional[models.EmailDeliveryStatus]](../models/emaildeliverystatus.md) | :heavy_minus_sign:                                                       | N/A                                                                      |
| `status_reason`                                                          | *Optional[str]*                                                          | :heavy_minus_sign:                                                       | N/A                                                                      |
| `to`                                                                     | List[*str*]                                                              | :heavy_minus_sign:                                                       | N/A                                                                      |