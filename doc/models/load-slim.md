
# Load Slim

## Structure

`LoadSlim`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `deliveryDate` | `string \| null \| undefined` | Optional | - |
| `loadNumber` | `string \| undefined` | Optional | - |
| `pickupDate` | `string \| null \| undefined` | Optional | - |
| `status` | `string \| null \| undefined` | Optional | - |

## Example

```ts
import { LoadSlim } from 'apimatic-tql-sdk';

const loadSlim: LoadSlim = {
  deliveryDate: '2016-03-13T12:52:32.123Z',
  loadNumber: 'loadNumber6',
  pickupDate: '2016-03-13T12:52:32.123Z',
  status: 'status4',
};
```

