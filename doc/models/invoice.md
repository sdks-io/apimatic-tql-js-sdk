
# Invoice

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier` | [`Carrier \| undefined`](../../doc/models/carrier.md) | Optional | - |
| `documents` | [`InvoiceDocument[] \| undefined`](../../doc/models/invoice-document.md) | Optional | - |
| `factoringCompanyId` | `string \| null \| undefined` | Optional | - |
| `factoringCompanyName` | `string \| undefined` | Optional | - |
| `hasClaim` | `boolean \| undefined` | Optional | - |
| `invoiceNumber` | `string \| undefined` | Optional | - |
| `lastUpdatedAt` | `string \| undefined` | Optional | - |
| `load` | [`LoadSlim \| undefined`](../../doc/models/load-slim.md) | Optional | - |
| `payment` | [`Payment \| undefined`](../../doc/models/payment.md) | Optional | - |
| `status` | `number \| undefined` | Optional | - |
| `submittedAt` | `string \| undefined` | Optional | - |
| `uri` | `string \| null \| undefined` | Optional | - |

## Example

```ts
import { Invoice } from 'apimatic-tql-sdk';

const invoice: Invoice = {
  carrier: {
    carrierName: 'carrierName0',
    dotNumber: 'dotNumber6',
    mcNumber: 'mcNumber0',
    scac: 'scac2',
  },
  documents: [
    {
      documentId: '00000c0a-0000-0000-0000-000000000000',
      documentType: 26,
    },
    {
      documentId: '00000c0a-0000-0000-0000-000000000000',
      documentType: 26,
    },
    {
      documentId: '00000c0a-0000-0000-0000-000000000000',
      documentType: 26,
    }
  ],
  factoringCompanyId: 'factoringCompanyId2',
  factoringCompanyName: 'factoringCompanyName8',
  hasClaim: false,
};
```

