
# Invoice Exception

A processing exception or discrepancy found during invoice validation.

*This model accepts additional fields of type unknown.*

## Structure

`InvoiceException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `exceptionId` | `string \| undefined` | Optional | Unique identifier for this exception. |
| `code` | `string \| undefined` | Optional | Machine-readable exception code. |
| `severity` | [`ExceptionSeverity \| undefined`](../../doc/models/exception-severity.md) | Optional | Severity level of a processing exception. |
| `message` | `string \| undefined` | Optional | Human-readable description of the exception. |
| `field` | `string \| null \| undefined` | Optional | The field or area that triggered the exception, if applicable. |
| `createdAt` | `string \| undefined` | Optional | When the exception was identified. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "code": "MISSING_BOL",
  "severity": "Error",
  "message": "Bill of Lading document has not been uploaded for this invoice.",
  "field": "documents",
  "exceptionId": "00000eaa-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

