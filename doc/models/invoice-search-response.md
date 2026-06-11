
# Invoice Search Response

Paginated list of invoice search results.

*This model accepts additional fields of type unknown.*

## Structure

`InvoiceSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `number \| undefined` | Optional | Current page number. |
| `pageSize` | `number \| undefined` | Optional | Number of results per page. |
| `totalCount` | `number \| undefined` | Optional | Total number of invoices matching the search criteria. |
| `totalPages` | `number \| undefined` | Optional | Total number of pages. |
| `results` | [`Invoice[] \| undefined`](../../doc/models/invoice.md) | Optional | Invoices matching the search criteria for this page. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "page": 1,
  "pageSize": 25,
  "totalCount": 142,
  "totalPages": 6,
  "results": [
    {
      "uri": "uri0",
      "invoiceNumber": "invoiceNumber6",
      "factoringCompanyName": "factoringCompanyName8",
      "factoringCompanyId": "factoringCompanyId2",
      "status": "Complete",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "uri": "uri0",
      "invoiceNumber": "invoiceNumber6",
      "factoringCompanyName": "factoringCompanyName8",
      "factoringCompanyId": "factoringCompanyId2",
      "status": "Complete",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

