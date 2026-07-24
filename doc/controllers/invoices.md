# Invoices

```ts
const invoicesApi = new InvoicesApi(client);
```

## Class Name

`InvoicesApi`

## Methods

* [Submit Invoice](../../doc/controllers/invoices.md#submit-invoice)
* [Search Invoices](../../doc/controllers/invoices.md#search-invoices)
* [Get Invoice Status](../../doc/controllers/invoices.md#get-invoice-status)


# Submit Invoice

```ts
async submitInvoice(
  xTenantId: string,
  body: SubmitInvoiceRequest,
  apiVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SubmitInvoiceResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `string` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`SubmitInvoiceRequest`](../../doc/models/submit-invoice-request.md) | Body, Required | Cancellation token. |
| `apiVersion` | `string \| undefined` | Query, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**202**: Invoice accepted for asynchronous processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SubmitInvoiceResponse`](../../doc/models/submit-invoice-response.md).

## Example Usage

```ts
const xTenantId = 'X-Tenant-Id8';

const body: SubmitInvoiceRequest = {
};

try {
  const response = await invoicesApi.submitInvoice(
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
| 400 | The request body is missing required fields or contains invalid data. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |


# Search Invoices

```ts
async searchInvoices(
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

**200**: Paginated list of matching invoices.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SearchResponse`](../../doc/models/search-response.md).

## Example Usage

```ts
const xTenantId = 'X-Tenant-Id8';

const body: SearchRequest = {
};

try {
  const response = await invoicesApi.searchInvoices(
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


# Get Invoice Status

```ts
async getInvoiceStatus(
  invoiceNumber: string,
  xTenantId: string,
  apiVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<InvoiceStatusResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceNumber` | `string` | Template, Required | The factoring company's invoice number. |
| `xTenantId` | `string` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `apiVersion` | `string \| undefined` | Query, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**: Invoice status retrieved successfully.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`InvoiceStatusResponse`](../../doc/models/invoice-status-response.md).

## Example Usage

```ts
const invoiceNumber = 'invoiceNumber0';

const xTenantId = 'X-Tenant-Id8';

try {
  const response = await invoicesApi.getInvoiceStatus(
    invoiceNumber,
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
| 404 | No invoice exists with the specified invoice number. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |

