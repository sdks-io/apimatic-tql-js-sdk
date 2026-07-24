
# Assignment Response Data

*This model accepts additional fields of type unknown.*

## Structure

`AssignmentResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assignmentId` | `string \| undefined` | Optional | - |
| `carrier` | [`Carrier \| undefined`](../../doc/models/carrier.md) | Optional | - |
| `effectiveDate` | `string \| undefined` | Optional | - |
| `recordedAt` | `string \| undefined` | Optional | - |
| `status` | `number \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AssignmentResponseData } from 'apimatic-tql-sdk';

const assignmentResponseData: AssignmentResponseData = {
  assignmentId: '0000190e-0000-0000-0000-000000000000',
  carrier: {
    carrierName: 'carrierName0',
    dotNumber: 'dotNumber6',
    mcNumber: 'mcNumber0',
    scac: 'scac2',
  },
  effectiveDate: '2016-03-13T12:52:32.123Z',
  recordedAt: '2016-03-13T12:52:32.123Z',
  status: 248,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

