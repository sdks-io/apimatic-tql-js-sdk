
# Navix Rate Request

## Structure

`NavixRateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `string \| undefined` | Optional | - |
| `freightChargeTerms` | `string \| null \| undefined` | Optional | - |
| `externalOrderId` | `string \| undefined` | Optional | - |
| `shipDate` | `string \| null \| undefined` | Optional | - |
| `deliveryDate` | `string \| null \| undefined` | Optional | - |
| `customer` | [`NavixRateCustomer \| null \| undefined`](../../doc/models/navix-rate-customer.md) | Optional | - |
| `vendor` | [`NavixRateVendor \| null \| undefined`](../../doc/models/navix-rate-vendor.md) | Optional | - |
| `vendorCharges` | [`NavixRateRequestedCharge[] \| null \| undefined`](../../doc/models/navix-rate-requested-charge.md) | Optional | - |
| `stops` | [`NavixRateStop[] \| null \| undefined`](../../doc/models/navix-rate-stop.md) | Optional | - |
| `lineItems` | [`NavixRateLineItem[] \| null \| undefined`](../../doc/models/navix-rate-line-item.md) | Optional | - |

## Example

```ts
import { NavixRateRequest } from 'apimatic-tql-sdk';

const navixRateRequest: NavixRateRequest = {
  uuid: 'uuid6',
  freightChargeTerms: 'freightChargeTerms0',
  externalOrderId: 'externalOrderId0',
  shipDate: '2016-03-13T12:52:32.123Z',
  deliveryDate: '2016-03-13T12:52:32.123Z',
};
```

