# Loads

```ts
const loadsApi = new LoadsApi(client);
```

## Class Name

`LoadsApi`

## Methods

* [Search Loads](../../doc/controllers/loads.md#search-loads)
* [Get Load](../../doc/controllers/loads.md#get-load)


# Search Loads

```ts
async searchLoads(
  xTenantId: string,
  body: SearchRequest,
  apiVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SearchResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `string` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`SearchRequest`](../../doc/models/search-request.md) | Body, Required | Cancellation token. |
| `apiVersion` | `string \| undefined` | Query, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**: Paginated list of matching loads.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SearchResponse`](../../doc/models/search-response.md).

## Example Usage

```ts
const xTenantId = 'X-Tenant-Id8';

const body: SearchRequest = {
};

try {
  const response = await loadsApi.searchLoads(
    xTenantId,
    body
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof ProblemDetailsError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid filter criteria or pagination parameters. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |


# Get Load

```ts
async getLoad(
  loadNumber: string,
  xTenantId: string,
  apiVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<LoadResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loadNumber` | `string` | Template, Required | The TQL load number. |
| `xTenantId` | `string` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `apiVersion` | `string \| undefined` | Query, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**: Load found.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`LoadResponse`](../../doc/models/load-response.md).

## Example Usage

```ts
const loadNumber = 'loadNumber4';

const xTenantId = 'X-Tenant-Id8';

try {
  const response = await loadsApi.getLoad(
    loadNumber,
    xTenantId
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof ProblemDetailsError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | No load exists with the specified load number. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |

