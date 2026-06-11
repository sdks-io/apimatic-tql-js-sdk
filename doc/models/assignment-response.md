
# Assignment Response

Acknowledgement that the assignment was recorded.

*This model accepts additional fields of type unknown.*

## Structure

`AssignmentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assignmentId` | `string \| undefined` | Optional | System-generated unique identifier for this assignment record. |
| `carrier` | [`Carrier1 \| undefined`](../../doc/models/carrier-1.md) | Optional | Carrier that was assigned/unassigned. |
| `status` | [`AssignmentStatus \| undefined`](../../doc/models/assignment-status.md) | Optional | Whether the factoring company is assigned to or unassigned from the carrier. |
| `effectiveDate` | `string \| undefined` | Optional | The effective date that was recorded. |
| `recordedAt` | `string \| undefined` | Optional | UTC timestamp when TQL recorded this assignment. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "status": "Assigned",
  "effectiveDate": "2026-04-24",
  "assignmentId": "0000124e-0000-0000-0000-000000000000",
  "carrier": {
    "carrierName": "carrierName0",
    "mcNumber": "mcNumber0",
    "dotNumber": "dotNumber6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "recordedAt": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

