
# Search Request

## Structure

`SearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrierDotNumbers` | `string[] \| null \| undefined` | Optional | - |
| `carrierMcNumbers` | `string[] \| null \| undefined` | Optional | - |
| `carrierNames` | `string[] \| null \| undefined` | Optional | - |
| `invoiceNumbers` | `string[] \| null \| undefined` | Optional | - |
| `lastUpdatedAfter` | `string \| null \| undefined` | Optional | - |
| `lastUpdatedBefore` | `string \| null \| undefined` | Optional | - |
| `loadNumbers` | `string[] \| null \| undefined` | Optional | - |
| `page` | `number \| undefined` | Optional | - |
| `pageSize` | `number \| undefined` | Optional | - |
| `receivedAfter` | `string \| null \| undefined` | Optional | - |
| `receivedBefore` | `string \| null \| undefined` | Optional | - |
| `statuses` | `number[] \| null \| undefined` | Optional | - |

## Example

```ts
import { SearchRequest } from 'apimatic-tql-sdk';

const searchRequest: SearchRequest = {
  carrierDotNumbers: [
    'carrierDotNumbers1'
  ],
  carrierMcNumbers: [
    'carrierMcNumbers2'
  ],
  carrierNames: [
    'carrierNames8',
    'carrierNames9',
    'carrierNames0'
  ],
  invoiceNumbers: [
    'invoiceNumbers2',
    'invoiceNumbers3'
  ],
  lastUpdatedAfter: '2016-03-13T12:52:32.123Z',
};
```

