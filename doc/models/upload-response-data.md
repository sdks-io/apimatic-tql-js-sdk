
# Upload Response Data

*This model accepts additional fields of type unknown.*

## Structure

`UploadResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `documentId` | `string \| undefined` | Optional | - |
| `invoiceNumber` | `string \| undefined` | Optional | - |
| `receivedAt` | `string \| undefined` | Optional | - |
| `tags` | `Record<string, string> \| null \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { UploadResponseData } from 'apimatic-tql-sdk';

const uploadResponseData: UploadResponseData = {
  documentId: '00000d08-0000-0000-0000-000000000000',
  invoiceNumber: 'invoiceNumber8',
  receivedAt: '2016-03-13T12:52:32.123Z',
  tags: {
    'key0': 'tags3'
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

