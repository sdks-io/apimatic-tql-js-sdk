
# Base 64 Document

An optional document to include with the request, encoded as a base64 string.

*This model accepts additional fields of type unknown.*

## Structure

`Base64Document`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `content` | `string` | Required | Base64-encoded document content. |
| `fileName` | `string` | Required | Original file name including extension. |
| `contentType` | `string` | Required | MIME type of the document. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "content": "JVBERi0xLjQKJcfs...",
  "fileName": "NOA-SwiftLogistics.pdf",
  "contentType": "application/pdf",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

