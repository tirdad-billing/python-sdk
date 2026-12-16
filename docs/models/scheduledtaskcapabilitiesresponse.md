# ScheduledTaskCapabilitiesResponse


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `customer_filter`                                                            | *Optional[bool]*                                                             | :heavy_minus_sign:                                                           | CustomerFilter is true when customer_filter exports are enabled.             |
| `email`                                                                      | [Optional[models.ExportEmailCapability]](../models/exportemailcapability.md) | :heavy_minus_sign:                                                           | N/A                                                                          |
| `multi_destination`                                                          | *Optional[bool]*                                                             | :heavy_minus_sign:                                                           | MultiDestination enables several destinations.                               |