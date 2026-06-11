
# Submit Invoice Response

Acknowledgement that the invoice was accepted for processing.

*This model accepts additional fields of type unknown.*

## Structure

`SubmitInvoiceResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceNumber` | `string \| undefined` | Optional | The factoring company's invoice number (echoed back). |
| `status` | [`InvoiceStatus \| undefined`](../../doc/models/invoice-status.md) | Optional | Processing and payment status of an invoice. The lifecycle typically flows: `Received` → `Validating` → `Processing` → `Approved` → `NotPaid` → `Paid`. Branches include `AwaitingDocuments`, `PendingExceptions`, and `Rejected`. |
| `receivedAt` | `string \| undefined` | Optional | UTC timestamp indicating when the invoice was received. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "invoiceNumber": "FC-INV-2026-00987",
  "status": "Received",
  "receivedAt": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

