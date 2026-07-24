
# Payment

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency` | `string \| undefined` | Optional | - |
| `dueDate` | `string \| null \| undefined` | Optional | - |
| `invoiceAmount` | `number \| undefined` | Optional | - |
| `paidAmount` | `number \| undefined` | Optional | - |

## Example

```ts
import { Payment } from 'apimatic-tql-sdk';

const payment: Payment = {
  currency: 'currency6',
  dueDate: '2016-03-13T12:52:32.123Z',
  invoiceAmount: 88.04,
  paidAmount: 106.6,
};
```

