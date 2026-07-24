# Assignments

```ts
const assignmentsApi = new AssignmentsApi(client);
```

## Class Name

`AssignmentsApi`


# Assign or Unassign Factoring Company

```ts
async assignOrUnassignFactoringCompany(
  xTenantId: string,
  body: AssignmentRequest,
  apiVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssignmentResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTenantId` | `string` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`AssignmentRequest`](../../doc/models/assignment-request.md) | Body, Required | Cancellation token. |
| `apiVersion` | `string \| undefined` | Query, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**202**: Assignment accepted for processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssignmentResponse`](../../doc/models/assignment-response.md).

## Example Usage

```ts
const xTenantId = 'X-Tenant-Id8';

const body: AssignmentRequest = {
};

try {
  const response = await assignmentsApi.assignOrUnassignFactoringCompany(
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
| 400 | Missing required fields or invalid data. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |

