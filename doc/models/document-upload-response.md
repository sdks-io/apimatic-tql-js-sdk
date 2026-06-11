
# Document Upload Response

Acknowledgement that the document was accepted for processing.

*This model accepts additional fields of type unknown.*

## Structure

`DocumentUploadResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `documentId` | `string \| undefined` | Optional | System-generated unique identifier for this document. |
| `invoiceNumber` | `string \| undefined` | Optional | The invoice this document was linked to. |
| `documentType` | [`DocumentType \| undefined`](../../doc/models/document-type.md) | Optional | Document type classification used for categorizing uploaded documents. |
| `status` | [`Status \| undefined`](../../doc/models/status.md) | Optional | Processing status of this document. |
| `tags` | `Record<string, string> \| null \| undefined` | Optional | The tags that were submitted with this document (echoed back). |
| `receivedAt` | `string \| undefined` | Optional | UTC timestamp when the document was received. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "documentType": "BillOfLading",
  "status": "Received",
  "documentId": "0000002a-0000-0000-0000-000000000000",
  "invoiceNumber": "invoiceNumber4",
  "tags": {
    "key0": "tags9"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

