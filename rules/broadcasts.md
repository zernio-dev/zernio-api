# Broadcasts

Send a single message to many contacts at once (newsletters, announcements, WhatsApp template blasts). Broadcasts send from one account, target contacts by id, phone or segment (tags, subscription, custom fields), and use pre-approved templates on WhatsApp.

Lifecycle: `draft` → (add recipients) → `scheduled` or `sending` → `completed` / `failed` / `cancelled`.

## Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/broadcasts` | List with delivery counters (cursor) |
| POST   | `/v2/broadcasts` | Create; optionally add recipients and send or schedule in the same call (`Idempotency-Key` required) |
| GET    | `/v2/broadcasts/{broadcastId}` | Config + counters |
| PATCH  | `/v2/broadcasts/{broadcastId}` | Update (draft or scheduled) |
| DELETE | `/v2/broadcasts/{broadcastId}` | Delete (draft only) |
| GET    | `/v2/broadcasts/{broadcastId}/recipients` | Recipients with individual delivery status (cursor) |
| POST   | `/v2/broadcasts/{broadcastId}/recipients` | Add up to 1,000 recipients (`contactIds` or `phones`) |
| POST   | `/v2/broadcasts/{broadcastId}/recipient-imports` | Add the segment (`useSegment: true`) or a longer list (job, `Idempotency-Key` required) |
| POST   | `/v2/broadcasts/{broadcastId}/send` | Start sending now (job, `Idempotency-Key` required) |
| POST   | `/v2/broadcasts/{broadcastId}/schedule` | Schedule (or move) to a future `scheduledAt` |
| POST   | `/v2/broadcasts/{broadcastId}/cancel` | Cancel a scheduled or sending broadcast |

## Typical flow

```bash
# 1. Create a draft with a segment
curl -X POST https://api.zernio.com/v2/broadcasts \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "profileId": "PROFILE_ID",
    "accountId": "TELEGRAM_ACCOUNT_ID",
    "platform": "telegram",
    "name": "Weekly digest",
    "message": { "text": "Here are this week'\''s updates..." },
    "segmentFilters": { "tags": ["newsletter"], "isSubscribed": true }
  }'
# -> 201 { "broadcast": { "id": "BROADCAST_ID", "status": "draft", ... }, "recipients": null, "job": null }

# 2. Add the segment's contacts (job)
curl -X POST https://api.zernio.com/v2/broadcasts/BROADCAST_ID/recipient-imports \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"useSegment": true}'
# -> 202 broadcast_recipient_import job; result { added, skipped }

# 3a. Send now (job; result carries the delivery counters)
curl -X POST https://api.zernio.com/v2/broadcasts/BROADCAST_ID/send \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)"

# 3b. Or schedule
curl -X POST https://api.zernio.com/v2/broadcasts/BROADCAST_ID/schedule \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scheduledAt": "2026-12-15T09:00:00Z"}'
```

One-call version: `POST /v2/broadcasts` with `recipients` (`contactIds` or `phones`, up to 1,000) and `send: true` (answers `202` with the send job in `job`) or `scheduledAt`. If sending or scheduling is refused after creation (`402` without balance, `409 invalid_resource_state` without recipients), the broadcast stays a draft: find it with `GET /v2/broadcasts` and send or schedule it again.

## WhatsApp broadcasts

WhatsApp needs a pre-approved template: set `template` instead of `message`. `variableMapping` maps template positions to contact fields, resolved per recipient at send time:

```json
{
  "profileId": "PROFILE_ID",
  "accountId": "WA_ACCOUNT_ID",
  "platform": "whatsapp",
  "name": "May sale",
  "template": {
    "name": "may_sale_launch",
    "language": "en_US",
    "variableMapping": { "1": { "field": "name" } }
  }
}
```

`{"1": {"field": "name"}}` fills `{{1}}` with each contact's name (or "there" when it has none). `components` is optional; when sent, a parameter text of `"{{1}}"` is filled from position `"1"`, and an unmapped `{{n}}` answers `400`. Create templates with `/v2/channels/whatsapp/{accountId}/templates` (see `whatsapp.md`).

## Adding recipients

- `POST /v2/broadcasts/{broadcastId}/recipients`: `contactIds` **or** `phones` (one of the two), up to 1,000. Answers `{ "added": n, "skipped": n }`. Phone numbers are refused on an iMessage broadcast.
- `POST /v2/broadcasts/{broadcastId}/recipient-imports`: `useSegment: true` (the broadcast's `segmentFilters`) or a longer list, as a job.

Contacts are skipped when already on the list or when they have no channel for the broadcast's account.

## Listing recipients

Per-recipient delivery status: `pending`, `sent`, `delivered`, `read`, `failed`, `skipped`.

```bash
curl "https://api.zernio.com/v2/broadcasts/BROADCAST_ID/recipients?status=failed&limit=50" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Each recipient has `id`, `contactId`, `channelId`, `platformIdentifier`, `contactName`, `status`, `messageId`, timestamps (`sentAt`, `deliveredAt`, `readAt`), and on failure `error`, `errorCode`, `errorExplanation`; `skipReason` on skipped ones.
