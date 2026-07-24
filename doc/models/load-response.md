
# Load Response

## Structure

`LoadResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`LoadResponseData \| null \| undefined`](../../doc/models/load-response-data.md) | Optional | - |
| `errors` | `string[] \| undefined` | Optional | - |
| `isSuccess` | `boolean \| undefined` | Optional | - |

## Example

```ts
import { LoadResponse } from 'apimatic-tql-sdk';

const loadResponse: LoadResponse = {
  data: {
    bolNumber: 'bolNumber0',
    carrier: {
      carrierName: 'carrierName0',
      dotNumber: 'dotNumber6',
      mcNumber: 'mcNumber0',
      scac: 'scac2',
    },
    deliveryDate: '2016-03-13T12:52:32.123Z',
    loadNumber: 'loadNumber4',
    proNumber: 'proNumber8',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  errors: [
    'errors7',
    'errors8',
    'errors9'
  ],
  isSuccess: false,
};
```

