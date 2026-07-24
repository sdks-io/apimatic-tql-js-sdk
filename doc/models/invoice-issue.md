
# Invoice Issue

## Structure

`InvoiceIssue`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| undefined` | Optional | - |
| `createdAt` | `string \| undefined` | Optional | - |
| `exceptionId` | `string \| undefined` | Optional | - |
| `field` | `string \| null \| undefined` | Optional | - |
| `message` | `string \| undefined` | Optional | - |
| `severity` | `number \| undefined` | Optional | - |

## Example

```ts
import { InvoiceIssue } from 'apimatic-tql-sdk';

const invoiceIssue: InvoiceIssue = {
  code: 'code0',
  createdAt: '2016-03-13T12:52:32.123Z',
  exceptionId: '0000126a-0000-0000-0000-000000000000',
  field: 'field6',
  message: 'message2',
};
```

