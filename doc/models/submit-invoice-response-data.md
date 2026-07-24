
# Submit Invoice Response Data

*This model accepts additional fields of type unknown.*

## Structure

`SubmitInvoiceResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceNumber` | `string \| undefined` | Optional | - |
| `receivedAt` | `string \| undefined` | Optional | - |
| `status` | `number \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { SubmitInvoiceResponseData } from 'apimatic-tql-sdk';

const submitInvoiceResponseData: SubmitInvoiceResponseData = {
  invoiceNumber: 'invoiceNumber0',
  receivedAt: '2016-03-13T12:52:32.123Z',
  status: 102,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

