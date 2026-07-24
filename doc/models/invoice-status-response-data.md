
# Invoice Status Response Data

*This model accepts additional fields of type unknown.*

## Structure

`InvoiceStatusResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `completedAt` | `string \| null \| undefined` | Optional | - |
| `currency` | `string \| undefined` | Optional | - |
| `documents` | `number[] \| undefined` | Optional | - |
| `issues` | [`InvoiceIssue[] \| undefined`](../../doc/models/invoice-issue.md) | Optional | - |
| `invoiceNumber` | `string \| undefined` | Optional | - |
| `loadNumber` | `string \| undefined` | Optional | - |
| `receivedAt` | `string \| undefined` | Optional | - |
| `status` | `number \| undefined` | Optional | - |
| `totalChargeAmount` | `number \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { InvoiceStatusResponseData } from 'apimatic-tql-sdk';

const invoiceStatusResponseData: InvoiceStatusResponseData = {
  completedAt: '2016-03-13T12:52:32.123Z',
  currency: 'currency6',
  documents: [
    47,
    48,
    49
  ],
  issues: [
    {
      code: 'code6',
      createdAt: '2016-03-13T12:52:32.123Z',
      exceptionId: '0000139c-0000-0000-0000-000000000000',
      field: 'field2',
      message: 'message8',
    }
  ],
  invoiceNumber: 'invoiceNumber6',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

