
# Load Response Data

*This model accepts additional fields of type unknown.*

## Structure

`LoadResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bolNumber` | `string \| null \| undefined` | Optional | - |
| `carrier` | [`Carrier \| null \| undefined`](../../doc/models/carrier.md) | Optional | - |
| `deliveryDate` | `string \| null \| undefined` | Optional | - |
| `loadNumber` | `string \| undefined` | Optional | - |
| `proNumber` | `string \| null \| undefined` | Optional | - |
| `shipDate` | `string \| null \| undefined` | Optional | - |
| `status` | `number \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { LoadResponseData } from 'apimatic-tql-sdk';

const loadResponseData: LoadResponseData = {
  bolNumber: 'bolNumber6',
  carrier: {
    carrierName: 'carrierName0',
    dotNumber: 'dotNumber6',
    mcNumber: 'mcNumber0',
    scac: 'scac2',
  },
  deliveryDate: '2016-03-13T12:52:32.123Z',
  loadNumber: 'loadNumber0',
  proNumber: 'proNumber4',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

