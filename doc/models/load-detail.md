
# Load Detail

Basic details of a TQL load.

*This model accepts additional fields of type unknown.*

## Structure

`LoadDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loadNumber` | `string \| undefined` | Optional | The TQL load number. |
| `proNumber` | `string \| null \| undefined` | Optional | Carrier's PRO (progressive) number, if available. |
| `bolNumber` | `string \| null \| undefined` | Optional | Bill of Lading number, if available. |
| `status` | [`LoadStatus \| undefined`](../../doc/models/load-status.md) | Optional | Current status of a TQL load. |
| `carrier` | [`Carrier2 \| undefined`](../../doc/models/carrier-2.md) | Optional | Carrier assigned to this load. |
| `shipDate` | `string \| null \| undefined` | Optional | Date the load was (or is scheduled to be) picked up. |
| `deliveryDate` | `string \| null \| undefined` | Optional | Date the load was (or is scheduled to be) delivered. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "loadNumber": "LD-2026-00142",
  "proNumber": "PRO-20260401-001",
  "bolNumber": "BOL-88421",
  "status": "Delivered",
  "shipDate": "2026-04-10",
  "deliveryDate": "2026-04-12",
  "carrier": {
    "carrierName": "carrierName0",
    "mcNumber": "mcNumber0",
    "dotNumber": "dotNumber6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

