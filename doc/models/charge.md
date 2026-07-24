
# Charge

## Structure

`Charge`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number \| undefined` | Optional | - |
| `chargeCode` | [`ChargeCode \| undefined`](../../doc/models/charge-code.md) | Optional | - |
| `currency` | `string \| undefined` | Optional | - |
| `externalId` | `string \| null \| undefined` | Optional | - |
| `itemId` | `string \| null \| undefined` | Optional | - |

## Example

```ts
import { Charge } from 'apimatic-tql-sdk';

const charge: Charge = {
  amount: 167.2,
  chargeCode: {
    description: 'description6',
    origin: 182,
    value: 'value8',
  },
  currency: 'currency8',
  externalId: 'externalId4',
  itemId: 'itemId0',
};
```

