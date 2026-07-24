
# Navix Rate Charge

## Structure

`NavixRateCharge`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| undefined` | Optional | - |
| `description` | `string \| null \| undefined` | Optional | - |
| `amount` | `number \| undefined` | Optional | - |
| `rate` | `number \| null \| undefined` | Optional | - |
| `quantity` | `number \| null \| undefined` | Optional | - |
| `qualifier` | [`RatingChargeQualifier \| null \| undefined`](../../doc/models/rating-charge-qualifier.md) | Optional | - |

## Example

```ts
import { NavixRateCharge } from 'apimatic-tql-sdk';

const navixRateCharge: NavixRateCharge = {
  code: 'Code0',
  description: 'Description6',
  amount: 68.62,
  rate: 8.02,
  quantity: 15.96,
};
```

