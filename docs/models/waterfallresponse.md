# WaterfallResponse


## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `currencies`                                                           | List[*str*]                                                            | :heavy_minus_sign:                                                     | every currency with entries, most entries first                        |
| `currency`                                                             | *Optional[str]*                                                        | :heavy_minus_sign:                                                     | the currency reported                                                  |
| `items`                                                                | List[[models.WaterfallRow](../models/waterfallrow.md)]                 | :heavy_minus_sign:                                                     | N/A                                                                    |
| `pagination`                                                           | [Optional[models.PaginationResponse]](../models/paginationresponse.md) | :heavy_minus_sign:                                                     | N/A                                                                    |
| `totals`                                                               | List[[models.WaterfallCell](../models/waterfallcell.md)]               | :heavy_minus_sign:                                                     | per period over all rows, never paged                                  |