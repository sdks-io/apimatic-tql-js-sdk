
# Stop

## Structure

`Stop`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | [`Address \| undefined`](../../doc/models/address.md) | Optional | - |
| `sequence` | `number \| undefined` | Optional | - |
| `stopType` | `number \| undefined` | Optional | - |

## Example

```ts
import { Stop } from 'apimatic-tql-sdk';

const stop: Stop = {
  location: {
    city: 'city6',
    country: 'country8',
    line1: 'line16',
    line2: 'line28',
    name: 'name4',
  },
  sequence: 210,
  stopType: 82,
};
```

