# Environments

## Overview

### Available Operations

* [get_environment_branding](#get_environment_branding) - Get an environment's logo and icon
* [upload_environment_branding_asset](#upload_environment_branding_asset) - Upload an environment logo or icon
* [remove_environment_branding_asset](#remove_environment_branding_asset) - Remove an environment logo or icon
* [clone_environment](#clone_environment) - Clone an environment

## get_environment_branding

Get the environment's logo and icon URLs; a URL is omitted when that asset is not uploaded.

### Example Usage

<!-- UsageSnippet language="python" operationID="getEnvironmentBranding" method="get" path="/environments/{id}/branding" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.environments.get_environment_branding(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | Environment ID                                                      |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.BrandingResponse](../../models/brandingresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 403, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## upload_environment_branding_asset

Upload the environment's logo or icon as a PNG or JPEG of at most 512 KB. An icon must be square and at least 128 x 128 px; a logo at least 128 px on each side; at most 4,000,000 pixels. Replaces the current asset.

### Example Usage

<!-- UsageSnippet language="python" operationID="uploadEnvironmentBrandingAsset" method="put" path="/environments/{id}/branding/{asset}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.environments.upload_environment_branding_asset(id="<id>", asset="logo", file={
        "file_name": "example.file",
        "content": open("example.file", "rb"),
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `id`                                                                                              | *str*                                                                                             | :heavy_check_mark:                                                                                | Environment ID                                                                                    |
| `asset`                                                                                           | [models.UploadEnvironmentBrandingAssetAsset](../../models/uploadenvironmentbrandingassetasset.md) | :heavy_check_mark:                                                                                | Asset                                                                                             |
| `file`                                                                                            | [models.UploadEnvironmentBrandingAssetFile](../../models/uploadenvironmentbrandingassetfile.md)   | :heavy_check_mark:                                                                                | PNG or JPEG image                                                                                 |
| `retries`                                                                                         | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                  | :heavy_minus_sign:                                                                                | Configuration to override the default retry behavior of the client.                               |

### Response

**[models.BrandingResponse](../../models/brandingresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 403, 404                    | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## remove_environment_branding_asset

Remove the environment's logo or icon. Image URLs handed out earlier keep working.

### Example Usage

<!-- UsageSnippet language="python" operationID="removeEnvironmentBrandingAsset" method="delete" path="/environments/{id}/branding/{asset}" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.environments.remove_environment_branding_asset(id="<id>", asset="icon")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `id`                                                                                              | *str*                                                                                             | :heavy_check_mark:                                                                                | Environment ID                                                                                    |
| `asset`                                                                                           | [models.RemoveEnvironmentBrandingAssetAsset](../../models/removeenvironmentbrandingassetasset.md) | :heavy_check_mark:                                                                                | Asset                                                                                             |
| `retries`                                                                                         | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                  | :heavy_minus_sign:                                                                                | Configuration to override the default retry behavior of the client.                               |

### Response

**[models.BrandingResponse](../../models/brandingresponse.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 403, 404                    | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |

## clone_environment

Clone all published features and plans from the source environment into a target environment. If target_environment_id is provided, entities are cloned into that existing environment. Otherwise a new environment is created from name and type first.

### Example Usage

<!-- UsageSnippet language="python" operationID="cloneEnvironment" method="post" path="/environments/{id}/clone" -->
```python
from tirdad_sdk import Tirdad


with Tirdad(
    api_key_auth="<YOUR_API_KEY_HERE>",
) as tirdad:

    res = tirdad.environments.clone_environment(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                              | Type                                                                                                                                                                   | Required                                                                                                                                                               | Description                                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                                                   | *str*                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                     | Source Environment ID                                                                                                                                                  |
| `name`                                                                                                                                                                 | *Optional[str]*                                                                                                                                                        | :heavy_minus_sign:                                                                                                                                                     | Name of the new environment (required when target_environment_id is not provided)                                                                                      |
| `target_environment_id`                                                                                                                                                | *Optional[str]*                                                                                                                                                        | :heavy_minus_sign:                                                                                                                                                     | TargetEnvironmentID is the ID of an existing environment to clone into (optional).<br/>When provided, Name and Type are ignored. When omitted, Name and Type are required. |
| `type`                                                                                                                                                                 | [Optional[models.EnvironmentType]](../../models/environmenttype.md)                                                                                                    | :heavy_minus_sign:                                                                                                                                                     | N/A                                                                                                                                                                    |
| `retries`                                                                                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                       | :heavy_minus_sign:                                                                                                                                                     | Configuration to override the default retry behavior of the client.                                                                                                    |

### Response

**[models.ModelsTemporalWorkflowResult](../../models/modelstemporalworkflowresult.md)**

### Errors

| Error Type                       | Status Code                      | Content Type                     |
| -------------------------------- | -------------------------------- | -------------------------------- |
| models.errors.ErrorResponse      | 400, 404                         | application/json                 |
| models.errors.ErrorResponse      | 500                              | application/json                 |
| models.errors.TirdadDefaultError | 4XX, 5XX                         | \*/\*                            |