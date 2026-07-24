# Freight Audit

```ts
const freightAuditApi = new FreightAuditApi(client);
```

## Class Name

`FreightAuditApi`


# Receive Navix Webhook

The catch-all {*path} route parameter allows Navix to target any sub-path
(e.g., /api/v1/FreightAudit/navix, /api/v1/FreightAudit/navix/invoices).
The path value is captured for logging but does not affect processing.

```ts
async receiveNavixWebhook(
  path: string,
  xTenantId: string,
  body: NavixWebhookRequest,
  apiVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `path` | `string` | Template, Required | Optional sub-path captured from the URL (for logging only). |
| `xTenantId` | `string` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`NavixWebhookRequest`](../../doc/models/navix-webhook-request.md) | Body, Required | Token to cancel the operation. |
| `apiVersion` | `string \| undefined` | Query, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**202**: The event was accepted and published for asynchronous processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const path = 'path6';

const xTenantId = 'X-Tenant-Id8';

const body: NavixWebhookRequest = {
};

try {
  const response = await freightAuditApi.receiveNavixWebhook(
    path,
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
| 400 | The request body could not be deserialized into a valid Navix webhook payload. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |
| 401 | The `X-Tenant-Id` header is missing or empty. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |

