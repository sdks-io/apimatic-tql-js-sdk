
# Document

*This model accepts additional fields of type unknown.*

## Structure

`Document`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `documentId` | `string \| undefined` | Optional | System-generated document identifier. |
| `documentType` | [`DocumentType \| undefined`](../../doc/models/document-type.md) | Optional | Document type classification used for categorizing uploaded documents. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "documentType": "BillOfLading",
  "documentId": "00000d2e-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

