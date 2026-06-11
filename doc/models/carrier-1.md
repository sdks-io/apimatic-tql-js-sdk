
# Carrier 1

Carrier that was assigned/unassigned.

*This model accepts additional fields of type unknown.*

## Structure

`Carrier1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrierName` | `string \| undefined` | Optional | - |
| `mcNumber` | `string \| null \| undefined` | Optional | - |
| `dotNumber` | `string \| null \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "carrierName": "Swift Logistics LLC",
  "mcNumber": "MC-654321",
  "dotNumber": "7654321",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

