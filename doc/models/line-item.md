
# Line Item

## Structure

`LineItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `string \| null \| undefined` | Optional | - |
| `freightClass` | `number \| null \| undefined` | Optional | - |
| `handlingUnit` | `string \| null \| undefined` | Optional | - |
| `handlingUnitCount` | `number \| null \| undefined` | Optional | - |
| `itemId` | `string \| undefined` | Optional | - |
| `weight` | `number \| null \| undefined` | Optional | - |
| `weightUnit` | `string \| null \| undefined` | Optional | - |

## Example

```ts
import { LineItem } from 'apimatic-tql-sdk';

const lineItem: LineItem = {
  description: 'description6',
  freightClass: 52.02,
  handlingUnit: 'handlingUnit8',
  handlingUnitCount: 146,
  itemId: 'itemId8',
};
```

