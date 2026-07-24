
# Invoice Document

## Structure

`InvoiceDocument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `documentId` | `string \| undefined` | Optional | - |
| `documentType` | `number \| undefined` | Optional | - |

## Example

```ts
import { InvoiceDocument } from 'apimatic-tql-sdk';

const invoiceDocument: InvoiceDocument = {
  documentId: '00000fde-0000-0000-0000-000000000000',
  documentType: 238,
};
```

