# Rating

```ts
const ratingApi = new RatingApi(client);
```

## Class Name

`RatingApi`


# Rate Invoice

```ts
async rateInvoice(
  xTenantId: string,
  body: NavixRateRequest,
  apiVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<NavixRateResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `string` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`NavixRateRequest`](../../doc/models/navix-rate-request.md) | Body, Required | Cancellation token. |
| `apiVersion` | `string \| undefined` | Query, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**: The invoice was rated; the body contains the rated charges.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NavixRateResponse`](../../doc/models/navix-rate-response.md).

## Example Usage

```ts
const xTenantId = 'X-Tenant-Id8';

const body: NavixRateRequest = {
};

try {
  const response = await ratingApi.rateInvoice(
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
| 400 | The request body was missing, unparseable, or lacked the invoice/order identifiers. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |
| 401 | The `X-Tenant-Id` header is missing or empty. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |

