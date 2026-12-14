# ListCustomerDeletionRequestsRequest


## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `states`                                                | List[*str*]                                             | :heavy_minus_sign:                                      | Filter by deletion state                                |
| `customer_ids`                                          | List[*str*]                                             | :heavy_minus_sign:                                      | Filter by customer IDs                                  |
| `subject_ref`                                           | *Optional[str]*                                         | :heavy_minus_sign:                                      | Filter by subject reference                             |
| `start_time`                                            | *Optional[str]*                                         | :heavy_minus_sign:                                      | Requested at or after (RFC3339)                         |
| `end_time`                                              | *Optional[str]*                                         | :heavy_minus_sign:                                      | Requested at or before (RFC3339)                        |
| `limit`                                                 | *Optional[int]*                                         | :heavy_minus_sign:                                      | Page size                                               |
| `offset`                                                | *Optional[int]*                                         | :heavy_minus_sign:                                      | Page offset                                             |
| `sort`                                                  | *Optional[str]*                                         | :heavy_minus_sign:                                      | Sort field: created_at, updated_at, requested_at, state |
| `order`                                                 | *Optional[str]*                                         | :heavy_minus_sign:                                      | Sort order: asc or desc                                 |