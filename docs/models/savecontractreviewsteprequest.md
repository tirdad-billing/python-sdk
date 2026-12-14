# SaveContractReviewStepRequest


## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `id`                                                                       | *str*                                                                      | :heavy_check_mark:                                                         | Contract ID                                                                |
| `step`                                                                     | [models.Step](../models/step.md)                                           | :heavy_check_mark:                                                         | Review step                                                                |
| `body`                                                                     | [models.SaveContractReviewRequest](../models/savecontractreviewrequest.md) | :heavy_check_mark:                                                         | Step edits                                                                 |