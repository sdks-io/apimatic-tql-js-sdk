
# Navix Webhook Request

## Structure

`NavixWebhookRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | - |
| `type` | [`NavixWebhookEventType \| undefined`](../../doc/models/navix-webhook-event-type.md) | Optional | - |
| `time` | `string \| undefined` | Optional | - |
| `data` | `string \| undefined` | Optional | - |

## Example

```ts
import { NavixWebhookEventType, NavixWebhookRequest } from 'apimatic-tql-sdk';

const navixWebhookRequest: NavixWebhookRequest = {
  id: '00000a38-0000-0000-0000-000000000000',
  type: NavixWebhookEventType.InvoiceCreated,
  time: '2016-03-13T12:52:32.123Z',
  data: 'data6',
};
```

