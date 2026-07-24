
# Upload Response

## Structure

`UploadResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`UploadResponseData \| null \| undefined`](../../doc/models/upload-response-data.md) | Optional | - |
| `errors` | `string[] \| undefined` | Optional | - |
| `isSuccess` | `boolean \| undefined` | Optional | - |

## Example

```ts
import { UploadResponse } from 'apimatic-tql-sdk';

const uploadResponse: UploadResponse = {
  data: {
    documentId: '00002416-0000-0000-0000-000000000000',
    invoiceNumber: 'invoiceNumber0',
    receivedAt: '2016-03-13T12:52:32.123Z',
    tags: {
      'key0': 'tags5',
      'key1': 'tags6',
      'key2': 'tags7'
    },
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  errors: [
    'errors9',
    'errors0'
  ],
  isSuccess: false,
};
```

