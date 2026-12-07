# Contacts & Custom Fields

Zernio contacts are people you message on any DM-capable platform. Each contact can have multiple platform channels (Instagram DM, WhatsApp, Telegram, etc.), tags, and typed custom fields. Broadcasts and automations target contacts.

## Contacts

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/contacts` | List with search / filters (cursor) |
| POST   | `/v2/contacts` | Create, optionally with its first channel (`Idempotency-Key` required) |
| GET    | `/v2/contacts/{contactId}` | Get a contact |
| PATCH  | `/v2/contacts/{contactId}` | Partial update, including custom field values |
| DELETE | `/v2/contacts/{contactId}` | Permanent delete (removes channels too); answers `{ "id": "...", "deleted": true }` |
| GET    | `/v2/contacts/{contactId}/channels` | Channels of a contact |
| POST   | `/v2/contacts/imports` | Import up to 1,000 contacts (job, `Idempotency-Key` required) |

### List

```bash
curl "https://api.zernio.com/v2/contacts?profileId=PROFILE_ID&tags=vip&search=anna&limit=100" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Filters: `profileId`, `accountId` (contacts with a channel on that account; each item carries `channel`), `search` (part of name, email or company, at least 3 characters), `tags` (comma separated, any of them), `isSubscribed`. `include=total` adds `pagination.total`. v1's `platform`, `skip` and `filters.tags[]` facets are gone: filter by `accountId` instead of `platform`.

### Create (with channel in one call)

```bash
curl -X POST https://api.zernio.com/v2/contacts \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "profileId": "PROFILE_ID",
    "name": "Anna Smith",
    "email": "anna@example.com",
    "tags": ["vip", "newsletter"],
    "channel": {
      "accountId": "WA_ACCOUNT_ID",
      "platform": "whatsapp",
      "platformIdentifier": "+14155551234"
    }
  }'
```

```json
{
  "id": "CONTACT_ID",
  "profileId": "PROFILE_ID",
  "name": "Anna Smith",
  "email": "anna@example.com",
  "company": null,
  "avatarUrl": null,
  "tags": ["vip", "newsletter"],
  "isSubscribed": true,
  "isBlocked": false,
  "lastMessageSentAt": null,
  "lastMessageReceivedAt": null,
  "messagesSentCount": 0,
  "messagesReceivedCount": 0,
  "customFields": {},
  "notes": null,
  "createdAt": "2026-12-07T12:00:00.000Z",
  "updatedAt": "2026-12-07T12:00:00.000Z",
  "channel": { "id": "CHANNEL_ID", "platform": "whatsapp", "platformIdentifier": "+14155551234", "displayIdentifier": null }
}
```

Omit `channel` to create a contact without a messaging channel (`channel: null` in the answer). An identifier the account already holds for another contact answers `409 contact_identifier_taken`.

### Bulk import

```bash
curl -X POST https://api.zernio.com/v2/contacts/imports \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "profileId": "PROFILE_ID",
    "accountId": "WA_ACCOUNT_ID",
    "contacts": [
      { "name": "Alice", "platformIdentifier": "+14155551234", "tags": ["vip"] },
      { "name": "Bob",   "platformIdentifier": "+14155556789", "email": "bob@example.com" }
    ]
  }'
# -> 202 { "id": "JOB_ID", "type": "contact_import", "status": "queued", ... }
```

Max 1,000 per request. With `accountId` each row needs `platformIdentifier`. Without it, rows are contacts without a channel. Follow the job at `GET /v2/jobs/{jobId}`: `result.failed` lists rows not imported, by `index`, with `missing_platform_identifier`, `invalid_phone_number` or `import_failed`.

## Custom Fields

Typed fields you can attach to contacts. Types: `text`, `number`, `date`, `boolean`, `select`.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/contacts/fields` | List definitions (optional `profileId`) |
| POST   | `/v2/contacts/fields` | Create definition (`Idempotency-Key` required) |
| PATCH  | `/v2/contacts/fields/{fieldId}` | Update `name` / `options` (type is immutable) |
| DELETE | `/v2/contacts/fields/{fieldId}` | Delete definition and clear values on all contacts (job, `Idempotency-Key` required) |
| PATCH  | `/v2/contacts/{contactId}` | Set or clear values: `{"customFields": {"slug": value}}`, `null` clears |

### Define a field

```bash
# Plain text field
curl -X POST https://api.zernio.com/v2/contacts/fields \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"profileId": "PROFILE_ID", "name": "Job Title", "type": "text"}'

# Select (dropdown), requires options[]
curl -X POST https://api.zernio.com/v2/contacts/fields \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"profileId": "PROFILE_ID", "name": "Tier", "type": "select", "options": ["free", "pro", "enterprise"]}'
```

`slug` is generated from `name` when omitted (for example "Job Title" becomes `job_title`).

### Set / clear per-contact values

```bash
curl -X PATCH https://api.zernio.com/v2/contacts/CONTACT_ID \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"customFields": {"job_title": "Head of Marketing", "tier": null}}'
```

Slugs left out keep their value. The value must match the field's `type` (string for `text`, number for `number`, ISO date for `date`, boolean for `boolean`, one of `options[]` for `select`).

Custom field values appear on contacts as `customFields: { slug: value, ... }` and can drive automation variables (see `sequences.md`).
