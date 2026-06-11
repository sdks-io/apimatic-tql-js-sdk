
# Factoring Company Input

Identifies the factoring company that purchased (bought out) the carrier's loads.

*This model accepts additional fields of type unknown.*

## Structure

`FactoringCompanyInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `companyName` | `string` | Required | Legal or DBA name of the factoring company. |
| `email` | `string` | Required | Contact email address for the factoring company. |
| `phone` | `string` | Required | Contact phone number for the factoring company. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "companyName": "OTR Capital",
  "email": "billing@otrcapital.com",
  "phone": "+1-770-999-0000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

