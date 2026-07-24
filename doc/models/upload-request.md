
# Upload Request

*This model accepts additional fields of type unknown.*

## Structure

`UploadRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `content` | `string \| undefined` | Optional | - |
| `contentType` | `string \| undefined` | Optional | - |
| `documentType` | `number \| undefined` | Optional | - |
| `fileName` | `string \| undefined` | Optional | - |
| `invoiceNumber` | `string \| undefined` | Optional | - |
| `tags` | `Record<string, string> \| null \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { UploadRequest } from 'apimatic-tql-sdk';

const uploadRequest: UploadRequest = {
  content: 'content6',
  contentType: 'contentType8',
  documentType: 130,
  fileName: 'fileName6',
  invoiceNumber: 'invoiceNumber2',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

