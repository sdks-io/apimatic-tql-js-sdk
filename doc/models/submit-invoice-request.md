
# Submit Invoice Request

## Structure

`SubmitInvoiceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier` | [`Carrier \| undefined`](../../doc/models/carrier.md) | Optional | - |
| `carrierInvoiceNumber` | `string \| null \| undefined` | Optional | - |
| `charges` | [`Charge[] \| undefined`](../../doc/models/charge.md) | Optional | - |
| `factoringCompany` | [`FactoringCompany \| undefined`](../../doc/models/factoring-company.md) | Optional | - |
| `invoiceDate` | `string \| undefined` | Optional | - |
| `invoiceDueDate` | `string \| null \| undefined` | Optional | - |
| `invoiceNumber` | `string \| undefined` | Optional | - |
| `items` | [`LineItem[] \| undefined`](../../doc/models/line-item.md) | Optional | - |
| `loadNumber` | `string \| undefined` | Optional | - |
| `paymentTerms` | `string \| null \| undefined` | Optional | - |
| `referenceNumbers` | [`ReferenceNumber[] \| undefined`](../../doc/models/reference-number.md) | Optional | - |
| `stops` | [`Stop[] \| undefined`](../../doc/models/stop.md) | Optional | - |
| `type` | `number \| undefined` | Optional | - |

## Example

```ts
import { SubmitInvoiceRequest } from 'apimatic-tql-sdk';

const submitInvoiceRequest: SubmitInvoiceRequest = {
  carrier: {
    carrierName: 'carrierName0',
    dotNumber: 'dotNumber6',
    mcNumber: 'mcNumber0',
    scac: 'scac2',
  },
  carrierInvoiceNumber: 'carrierInvoiceNumber2',
  charges: [
    {
      amount: 72.98,
      chargeCode: {
        description: 'description6',
        origin: 182,
        value: 'value8',
      },
      currency: 'currency6',
      externalId: 'externalId8',
      itemId: 'itemId2',
    },
    {
      amount: 72.98,
      chargeCode: {
        description: 'description6',
        origin: 182,
        value: 'value8',
      },
      currency: 'currency6',
      externalId: 'externalId8',
      itemId: 'itemId2',
    },
    {
      amount: 72.98,
      chargeCode: {
        description: 'description6',
        origin: 182,
        value: 'value8',
      },
      currency: 'currency6',
      externalId: 'externalId8',
      itemId: 'itemId2',
    }
  ],
  factoringCompany: {
    companyName: 'companyName2',
    email: 'email6',
    phone: 'phone0',
  },
  invoiceDate: '2016-03-13T12:52:32.123Z',
};
```

