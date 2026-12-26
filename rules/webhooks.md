# Webhooks

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v2/webhooks` | List webhooks (cursor, at most 50 per team) |
| `POST` | `/v2/webhooks` | Create a webhook and get its signing `secret` (`Idempotency-Key` required) |
| `GET` | `/v2/webhooks/{webhookId}` | Get a webhook (no secret: `hasSecret`) |
| `PATCH` | `/v2/webhooks/{webhookId}` | Update it (`isActive: true` turns an auto-disabled webhook back on) |
| `DELETE` | `/v2/webhooks/{webhookId}` | Delete it |
| `POST` | `/v2/webhooks/{webhookId}/tests` | Send a `webhook.test` delivery (`delivered` says whether your endpoint accepted it) |
| `GET` | `/v2/webhooks/{webhookId}/deliveries` | Delivery attempts, newest first (default last 24 hours, at most 7 days; `include=payload`) |
| `POST` | `/v2/webhooks/{webhookId}/deliveries/{deliveryId}/redeliveries` | Send a past delivery again (`Idempotency-Key` required) |

Only the account owner or an admin can create, change, delete or replay webhooks (`403 insufficient_permissions`).

## Configure Webhooks

```bash
curl -X POST https://api.zernio.com/v2/webhooks \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My Webhook",
    "url": "https://your-server.com/webhooks/zernio",
    "events": ["post.published", "post.failed", "post.partial", "job.failed"]
  }'
```

```json
{
  "id": "WEBHOOK_ID",
  "name": "My Webhook",
  "url": "https://your-server.com/webhooks/zernio",
  "events": ["post.published", "post.failed", "post.partial", "job.failed"],
  "isActive": true,
  "hasSecret": true,
  "payloadVersion": 2,
  "customHeaderNames": [],
  "disabledResourceGroups": [],
  "profileIds": [],
  "accountIds": [],
  "lastFiredAt": null,
  "failureCount": 0,
  "disabledAt": null,
  "disabledReason": null,
  "secret": "whsec_..."
}
```

Store `secret` securely. The owner or an admin can retrieve it with `GET /v2/webhooks/{webhookId}/credentials`. Optional fields: `isActive`, `customHeaders` (sent with every delivery), `disabledResourceGroups`, `profileIds` and `accountIds` (up to 50 each, deliver only their events). A webhook is turned off only when it has had no successful delivery for 3 days and either 20 events in a row failed every retry or its failures have lasted 3 days. Any success keeps it on.

## Events (v2 webhooks)

| Event | Description |
|-------|-------------|
| `post.scheduled` | Post scheduled |
| `post.published` | Every platform of the post published |
| `post.failed` | Every platform of the post failed |
| `post.partial` | Post published on some platforms and failed on others |
| `post.cancelled` | Post cancelled |
| `post.platform.published` | One platform of a post published (`data.legId` names it) |
| `post.platform.failed` | One platform of a post failed |
| `post.platform.deleted` | One platform of a post was deleted on the platform |
| `post.tiktok.url_resolved` | TikTok returned the public URL of a post |
| `job.succeeded`, `job.failed` | A job ended |
| `automation.run.completed`, `.exited`, `.failed`, `.clicked` | Automation run events |
| `ad_change.staged`, `.confirmed`, `.failed` | Ad change events |

Other v2 events include `account.connected`, `account.disconnected`, `message.received`, `comment.received`, `review.new` and `whatsapp.template.status_updated`. Check the `events` enum for `POST /v2/webhooks` in the [spec](https://zernio.com/openapi-v2.json).

Existing subscriptions on `/v1/webhooks/settings` keep their v1 payloads and `X-Zernio-Signature` header. Create a separate v2 webhook to migrate. Verify v2 deliveries and deduplicate downstream actions before switching over.

## Payload (v2)

```json
{
  "id": "EVENT_ID",
  "type": "post.published",
  "apiVersion": 2,
  "createdAt": "2026-12-07T10:00:05.000Z",
  "data": {
    "object": {
      "id": "POST_ID",
      "status": "published",
      "content": "Hello from Zernio API!",
      "platforms": [
        {
          "id": "LEG_ID",
          "platform": "twitter",
          "accountId": "ACCOUNT_ID",
          "status": "published",
          "publishedAt": "2026-12-07T10:00:05.000Z",
          "platformPostId": "1234567890",
          "platformPostUrl": "https://x.com/user/status/1234567890",
          "error": null
        }
      ]
    }
  }
}
```

- `data.object` is the resource as `GET /v2/posts/{postId}` (or `GET /v2/jobs/{jobId}`) returns it. Per-platform events add `data.legId`.
- `dataTruncated: true` means the resource was too large to send: `data.object` holds only `id` and `type`, so read it with its GET.
- `id` is stable for the event (a redelivery repeats it): use it to dedupe.

## Verify Signature (Standard Webhooks)

v2 webhooks are signed with [Standard Webhooks](https://www.standardwebhooks.com) headers: `webhook-id`, `webhook-timestamp` and `webhook-signature` (`v1,` plus the base64 HMAC-SHA256 of `{webhook-id}.{webhook-timestamp}.{raw body}`). The key is the base64 part of the secret after `whsec_`.

```typescript
import crypto from 'crypto';

function verifyWebhook(rawBody: string, headers: Record<string, string>, secret: string): boolean {
  const id = headers['webhook-id'];
  const timestamp = headers['webhook-timestamp'];
  const key = Buffer.from(secret.replace(/^whsec_/, ''), 'base64');
  const expected = crypto
    .createHmac('sha256', key)
    .update(`${id}.${timestamp}.${rawBody}`)
    .digest('base64');

  return (headers['webhook-signature'] ?? '').split(' ').some((entry) => {
    const [version, signature] = entry.split(',');
    return version === 'v1' && signature?.length === expected.length &&
      crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expected));
  });
}
```

Verify the raw request body (not a re-serialized object), and reject old `webhook-timestamp` values to block replays. The `standardwebhooks` libraries (npm, PyPI and others) do the same check.
