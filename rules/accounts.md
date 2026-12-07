# Accounts API

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v2/accounts` | List accounts (cursor) |
| `GET` | `/v2/accounts/{accountId}` | Get account |
| `PATCH` | `/v2/accounts/{accountId}` | Update display name, username override, `xCapabilities`, `metaAdsSyncEnabled` |
| `DELETE` | `/v2/accounts/{accountId}` | Disconnect account (job, `Idempotency-Key` required, `purge=true` skips the grace window) |
| `GET` | `/v2/account-health` | Stored health of all accounts (cursor) |
| `GET` | `/v2/accounts/{accountId}/health` | Health of one account |
| `POST` | `/v2/accounts/{accountId}/health-checks` | Check one account live at its platform |
| `GET` | `/v2/metrics/accounts` | Follower and account metrics (see `analytics.md`) |

## Platform-Specific Account Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v2/accounts/{accountId}/destinations` | Where the account can publish: Facebook Pages, Google Business locations, Pinterest boards, LinkedIn organizations (plus `personal`), YouTube playlists, Discord channels. `refresh=true` re-reads Facebook and LinkedIn; `search` filters Google Business locations |
| `PATCH` | `/v2/accounts/{accountId}/destinations/default` | Pick the default destination: Facebook Page, Google Business location (with `googleAccountId`), LinkedIn organization or `personal`, Pinterest board, Discord channel |
| `GET` | `/v2/accounts/{accountId}/publishing-limits` | Instagram publishing quota, or TikTok creator info (privacy levels, limits, commercial options; `mediaType=photo` for photo posts) |
| `GET` | `/v2/accounts/{accountId}/settings` | Stored settings (Discord and Slack identity, Bluesky languages, Stripe, Paddle, Whop, Chargebee, Salesforce, HubSpot, LeadConnector, Shopify, WordPress) |
| `PATCH` | `/v2/accounts/{accountId}/settings` | Change them (`platform` must match the account) |
| `GET` | `/v2/accounts/{accountId}/profile-lookups` | Look up a profile: LinkedIn mention URNs, Instagram business discovery |
| `GET` | `/v2/accounts/{accountId}/posts/{postId}/reactions` | Reactions of a Facebook or LinkedIn post |
| `GET` | `/v2/reviews?accountId=...` | Google Business reviews (see `gmb.md`) |
| `GET` | `/v2/tracking/destinations` | Conversion destinations (Meta pixels, Google conversion actions, ...; see `ads.md`) |

### Destinations (pages, boards, organizations, locations, channels)

```bash
curl "https://api.zernio.com/v2/accounts/ACCOUNT_ID/destinations" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

```json
{
  "data": [
    { "kind": "board", "id": "1234567890", "name": "Recipes", "isDefault": true },
    { "kind": "board", "id": "1234567891", "name": "Travel", "isDefault": false }
  ],
  "pagination": { "nextCursor": null, "hasMore": false }
}
```

`kind` is `page`, `location`, `board`, `organization`, `member` (LinkedIn `id: "personal"`), `playlist` or `channel` (Discord, with `type` 0 text, 5 announcement, 15 forum). Set the default:

```bash
curl -X PATCH "https://api.zernio.com/v2/accounts/ACCOUNT_ID/destinations/default" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "1234567891"}'
# -> { "id": "1234567891", "name": "Travel" }
```

Facebook, Google Business, LinkedIn and Discord accounts take the new destination as their identity (name, picture, platform id). Pinterest keeps it as the fallback board. YouTube has no default.

### TikTok Creator Info / Instagram Quota

Read TikTok's creator settings before posting, to fill `platformOptions` (allowed privacy levels, whether duet or stitch is off, longest video):

```bash
curl "https://api.zernio.com/v2/accounts/ACCOUNT_ID/publishing-limits" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

On an Instagram account the same call returns the 24-hour publishing quota (`quotaUsage`, `quotaTotal`).

### Discord / Slack Identity

```bash
# Current settings
curl "https://api.zernio.com/v2/accounts/ACCOUNT_ID/settings" \
  -H "Authorization: Bearer YOUR_API_KEY"

# Change the default webhook display name / avatar
curl -X PATCH "https://api.zernio.com/v2/accounts/ACCOUNT_ID/settings" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform": "discord", "webhookUsername": "My Brand", "webhookAvatarUrl": "https://example.com/logo.png"}'

# Move the account to another channel of the same server: pick one from /destinations
curl -X PATCH "https://api.zernio.com/v2/accounts/ACCOUNT_ID/destinations/default" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "9999999999999999999"}'
```

A post can still override the identity with `platformOptions.webhookUsername` / `webhookAvatarUrl`.

### Chat config

Per-account configuration for bot-like surfaces (Facebook Messenger persistent menu, Instagram ice breakers, Telegram commands) lives in `inbox.md`.

## List Accounts

```bash
curl "https://api.zernio.com/v2/accounts?profileId=PROFILE_ID&limit=50" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

```json
{
  "data": [
    {
      "id": "ACCOUNT_ID",
      "platform": "instagram",
      "profileId": "PROFILE_ID",
      "platformUserId": "17841400000000000",
      "username": "mybrand",
      "displayName": "My Brand",
      "profilePicture": "https://...",
      "profileUrl": "https://instagram.com/mybrand",
      "status": "connected",
      "platformStatus": "active",
      "parentAccountId": null,
      "createdAt": "2026-11-01T10:00:00.000Z",
      "updatedAt": "2026-12-01T10:00:00.000Z"
    }
  ],
  "pagination": { "nextCursor": null, "hasMore": false }
}
```

Filters: `profileId`, `platform`, `status` (`connected` or `disconnected`, only with `profileId`), `includeOverLimit=true`. `include=metadata,adsStatus,inboundActivity,capabilities` adds those fields.

## Account Health Check

```bash
curl "https://api.zernio.com/v2/account-health?include=summary" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Each item has `status` (`healthy`, `warning`, `error`), `needsReconnect`, `canPost`, `canFetchAnalytics`, `tokenValid`, `tokenExpiresAt` and `issues`. Nothing is read live; `POST /v2/accounts/{accountId}/health-checks` checks one account at its platform now. An account the platform restricted or banned is `error` with `needsReconnect: false` (reconnecting does not lift it).

## Disconnect an Account

```bash
curl -X DELETE "https://api.zernio.com/v2/accounts/ACCOUNT_ID" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)"
# -> 202 with an account_disconnect job; result.gracePeriodEndsAt
```

The account is kept for a grace window (1 hour in general, longer for WhatsApp numbers). Reconnecting it within the window restores the same `accountId` and its scheduled posts.

## Account Groups

See `account-groups.md`.

## Not in v2

Reddit subreddit and flair helpers (`/v1/accounts/{accountId}/reddit-subreddits`, `/v1/accounts/{accountId}/reddit-flairs`) have no v2 operation: organic Reddit is unavailable (v1 answers `503 PLATFORM_DISABLED`).
