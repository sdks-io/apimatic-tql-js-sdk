
# Charge Input

A single carrier charge line item. The `chargeCode` object identifies the charge type and its originating standard or system.

*This model accepts additional fields of type unknown.*

## Structure

`ChargeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chargeCode` | [`ChargeCode`](../../doc/models/charge-code.md) | Required | Structured charge code identifying the type of charge and the standard or system it originates from. Allows carriers, factors, and industry standards to coexist on the same invoice. |
| `amount` | `number` | Required | Monetary amount of the charge. |
| `itemId` | `string \| null \| undefined` | Optional | Optional reference to an `InvoiceItemInput.itemId`, linking this charge to a specific freight item. |
| `currency` | `string \| undefined` | Optional | [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) currency code. Defaults to USD.<br><br>**Default**: `'USD'` |
| `externalId` | `string \| null \| undefined` | Optional | The factoring company's own identifier for this charge line item. Echoed back in responses for reconciliation. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "chargeCode": {
    "origin": "SAC",
    "value": "420",
    "description": "Fuel Surcharge",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "amount": 250.0,
  "itemId": "ITEM-001",
  "currency": "USD",
  "externalId": "CHG-FUEL-001",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

