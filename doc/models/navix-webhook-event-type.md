
# Navix Webhook Event Type

## Enumeration

`NavixWebhookEventType`

## Fields

| Name |
|  --- |
| `InvoiceCreated` |
| `InvoiceApproved` |
| `DisputeCreated` |
| `DisputeUpdated` |
| `DisputeCommunicationCreated` |
| `OrderApproved` |
| `DocumentApproved` |

## Example

```ts
import { NavixWebhookEventType } from 'apimatic-tql-sdk';

const navixWebhookEventType = NavixWebhookEventType.DisputeUpdated;
```

