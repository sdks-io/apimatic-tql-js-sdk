# Loads

Look up and search for TQL loads. Use these endpoints to verify that a load exists in TQL's system before submitting an invoice, or to retrieve basic load details such as carrier, status, and shipment dates.

```ts
const loadsApi = new LoadsApi(client);
```

## Class Name

`LoadsApi`

## Methods

* [Get Load](../../doc/controllers/loads.md#get-load)
* [Search Loads](../../doc/controllers/loads.md#search-loads)


# Get Load

Retrieve basic details for a TQL load by its load number. Use this to verify a load exists in TQL's system and to confirm carrier assignment, load status, and shipment dates before submitting an invoice.

```ts
async getLoad(
  loadNumber: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<LoadDetail>>
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loadNumber` | `string` | Template, Required | The TQL load number. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Load found.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`LoadDetail`](../../doc/models/load-detail.md).

## Example Usage

```ts
const loadNumber = 'LD-2026-00142';

try {
  const response = await loadsApi.getLoad(loadNumber);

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
| 404 | Load not found — no load exists with the specified load number. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |


# Search Loads

Search for TQL loads using optional filter criteria. Returns a paginated list of load summaries. Use this to find loads by carrier, date range, or status.

**Scoping:** Results are scoped to loads where the authenticated factoring company's assigned carriers are the carrier on the load.

**Filter logic:** Filters use **AND** across different fields and **OR** within array-valued fields.

```ts
async searchLoads(
  body: LoadSearchRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<LoadSearchResponse>>
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`LoadSearchRequest`](../../doc/models/load-search-request.md) | Body, Required | Search filters and pagination parameters. All filter fields are optional — omit a field to skip that filter. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Paginated list of matching loads.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`LoadSearchResponse`](../../doc/models/load-search-response.md).

## Example Usage

```ts
const body: LoadSearchRequest = {
  page: 1,
  pageSize: 25,
  loadNumbers: [
    'LD-2026-00142',
    'LD-2026-00143'
  ],
  proNumbers: [
    'PRO-20260401-001'
  ],
  bolNumbers: [
    'BOL-88421'
  ],
  statuses: [
    LoadStatus.InTransit,
    LoadStatus.Delivered
  ],
  carrierDotNumbers: [
    '7654321'
  ],
  carrierMcNumbers: [
    'MC-654321'
  ],
  shipDateAfter: '2026-04-01',
  shipDateBefore: '2026-04-30',
  deliveryDateAfter: '2026-04-01',
  deliveryDateBefore: '2026-04-30',
};

try {
  const response = await loadsApi.searchLoads(body);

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
| 400 | Validation error — invalid filter criteria or pagination parameters. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |

