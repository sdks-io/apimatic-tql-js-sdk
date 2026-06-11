
# Carrier 2

Carrier assigned to this load.

*This model accepts additional fields of type unknown.*

## Structure

`Carrier2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrierName` | `string \| undefined` | Optional | Legal or DBA name of the carrier. |
| `mcNumber` | `string \| null \| undefined` | Optional | Motor Carrier (MC) number. |
| `dotNumber` | `string \| null \| undefined` | Optional | USDOT number. |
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

