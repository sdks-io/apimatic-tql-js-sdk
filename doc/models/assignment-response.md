
# Assignment Response

## Structure

`AssignmentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`AssignmentResponseData \| null \| undefined`](../../doc/models/assignment-response-data.md) | Optional | - |
| `errors` | `string[] \| undefined` | Optional | - |
| `isSuccess` | `boolean \| undefined` | Optional | - |

## Example

```ts
import { AssignmentResponse } from 'apimatic-tql-sdk';

const assignmentResponse: AssignmentResponse = {
  data: {
    assignmentId: '00000754-0000-0000-0000-000000000000',
    carrier: {
      carrierName: 'carrierName0',
      dotNumber: 'dotNumber6',
      mcNumber: 'mcNumber0',
      scac: 'scac2',
    },
    effectiveDate: '2016-03-13T12:52:32.123Z',
    recordedAt: '2016-03-13T12:52:32.123Z',
    status: 78,
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  errors: [
    'errors1'
  ],
  isSuccess: false,
};
```

