
# Navix Rate Line Item

## Structure

`NavixRateLineItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `string \| null \| undefined` | Optional | - |
| `handlingUnit` | `string \| null \| undefined` | Optional | - |
| `handlingUnitCode` | `string \| null \| undefined` | Optional | - |
| `handlingUnitCount` | `number \| null \| undefined` | Optional | - |
| `weightUnit` | `string \| null \| undefined` | Optional | - |
| `mClass` | `number \| null \| undefined` | Optional | - |
| `height` | `number \| null \| undefined` | Optional | - |
| `width` | `number \| null \| undefined` | Optional | - |
| `length` | `number \| null \| undefined` | Optional | - |
| `weight` | `number \| null \| undefined` | Optional | - |
| `stackable` | `boolean \| null \| undefined` | Optional | - |

## Example

```ts
import { NavixRateLineItem } from 'apimatic-tql-sdk';

const navixRateLineItem: NavixRateLineItem = {
  description: 'description4',
  handlingUnit: 'handlingUnit6',
  handlingUnitCode: 'handlingUnitCode8',
  handlingUnitCount: 4.52,
  weightUnit: 'weightUnit8',
};
```

