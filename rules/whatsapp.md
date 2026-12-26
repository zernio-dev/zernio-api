# WhatsApp Business

WhatsApp-specific endpoints for the Business Cloud API: message templates, Flows, business profile, phone numbers, and group chats. Everyday messaging goes through `POST /v2/messages` (see `inbox.md`).

In v2 the WhatsApp account is in the path: `/v2/channels/whatsapp/{accountId}/...`.

## Templates

WhatsApp requires pre-approved templates for any message sent outside the 24h customer-service window. Templates are read live from the WhatsApp Cloud API.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/channels/whatsapp/{accountId}/templates` | List templates (cursor; filters `name`, `status`, `language`) |
| POST   | `/v2/channels/whatsapp/{accountId}/templates` | Create template, custom or from Meta's library (`Idempotency-Key` required) |
| GET    | `/v2/channels/whatsapp/{accountId}/templates/{templateId}` | One language variant |
| PATCH  | `/v2/channels/whatsapp/{accountId}/templates/{templateId}` | Update `components` and/or `messageSendTtlSeconds` |
| DELETE | `/v2/channels/whatsapp/{accountId}/templates/{templateId}` | Delete permanently |
| GET    | `/v2/channels/whatsapp/{accountId}/template-library/{name}` | A template from Meta's library |

`templateId` is Meta's id of one language variant (the id template webhooks carry), not the template name. To find a template by name, use `GET .../templates?name=...`.

### Create (custom), requires Meta review

Custom templates go to `PENDING`, then `APPROVED` or `REJECTED`.

```bash
curl -X POST https://api.zernio.com/v2/channels/whatsapp/ACCOUNT_ID/templates \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "order_confirmation",
    "category": "UTILITY",
    "language": "en_US",
    "components": [
      { "type": "body", "text": "Your order {{1}} has been confirmed. Expected delivery: {{2}}",
        "example": { "body_text": [["ORD-12345", "March 31"]] } },
      { "type": "footer", "text": "Thank you for your purchase" },
      { "type": "buttons", "buttons": [ { "type": "quick_reply", "text": "Track Order" } ] }
    ]
  }'
```

`name` must be `^[a-z][a-z0-9_]*$`. `category` is `AUTHENTICATION`, `MARKETING`, or `UTILITY`. `parameterFormat`: `positional` (`{{1}}`) or `named` (`{{customer_name}}`). The answer has `id`, `name`, `status`, `category`, `language`, `components`, `rejectedReason`, `qualityScore`.

### Create (library), pre-approved, no wait

Omit `components` and pass `libraryTemplateName` (v1's snake_case `library_template_*` fields are camelCase in v2):

```bash
curl -X POST https://api.zernio.com/v2/channels/whatsapp/ACCOUNT_ID/templates \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my_appointment_reminder",
    "category": "UTILITY",
    "language": "en_US",
    "libraryTemplateName": "appointment_reminder",
    "libraryTemplateButtonInputs": [
      { "type": "url", "url": { "base_url": "https://myapp.com/appointments/{{1}}" } }
    ]
  }'
```

Optional: `libraryTemplateBodyInputs`.

### Update

Only `components` and `messageSendTtlSeconds` can change; name, language and category cannot. Meta allows edits in `APPROVED`, `REJECTED` or `PAUSED`, an approved template at most once a day and 10 times in 30 days. A components change sends the variant back to review. The outcome arrives on the `whatsapp.template.status_updated` webhook (available in both v1 and v2).

## Flows

WhatsApp Flows are multi-screen native forms (lead capture, sign-up, surveys, appointments). Lifecycle: `DRAFT` → upload JSON → `PUBLISHED` → `DEPRECATED`.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/channels/whatsapp/{accountId}/flows` | List flows |
| POST   | `/v2/channels/whatsapp/{accountId}/flows` | Create a draft, optionally cloned (`Idempotency-Key` required) |
| GET    | `/v2/channels/whatsapp/{accountId}/flows/{flowId}` | Flow details |
| PATCH  | `/v2/channels/whatsapp/{accountId}/flows/{flowId}` | Update `name`, `categories`, `endpointUri`, `flowJson`, or `status` (`published`, `deprecated`) |
| DELETE | `/v2/channels/whatsapp/{accountId}/flows/{flowId}` | Delete a draft |
| GET    | `/v2/channels/whatsapp/{accountId}/flows/{flowId}/json` | Flow JSON asset + download URL |
| GET    | `/v2/channels/whatsapp/{accountId}/flows/{flowId}/preview` | Preview URL |
| GET    | `/v2/channels/whatsapp/{accountId}/flow-responses` | Responses received |
| POST   | `/v2/messages` with `flow` | Send a published flow |

**Flow categories:** `SIGN_UP`, `SIGN_IN`, `APPOINTMENT_BOOKING`, `LEAD_GENERATION`, `CONTACT_US`, `CUSTOMER_SUPPORT`, `SURVEY`, `OTHER`.

### Create + upload JSON + publish

```bash
# 1. Create draft
curl -X POST https://api.zernio.com/v2/channels/whatsapp/ACCOUNT_ID/flows \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"name": "lead_capture_form", "categories": ["LEAD_GENERATION"]}'

# 2. Upload Flow JSON (screens + components, see Meta docs)
curl -X PATCH https://api.zernio.com/v2/channels/whatsapp/ACCOUNT_ID/flows/FLOW_ID \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"flowJson": {"version": "6.0", "screens": [ ... ]}}'

# 3. Publish (irreversible)
curl -X PATCH https://api.zernio.com/v2/channels/whatsapp/ACCOUNT_ID/flows/FLOW_ID \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"status": "published"}'
```

`flowJson` takes a JSON object or a string. Meta validates it and the answer lists `validationErrors`. `status` is applied after the other changes in the same call. See https://developers.facebook.com/docs/whatsapp/flows/reference/flowjson.

**Published flows are immutable.** To change one, create a new flow with `cloneFlowId` (and `asVersion: true` to make it the next version of the same lineage).

### Send a flow

```bash
curl -X POST https://api.zernio.com/v2/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "accountId": "ACCOUNT_ID",
    "to": "+14155551234",
    "flow": {
      "flowId": "FLOW_ID",
      "cta": "Get a Quote",
      "body": "Fill out this quick form to get a personalized quote.",
      "action": "navigate",
      "actionPayload": { "screen": "LEAD_FORM" }
    }
  }'
```

- `action`: `navigate` (default, opens `actionPayload.screen`) or `data_exchange` (asks your flow endpoint for the first screen).
- `token`: generated as `<flowId>:<uuid>` when omitted; it comes back on the flow response.
- `draft: true` sends an unpublished draft flow, for testing.
- `flow` is sent alone, without other content fields.

Read responses with `GET /v2/channels/whatsapp/{accountId}/flow-responses`.

## Business Profile

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/channels/whatsapp/{accountId}/business-profile` | Profile (about, address, description, email, websites, vertical, picture); `include=displayName,username` |
| PATCH  | `/v2/channels/whatsapp/{accountId}/business-profile` | Partial update, picture (`photoUrl`), display name, username |

```bash
curl -X PATCH https://api.zernio.com/v2/channels/whatsapp/ACCOUNT_ID/business-profile \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"about": "We reply within an hour", "websites": ["https://example.com"], "photoUrl": "https://example.com/logo.png"}'
```

**Limits:** `about` 139 characters (cannot be cleared), `description` 512 characters, max 2 `websites`, `photoUrl` a public JPEG or PNG under 5 MB. `null` clears `address`, `description`, `email`, `vertical`; `[]` clears `websites`.

`displayName` requests a new display name: Meta reviews it, and `displayName.pendingName` (with `include=displayName`) shows it until then.

## Phone Numbers

Zernio sells phone numbers with WhatsApp connected by default.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/phone-numbers` | List (cursor; `status`, `profileId` filters) |
| POST   | `/v2/phone-numbers` | Buy a number (`Idempotency-Key` required) |
| GET    | `/v2/phone-numbers/{phoneNumberId}` | Poll provisioning status |
| DELETE | `/v2/phone-numbers/{phoneNumberId}` | Release (disconnects the WhatsApp account, stops billing; cannot be undone) |

```bash
curl -X POST https://api.zernio.com/v2/phone-numbers \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"profileId": "PROFILE_ID", "country": "US"}'
# -> { "outcome": "purchased", "phoneNumber": { "id": "...", "phoneNumber": "+1...", "status": "provisioning", ... }, "documents": null }
```

- Needs usage-based billing and a payment method; the number is billed monthly on the usage invoice. Your plan sets how many numbers you can hold.
- `outcome`: `purchased`, `in_progress`, `already_purchased`, or `documents_required` (the country needs end user documents first; nothing is ordered).
- Options: `numberType`, `areaCode`, `phoneNumber` (from `GET /v2/phone-numbers/search`), `connectWhatsApp: false` (calls and SMS only), `allowMultiple` (a second purchase within 10 minutes).
- **Statuses:** `pending_payment`, `provisioning`, `verifying`, `pending_regulatory`, `regulatory_declined`, `active`, `suspended`, `releasing`, `released`.

Move the WhatsApp account ID from the query on `GET /v1/whatsapp/pricing-analytics` into the path on `GET /v2/channels/whatsapp/{accountId}/pricing-analytics`. Pass `start` and `end` as ISO dates and `granularity` as `HALF_HOUR`, `DAILY` or `MONTHLY`. Limit `HALF_HOUR` to 31 days.

## Group Chats

Actual WhatsApp group conversations (not Zernio contact groups). Cloud API numbers only, not Coexistence numbers.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/channels/whatsapp/{accountId}/groups` | List active groups (cursor) |
| POST   | `/v2/channels/whatsapp/{accountId}/groups` | Create group (`subject`, `description`, `joinApprovalMode`); answers `id` and `inviteLink` |
| GET    | `/v2/channels/whatsapp/{accountId}/groups/{groupId}` | Info: subject, description, participants, settings |
| PATCH  | `/v2/channels/whatsapp/{accountId}/groups/{groupId}` | Update `subject`, `description`, `joinApprovalMode` |
| DELETE | `/v2/channels/whatsapp/{accountId}/groups/{groupId}` | Delete group and remove all participants |
| POST   | `/v2/channels/whatsapp/{accountId}/groups/{groupId}/participants` | Add participants (`phoneNumbers`, E.164) |
| DELETE | `/v2/channels/whatsapp/{accountId}/groups/{groupId}/participants` | Remove participants (`phoneNumbers`) |
| POST   | `/v2/channels/whatsapp/{accountId}/groups/{groupId}/invite-links` | Rotate invite link (revokes the previous one) |
| GET    | `/v2/channels/whatsapp/{accountId}/groups/{groupId}/join-requests` | Pending requests (`approval_required` mode only) |
| POST   | `/v2/channels/whatsapp/{accountId}/groups/{groupId}/join-requests` | Approve requests (`phoneNumbers`) |
| DELETE | `/v2/channels/whatsapp/{accountId}/groups/{groupId}/join-requests` | Reject requests (`phoneNumbers`) |

**Limits:** `subject` 128 characters, `description` 2048 characters, up to 8 participants per add request.
**`joinApprovalMode`:** `approval_required` (an admin approves each join via the invite link) or `auto_approve`.

## Other WhatsApp Operations

Also under `/v2/channels/whatsapp/{accountId}/`: `blocked-users`, `commerce-settings`, `catalogs`, `conversational-automation`, `calling`, `registration`, `verification-code`, `media/{mediaId}`, `events`. Search them with `GET /v2/operations?q=whatsapp`.
