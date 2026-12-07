# Queue API

Queues belong to a profile. Each queue has weekly `slots` in its `timezone`; a profile has one default queue (`isDefault`).

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v2/profiles/{profileId}/queues` | List the queues of a profile (cursor) |
| `POST` | `/v2/profiles/{profileId}/queues` | Create a queue (`Idempotency-Key` required) |
| `PATCH` | `/v2/profiles/{profileId}/queues/{queueId}` | Update a queue's name, slots, timezone, `active`, or make it the default (`isDefault: true`) |
| `DELETE` | `/v2/profiles/{profileId}/queues/{queueId}` | Delete a queue, keeping its posts at their times (job, `Idempotency-Key` required) |
| `GET` | `/v2/profiles/{profileId}/queues/{queueId}/slots` | Preview the upcoming slots (`count` up to 100) |
| `GET` | `/v2/profiles/{profileId}/queues/{queueId}/slots/next` | Next free slot |

## Add Post to Queue

```bash
curl -X POST https://api.zernio.com/v2/posts \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Queued post",
    "platforms": [{ "platform": "twitter", "accountId": "ACCOUNT_ID" }],
    "queuedFromProfile": "PROFILE_ID"
  }'
```

`queuedFromProfile` takes the next free slot of the profile's default queue; add `"queueId": "QUEUE_ID"` to use another queue.

## List Queues

```bash
curl "https://api.zernio.com/v2/profiles/PROFILE_ID/queues" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

```json
{
  "data": [
    {
      "id": "QUEUE_ID",
      "profileId": "PROFILE_ID",
      "name": "Weekdays",
      "description": null,
      "timezone": "America/New_York",
      "slots": [{ "dayOfWeek": 1, "time": "09:00" }],
      "active": true,
      "isDefault": true,
      "createdAt": "2026-12-01T10:00:00.000Z",
      "updatedAt": "2026-12-01T10:00:00.000Z"
    }
  ],
  "pagination": { "nextCursor": null, "hasMore": false }
}
```

## Preview Upcoming Slots

```bash
curl "https://api.zernio.com/v2/profiles/PROFILE_ID/queues/QUEUE_ID/slots?count=10" \
  -H "Authorization: Bearer YOUR_API_KEY"
# -> { "queueId": "QUEUE_ID", "timezone": "America/New_York", "slots": ["2026-12-08T14:00:00.000Z", ...] }
```

## Get Next Slot

```bash
curl "https://api.zernio.com/v2/profiles/PROFILE_ID/queues/QUEUE_ID/slots/next" \
  -H "Authorization: Bearer YOUR_API_KEY"
# -> { "queueId": "QUEUE_ID", "timezone": "America/New_York", "slot": "2026-12-08T14:00:00.000Z" }
```

## Create / Configure Queue Slots

```bash
curl -X POST https://api.zernio.com/v2/profiles/PROFILE_ID/queues \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Weekdays",
    "timezone": "America/New_York",
    "slots": [
      { "dayOfWeek": 1, "time": "09:00" },
      { "dayOfWeek": 1, "time": "12:00" },
      { "dayOfWeek": 1, "time": "18:00" }
    ]
  }'

curl -X PATCH https://api.zernio.com/v2/profiles/PROFILE_ID/queues/QUEUE_ID \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slots": [{ "dayOfWeek": 2, "time": "10:00" }]}'
```

- `dayOfWeek`: 0-6 (0=Sunday, 6=Saturday)
- `time`: 24-hour format "HH:mm"
- After changing slots, move already queued posts onto the new slots with `POST /v2/post-jobs` and `{"type": "queue_reshuffle", "profileId": "PROFILE_ID", "queueId": "QUEUE_ID"}` (`Idempotency-Key` required).
