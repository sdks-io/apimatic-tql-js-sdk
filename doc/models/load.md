
# Load

TQL load details associated with this invoice.

*This model accepts additional fields of type unknown.*

## Structure

`Load`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `loadNumber` | `string \| undefined` | Optional | The TQL load number. |
| `status` | `string \| null \| undefined` | Optional | Current status of the underlying TQL load. |
| `pickupDate` | `string \| null \| undefined` | Optional | Date the load was picked up. |
| `deliveryDate` | `string \| null \| undefined` | Optional | Date the load was delivered. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "loadNumber": "35248158",
  "status": "Delivered",
  "pickupDate": "2026-01-15",
  "deliveryDate": "2026-01-16",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

