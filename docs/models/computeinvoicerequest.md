# ComputeInvoiceRequest


## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `id`                                                                                    | *str*                                                                                   | :heavy_check_mark:                                                                      | Invoice ID                                                                              |
| `sync`                                                                                  | *Optional[bool]*                                                                        | :heavy_minus_sign:                                                                      | Compute within the request and return the invoice (default: false, runs asynchronously) |