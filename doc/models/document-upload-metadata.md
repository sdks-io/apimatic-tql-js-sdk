
# Document Upload Metadata

Metadata for the document upload, provided as the `metadata` part of the `multipart/form-data` request. Specifies the invoice linkage, document classification, and optional tags.

*This model accepts additional fields of type unknown.*

## Structure

`DocumentUploadMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceNumber` | `string` | Required | The factoring company's invoice number this document is associated with. |
| `documentType` | [`DocumentType`](../../doc/models/document-type.md) | Required | Document type classification used for categorizing uploaded documents. |
| `fileName` | `string \| null \| undefined` | Optional | Original file name, if available. |
| `tags` | `Record<string, string> \| null \| undefined` | Optional | Arbitrary key-value metadata tags for this document. Keys and values are both strings. Use tags to annotate documents with operational data such as shortage counts, pallet quantities, seal numbers, etc. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "invoiceNumber": "invoiceNumber8",
  "documentType": "BillOfLading",
  "fileName": "BOL-LD-2026-00142.pdf",
  "tags": {
    "shortage": "2",
    "palletCount": "14",
    "sealNumber": "SN-00482"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

