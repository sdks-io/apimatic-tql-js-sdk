# Documents

```ts
const documentsApi = new DocumentsApi(client);
```

## Class Name

`DocumentsApi`

## Methods

* [Upload Document](../../doc/controllers/documents.md#upload-document)
* [Upload Document Base 64](../../doc/controllers/documents.md#upload-document-base-64)


# Upload Document

```ts
async uploadDocument(
  xTenantId: string,
  body: unknown,
  apiVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UploadResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `string` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | `unknown` | Body, Required | Cancellation token. |
| `apiVersion` | `string \| undefined` | Query, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UploadResponse`](../../doc/models/upload-response.md).

## Example Usage

```ts
const xTenantId = 'X-Tenant-Id8';

const body = { 'key1': 'val1', 'key2': 'val2' };

try {
  const response = await documentsApi.uploadDocument(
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
| 400 | Missing required fields or invalid document type. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |


# Upload Document Base 64

```ts
async uploadDocumentBase64(
  xTenantId: string,
  body: UploadRequest,
  apiVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UploadResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `string` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`UploadRequest`](../../doc/models/upload-request.md) | Body, Required | Cancellation token. |
| `apiVersion` | `string \| undefined` | Query, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UploadResponse`](../../doc/models/upload-response.md).

## Example Usage

```ts
const xTenantId = 'X-Tenant-Id8';

const body: UploadRequest = {
};

try {
  const response = await documentsApi.uploadDocumentBase64(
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
| 400 | Missing required fields or invalid document type. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |

