
# Submit Invoice Response

## Structure

`SubmitInvoiceResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`SubmitInvoiceResponseData \| null \| undefined`](../../doc/models/submit-invoice-response-data.md) | Optional | - |
| `errors` | `string[] \| undefined` | Optional | - |
| `isSuccess` | `boolean \| undefined` | Optional | - |

## Example

```ts
import { SubmitInvoiceResponse } from 'apimatic-tql-sdk';

const submitInvoiceResponse: SubmitInvoiceResponse = {
  data: {
    invoiceNumber: 'invoiceNumber0',
    receivedAt: '2016-03-13T12:52:32.123Z',
    status: 78,
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  errors: [
    'errors7',
    'errors8'
  ],
  isSuccess: false,
};
```

