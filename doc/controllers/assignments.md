# Assignments

Manage factoring company ↔ carrier assignments. A factoring company uses this endpoint to notify TQL that it has been assigned to (or unassigned from) a carrier, along with the effective date.

```ts
const assignmentsApi = new AssignmentsApi(client);
```

## Class Name

`AssignmentsApi`


# Upsert Assignment

Notify TQL that a factoring company has been assigned to — or unassigned from — a carrier. The request is idempotent; sending the same carrier + status combination again is a no-op.

The `effectiveDate` field indicates the date the assignment or un-assignment took effect (i.e., the "as of" date).

**Load event webhooks:** Assigning a carrier also serves as a subscription to load event webhooks for that carrier. Once a carrier is assigned, TQL will begin pushing webhook notifications (e.g., Load Created, Load Dispatched, Load Delivered) for loads where that carrier is the assigned carrier. Unassigning the carrier stops these notifications. The webhook endpoint URL is configured during partner onboarding.

```ts
async upsertAssignment(
  body: AssignmentRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssignmentResponse>>
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AssignmentRequest`](../../doc/models/assignment-request.md) | Body, Required | The carrier assignment payload including carrier identity, assignment status, and effective date. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### bearerAuth

`Factoring.Write`

## Response Type

**202**: Assignment accepted for processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssignmentResponse`](../../doc/models/assignment-response.md).

## Example Usage

```ts
const body: AssignmentRequest = {
  carrier: {
    mcNumber: 'MC-654321',
    carrierName: 'Swift Logistics LLC',
    dotNumber: '7654321',
    scac: 'SWFT',
  },
  status: AssignmentStatus.Assigned,
  effectiveDate: '2026-04-24',
};

try {
  const response = await assignmentsApi.upsertAssignment(body);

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
| 400 | Validation error — missing required fields or invalid data. | [`ProblemDetailsError`](../../doc/models/problem-details-error.md) |

