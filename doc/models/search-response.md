
# Search Response

## Structure

`SearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`PagedResponseOfInvoice \| null \| undefined`](../../doc/models/paged-response-of-invoice.md) | Optional | - |
| `errors` | `string[] \| undefined` | Optional | - |
| `isSuccess` | `boolean \| undefined` | Optional | - |

## Example

```ts
import { SearchResponse } from 'apimatic-tql-sdk';

const searchResponse: SearchResponse = {
  data: {
    pageNumber: 136,
    pageSize: 164,
    totalCount: 24,
    totalPages: 184,
    results: [
      {
        carrier: {
          carrierName: 'carrierName0',
          dotNumber: 'dotNumber6',
          mcNumber: 'mcNumber0',
          scac: 'scac2',
        },
        documents: [
          {
            documentId: '00000c0a-0000-0000-0000-000000000000',
            documentType: 26,
          },
          {
            documentId: '00000c0a-0000-0000-0000-000000000000',
            documentType: 26,
          }
        ],
        factoringCompanyId: 'factoringCompanyId2',
        factoringCompanyName: 'factoringCompanyName8',
        hasClaim: false,
      },
      {
        carrier: {
          carrierName: 'carrierName0',
          dotNumber: 'dotNumber6',
          mcNumber: 'mcNumber0',
          scac: 'scac2',
        },
        documents: [
          {
            documentId: '00000c0a-0000-0000-0000-000000000000',
            documentType: 26,
          },
          {
            documentId: '00000c0a-0000-0000-0000-000000000000',
            documentType: 26,
          }
        ],
        factoringCompanyId: 'factoringCompanyId2',
        factoringCompanyName: 'factoringCompanyName8',
        hasClaim: false,
      }
    ],
  },
  errors: [
    'errors1',
    'errors2',
    'errors3'
  ],
  isSuccess: false,
};
```

