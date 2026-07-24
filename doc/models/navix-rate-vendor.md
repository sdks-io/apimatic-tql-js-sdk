
# Navix Rate Vendor

*This model accepts additional fields of type unknown.*

## Structure

`NavixRateVendor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `externalId` | `string \| null \| undefined` | Optional | - |
| `scac` | `string \| null \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { NavixRateVendor } from 'apimatic-tql-sdk';

const navixRateVendor: NavixRateVendor = {
  externalId: 'externalId0',
  scac: 'SCAC8',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

