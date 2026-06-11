
# Load Search Request

Search filters and pagination for querying TQL loads. All filter fields are optional.

*This model accepts additional fields of type unknown.*

## Structure

`LoadSearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `number` | Required | 1-based page number.<br><br>**Constraints**: `>= 1` |
| `pageSize` | `number` | Required | Number of results per page (max 100).<br><br>**Constraints**: `>= 1`, `<= 100` |
| `loadNumbers` | `string[] \| null \| undefined` | Optional | Filter by one or more TQL load numbers (exact match). |
| `proNumbers` | `string[] \| null \| undefined` | Optional | Filter by one or more carrier PRO numbers (exact match). |
| `bolNumbers` | `string[] \| null \| undefined` | Optional | Filter by one or more Bill of Lading numbers (exact match). |
| `statuses` | [`LoadStatus[] \| null \| undefined`](../../doc/models/load-status.md) | Optional | Filter by one or more load statuses (OR within the array). |
| `carrierDotNumbers` | `string[] \| null \| undefined` | Optional | Filter by one or more USDOT numbers (exact match). |
| `carrierMcNumbers` | `string[] \| null \| undefined` | Optional | Filter by one or more MC numbers (exact match). |
| `shipDateAfter` | `string \| null \| undefined` | Optional | Only return loads with a ship date on or after this date. |
| `shipDateBefore` | `string \| null \| undefined` | Optional | Only return loads with a ship date before this date. |
| `deliveryDateAfter` | `string \| null \| undefined` | Optional | Only return loads with a delivery date on or after this date. |
| `deliveryDateBefore` | `string \| null \| undefined` | Optional | Only return loads with a delivery date before this date. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "page": 1,
  "pageSize": 25,
  "loadNumbers": [
    "LD-2026-00142",
    "LD-2026-00143"
  ],
  "proNumbers": [
    "PRO-20260401-001"
  ],
  "bolNumbers": [
    "BOL-88421"
  ],
  "statuses": [
    "InTransit",
    "Delivered"
  ],
  "carrierDotNumbers": [
    "7654321"
  ],
  "carrierMcNumbers": [
    "MC-654321"
  ],
  "shipDateAfter": "2026-04-01",
  "shipDateBefore": "2026-04-30",
  "deliveryDateAfter": "2026-04-01",
  "deliveryDateBefore": "2026-04-30",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

