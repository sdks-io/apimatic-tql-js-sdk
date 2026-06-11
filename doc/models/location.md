
# Location

Physical address of the stop.

*This model accepts additional fields of type unknown.*

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| null \| undefined` | Optional | Facility or company name at this stop. |
| `address` | `string \| undefined` | Optional | Street address line 1. |
| `address2` | `string \| null \| undefined` | Optional | Street address line 2 (suite, unit, dock, etc.). |
| `city` | `string \| undefined` | Optional | City name. |
| `state` | `string \| undefined` | Optional | Two-letter state/province code. |
| `postalCode` | `string \| undefined` | Optional | ZIP or postal code. |
| `country` | `string \| undefined` | Optional | [ISO 3166-1](https://www.iso.org/iso-3166-country-codes.html) alpha-2 country code.<br><br>**Default**: `'US'` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "name": "Acme Distribution Center",
  "address": "4289 Ivy Lane",
  "address2": "Suite 200",
  "city": "Cincinnati",
  "state": "OH",
  "postalCode": "45202",
  "country": "US",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

