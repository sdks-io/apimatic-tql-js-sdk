
# Paged Response of Invoice

## Structure

`PagedResponseOfInvoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pageNumber` | `number \| undefined` | Optional | - |
| `pageSize` | `number \| undefined` | Optional | **Constraints**: `>= 1`, `<= 1000` |
| `totalCount` | `number \| undefined` | Optional | - |
| `totalPages` | `number \| undefined` | Optional | - |
| `results` | [`Invoice[] \| undefined`](../../doc/models/invoice.md) | Optional | - |

## Example

```ts
import { PagedResponseOfInvoice } from 'apimatic-tql-sdk';

const pagedResponseOfInvoice: PagedResponseOfInvoice = {
  pageNumber: 144,
  pageSize: 172,
  totalCount: 32,
  totalPages: 192,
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
};
```

