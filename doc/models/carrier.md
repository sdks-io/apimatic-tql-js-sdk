
# Carrier

Carrier details associated with this invoice.

*This model accepts additional fields of type unknown.*

## Structure

`Carrier`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | Legal or DBA name of the carrier. |
| `dotNumber` | `string \| null \| undefined` | Optional | USDOT number. |
| `mcNumber` | `string \| null \| undefined` | Optional | Motor Carrier (MC) number. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "name": "1107 Xpress Logistics Llc (ga)",
  "dotNumber": "3736800",
  "mcNumber": "1321257",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

