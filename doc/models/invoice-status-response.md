
# Invoice Status Response

## Structure

`InvoiceStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`InvoiceStatusResponseData \| null \| undefined`](../../doc/models/invoice-status-response-data.md) | Optional | - |
| `errors` | `string[] \| undefined` | Optional | - |
| `isSuccess` | `boolean \| undefined` | Optional | - |

## Example

```ts
import { InvoiceStatusResponse } from 'apimatic-tql-sdk';

const invoiceStatusResponse: InvoiceStatusResponse = {
  data: {
    completedAt: '2016-03-13T12:52:32.123Z',
    currency: 'currency0',
    documents: [
      125,
      126,
      127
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
    invoiceNumber: 'invoiceNumber0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  errors: [
    'errors3'
  ],
  isSuccess: false,
};
```

