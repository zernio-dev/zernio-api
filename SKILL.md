---
name: zernio-api
description: Official Zernio API reference (API v2) for scheduling posts across 18 social and messaging platforms, running paid ads on 9 ad networks, and sending server-side conversions. Covers authentication, endpoints, webhooks, ads, conversions, automations, and platform-specific features. Use when building with the Zernio Social Media Scheduling API.
---

# Zernio API Reference (v2)

Schedule posts across 18 social and messaging platforms and run paid ads on 9 ad networks with a single API.

**Base URL:** `https://api.zernio.com/v2`

**Spec:** [zernio.com/openapi-v2.json](https://zernio.com/openapi-v2.json) (paths in the spec are relative to the base URL: the spec's `/posts` is `https://api.zernio.com/v2/posts`). `GET /v2/operations?q=...` searches every operation.

**Docs:** [docs.zernio.com/v2](https://docs.zernio.com/v2)

**[API v1](https://zernio.com/openapi.json)** (`https://zernio.com/api/v1`) is deprecated and supported until March 7, 2027. New features ship only in v2. The same API key works on both. For new integrations, look up the operation and required fields in the [v2 spec](https://zernio.com/openapi-v2.json).

## Quick Start

```bash
# 1. Create a profile (writes that require it take an Idempotency-Key)
curl -X POST https://api.zernio.com/v2/profiles \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"name": "My Brand"}'
# -> 201 {"id": "PROFILE_ID", "name": "My Brand", ...}

# 2. Connect an account: send the user to authUrl, then poll the connection
curl -X POST https://api.zernio.com/v2/connections \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform": "twitter", "profileId": "PROFILE_ID", "redirectUrl": "https://myapp.com/connected"}'
# -> 201 {"id": "CONNECTION_ID", "status": "awaiting_authorization", "authUrl": "https://...", ...}

# 3. Publish now (answers 202 with the post; follow the job at Location)
curl -X POST https://api.zernio.com/v2/posts \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"content": "Hello!", "platforms": [{"platform": "twitter", "accountId": "ACCOUNT_ID"}], "publishNow": true}'
```

## v2 conventions (read first)

- **Ids** are `id` (never `_id`).
- **Lists** answer `{ "data": [...], "pagination": { "nextCursor": "...", "hasMore": true } }`. Send `nextCursor` back as `cursor`, with the same query, until `hasMore` is false. `limit` defaults to 50 on most lists, at most 100. There is no `page` or `offset`.
- **Single resources** come back directly (no `{ "post": {...} }` wrapper).
- **Errors** are always `{ "error": { "code", "type", "message", "param", "issues", "requestId", "retryable", "docUrl" } }`. Branch on `error.code`, retry only when `error.retryable` is true. See [rules/errors.md](rules/errors.md).
- **Strict inputs:** an unknown field answers `400 unknown_field`, and `error.accepted` lists the fields the operation takes.
- **Idempotency:** a write that declares the `Idempotency-Key` header refuses a call without it (`400 missing_required_field`). Send a new key per request and the same key on its retries.
- **Jobs:** slow work answers `202` with a job (or, for posts due now, the post plus `Location: /v2/jobs/{jobId}`). Poll `GET /v2/jobs/{jobId}` until `status` is `succeeded` or `failed` (other states: `queued`, `running`).
- **Dry runs** are sibling `/validations` operations, such as `POST /v2/posts/validations`.

## Rule Files

Read individual rule files for detailed documentation.

**Publishing & core:**

- [rules/authentication.md](rules/authentication.md) - API key, base URL, verify a key, core concepts
- [rules/posts.md](rules/posts.md) - Create, schedule, retry, edit, delete from the platform, bulk upload
- [rules/platforms.md](rules/platforms.md) - Per-platform `platformOptions`
- [rules/media.md](rules/media.md) - Uploads, validations, supported formats, platform limits
- [rules/queue.md](rules/queue.md) - Queues and slots per profile

**Accounts & connections:**

- [rules/accounts.md](rules/accounts.md) - Accounts, health, settings, destinations, per-platform helpers
- [rules/account-groups.md](rules/account-groups.md) - Group accounts for bulk operations
- [rules/connect.md](rules/connect.md) - `POST /v2/connections`: OAuth, credentials, selections, ads connections

**Paid ads:**

- [rules/ads.md](rules/ads.md) - Ads, boosts, campaigns, audiences, analytics, conversions (9 ad networks)
- [rules/fix-conversion-tracking.md](rules/fix-conversion-tracking.md) - Recipe: scan a site's conversion tracking, install the Zernio site tag, serve it from the site's domain, forward server-side, verify, rescan

**Messaging & engagement:**

- [rules/inbox.md](rules/inbox.md) - DMs, comments, reviews, private replies
- [rules/whatsapp.md](rules/whatsapp.md) - Templates, Flows, business profile, phone numbers, groups
- [rules/contacts.md](rules/contacts.md) - Contacts, imports, custom fields
- [rules/broadcasts.md](rules/broadcasts.md) - Send a single message to many contacts
- [rules/sequences.md](rules/sequences.md) - `/v2/automations` (sequences, comment-to-DM and every other kind)
- [rules/twitter-actions.md](rules/twitter-actions.md) - Retweet, bookmark, follow

**Analytics & reporting:**

- [rules/analytics.md](rules/analytics.md) - Post and account metrics, demographics, best time, Google Business performance
- [rules/webhooks.md](rules/webhooks.md) - Configure webhooks, verify signatures, events

**Google Business management:**

- [rules/gmb.md](rules/gmb.md) - Reviews, location details, attributes, services, food menus, photos, action links

**Tools:**

- [rules/tools.md](rules/tools.md) - Post and media validations

**Admin:**

- [rules/users.md](rules/users.md) - Team members and invites
- [rules/api-keys.md](rules/api-keys.md) - API key lifecycle (create, list, revoke)
- [rules/errors.md](rules/errors.md) - Error body, codes, rate limits, logs, usage
- [rules/sdks.md](rules/sdks.md) - SDKs and direct API usage

## Supported Platforms

**Posting (15):** Instagram, TikTok, X, LinkedIn, Facebook, YouTube, Threads, Pinterest, Bluesky, Google Business, Snapchat, WhatsApp, Telegram, Discord, Slack

**Messaging only:** iMessage, LINE, WeChat

**Ads (9):** Meta (Facebook + Instagram), Google Ads, TikTok Ads, LinkedIn Ads, Pinterest Ads, X Ads, Reddit Ads, OpenAI Ads, Microsoft Ads

**Conversions (18 destinations):** the 9 ad networks plus Snapchat, The Trade Desk, Amazon Ads, AppLovin, GA4, Klaviyo, Attentive, Impact, Awin

---

*[Zernio](https://zernio.com) - Social Media Scheduling API for Developers*
