
# Carrier Input 1

*This model accepts additional fields of type unknown.*

## Structure

`CarrierInput1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrierName` | `string \| undefined` | Optional | Legal or DBA name of the carrier. |
| `mcNumber` | `string \| null \| undefined` | Optional | Motor Carrier (MC) number issued by [FMCSA](https://www.fmcsa.dot.gov/). |
| `dotNumber` | `string \| null` | Required | USDOT number issued by [FMCSA](https://www.fmcsa.dot.gov/). |
| `scac` | `string \| null \| undefined` | Optional | Standard Carrier Alpha Code ([SCAC](https://nmfta.org/registration-listing/scac/)). |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "carrierName": "Swift Logistics LLC",
  "mcNumber": "MC-654321",
  "dotNumber": "7654321",
  "scac": "SWFT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

