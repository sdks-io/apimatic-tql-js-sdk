
# Assignment Request

## Structure

`AssignmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier` | [`Carrier \| undefined`](../../doc/models/carrier.md) | Optional | - |
| `document` | [`UploadRequest \| null \| undefined`](../../doc/models/upload-request.md) | Optional | - |
| `effectiveDate` | `string \| undefined` | Optional | - |
| `status` | `number \| undefined` | Optional | - |

## Example

```ts
import { AssignmentRequest } from 'apimatic-tql-sdk';

const assignmentRequest: AssignmentRequest = {
  carrier: {
    carrierName: 'carrierName0',
    dotNumber: 'dotNumber6',
    mcNumber: 'mcNumber0',
    scac: 'scac2',
  },
  document: {
    content: 'content0',
    contentType: 'contentType2',
    documentType: 98,
    fileName: 'fileName0',
    invoiceNumber: 'invoiceNumber6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  effectiveDate: '2016-03-13T12:52:32.123Z',
  status: 246,
};
```

