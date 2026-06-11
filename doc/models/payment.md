
# Payment

Payment and billing details for this invoice.

*This model accepts additional fields of type unknown.*

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceAmount` | `number \| undefined` | Optional | Total invoiced amount. |
| `paidAmount` | `number \| undefined` | Optional | Amount paid against this invoice so far. |
| `currency` | `string \| undefined` | Optional | [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) currency code. |
| `dueDate` | `string \| null \| undefined` | Optional | Payment due date. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "invoiceAmount": 225.0,
  "paidAmount": 0.0,
  "currency": "USD",
  "dueDate": "2026-02-16",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

