
# Invoice Status

Processing and payment status of an invoice. The lifecycle typically flows: `Received` → `Validating` → `Processing` → `Approved` → `NotPaid` → `Paid`. Branches include `AwaitingDocuments`, `PendingExceptions`, and `Rejected`.

## Enumeration

`InvoiceStatus`

## Fields

| Name |
|  --- |
| `Received` |
| `Validating` |
| `Processing` |
| `AwaitingDocuments` |
| `PendingExceptions` |
| `Approved` |
| `NotPaid` |
| `Paid` |
| `PartiallyPaid` |
| `Complete` |
| `Rejected` |

## Example

```
Received
```

