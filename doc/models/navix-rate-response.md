
# Navix Rate Response

## Structure

`NavixRateResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `rawResponse` | `string \| undefined` | Optional | - |
| `rawResponseType` | [`RatingResponseFormat \| undefined`](../../doc/models/rating-response-format.md) | Optional | - |
| `vendorCharges` | [`NavixRateCharge[] \| undefined`](../../doc/models/navix-rate-charge.md) | Optional | - |
| `customerCharges` | [`NavixRateCharge[] \| undefined`](../../doc/models/navix-rate-charge.md) | Optional | - |

## Example

```ts
import { NavixRateResponse, RatingResponseFormat } from 'apimatic-tql-sdk';

const navixRateResponse: NavixRateResponse = {
  rawResponse: 'RawResponse6',
  rawResponseType: RatingResponseFormat.Text,
  vendorCharges: [
    {
      code: 'Code4',
      description: 'Description8',
      amount: 205.66,
      rate: 145.06,
      quantity: 153,
    },
    {
      code: 'Code4',
      description: 'Description8',
      amount: 205.66,
      rate: 145.06,
      quantity: 153,
    },
    {
      code: 'Code4',
      description: 'Description8',
      amount: 205.66,
      rate: 145.06,
      quantity: 153,
    }
  ],
  customerCharges: [
    {
      code: 'Code6',
      description: 'Description0',
      amount: 181.98,
      rate: 121.38,
      quantity: 129.32,
    }
  ],
};
```

