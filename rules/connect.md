# Connect API

Every connection in v2 starts with one operation, `POST /v2/connections`. `platform` decides what else the body needs, and the answer is a connection whose `status` says what happens next.

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v2/connections` | Start a connection (OAuth, credentials, ads, Telegram, Bluesky, WhatsApp, CRMs, conversion destinations) |
| `GET` | `/v2/connections/{connectionId}` | Read its state (poll after sending the user to `authUrl`) |
| `POST` | `/v2/connections/{connectionId}/complete` | Connect the options picked on a connection `awaiting_selection` (`optionIds`, up to 25) |
| `POST` | `/v2/connections/{connectionId}/code` | Finish a login you intercepted yourself (native app, web view): send `code` and `state` |
| `GET` | `/v2/accounts` | The connected accounts (see `accounts.md`) |

These v2 calls replace `GET /v1/connect/{platform}`, `POST /v1/connect/{platform}`, `GET /v1/connect/{platform}/ads`, `/v1/connect/*/credentials`, `/v1/connect/telegram`, `/v1/connect/pending-data` and every `/v1/connect/{platform}/select-*` route.

## The Connection Object

```json
{
  "id": "CONNECTION_ID",
  "platform": "facebook",
  "profileId": "PROFILE_ID",
  "status": "awaiting_selection",
  "accountIds": [],
  "options": [
    { "id": "1234567890", "name": "My Page", "kind": "page", "detail": null }
  ],
  "error": null,
  "createdAt": "2026-12-07T12:00:00.000Z",
  "expiresAt": "2026-12-07T12:30:00.000Z"
}
```

| `status` | Meaning | Next step |
|----------|---------|-----------|
| `awaiting_authorization` | OAuth platforms: the answer carries `authUrl` | Send the user to `authUrl`, then `GET /v2/connections/{connectionId}` |
| `awaiting_selection` | The login can reach several pages, locations, organizations, boards, profiles, channels, numbers, properties or sites (always for Slack and Discord) | `POST /v2/connections/{connectionId}/complete` with `optionIds` |
| `connected` | Done: `accountIds` lists the new accounts | Read them at `GET /v2/accounts/{accountId}` |
| `failed` | `error.code` and `error.message` say why | |
| `expired` | Still waiting for the user after `expiresAt` | Start again |

`options[].kind` is `location`, `member`, `organization`, `page`, `profile`, `board`, `channel`, `phone_number`, `property` or `site`.

## OAuth Flow (most platforms)

```bash
# 1. Start
curl -X POST https://api.zernio.com/v2/connections \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform": "twitter", "profileId": "PROFILE_ID", "redirectUrl": "https://yourapp.com/callback"}'
# -> 201 { "id": "CONNECTION_ID", "status": "awaiting_authorization", "authUrl": "https://...", ... }

# 2. Redirect the user to authUrl. They land on redirectUrl with connected, accountId and username
#    (or error and error_message) added to it.

# 3. Read how it ended
curl "https://api.zernio.com/v2/connections/CONNECTION_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

OAuth `platform` values: `tiktok`, `youtube`, `twitter`, `threads`, `linkedin`, `facebook`, `snapchat`, `pinterest`, `discord`, `instagram`, `googlebusiness`, `slack`, `whatsapp`, `google` and `microsoft` (mailboxes, `scopes` required), and `googleanalytics`, `googlesearchconsole`, `campaignmanager360`, `googletagmanager`, `amazonads`, `hubspot`, `stripe`, `wix`, `salesforce`, `gohighlevel`.

Optional fields: `reconnectAccountId` (connect an existing account again), `oauthAppId` (run the login on your own OAuth app), `scopes` (`posting`, `analytics`, `comments`, `messaging`, `ads`, ...). Instagram takes `loginMethod` (`instagram_login` or `facebook_login`).

### Selection step (Facebook Pages, LinkedIn organizations, Google Business locations, Pinterest boards, Snapchat profiles, Slack and Discord channels, WhatsApp numbers, ...)

```bash
# The connection reads awaiting_selection with options
curl "https://api.zernio.com/v2/connections/CONNECTION_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"

# Connect the ones the user picked (one account per option)
curl -X POST "https://api.zernio.com/v2/connections/CONNECTION_ID/complete" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"optionIds": ["1234567890"]}'
# -> { "status": "connected", "accountIds": ["ACCOUNT_ID"], ... }
```

This replaces v1's headless mode (`headless=true`, `pendingDataToken`, `X-Connect-Token` and the `select-*` routes): build your own picker from `options`.

### Intercepted login (native apps, web views)

If you catch the redirect of `authUrl` yourself, send its `code` and `state` unchanged:

```bash
curl -X POST "https://api.zernio.com/v2/connections/CONNECTION_ID/code" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "AUTH_CODE", "state": "STATE"}'
```

## Bluesky (App Password)

```bash
curl -X POST https://api.zernio.com/v2/connections \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "platform": "bluesky",
    "profileId": "PROFILE_ID",
    "identifier": "user.bsky.social",
    "appPassword": "xxxx-xxxx-xxxx-xxxx"
  }'
# -> 201 { "status": "connected", "accountIds": ["ACCOUNT_ID"], ... }
```

## Telegram

Add the Zernio bot as an admin of your channel or group, then connect it by chat id or `@username`:

```bash
curl -X POST https://api.zernio.com/v2/connections \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform": "telegram", "profileId": "PROFILE_ID", "chatId": "-1001234567890"}'
```

v1's access-code flow (`GET` and `PATCH /v1/connect/telegram`) has no v2 equivalent: use the chat id.

## WhatsApp

Either OAuth (`{"platform": "whatsapp", "profileId": "...", "redirectUrl": "..."}`), your own Cloud API credentials (`accessToken`, `wabaId`, `phoneNumberId`, optional `pin`), or the `code` from Embedded Signup run on your page (with `isCoexistence` and `expectedPhoneNumber`). Connecting with your own token moves that WABA's webhook delivery to Zernio. See `whatsapp.md`.

## Connecting Ads

Ads connections are also `POST /v2/connections`, with the ads platform value. They need the Ads add-on (`403` without it).

- **Meta, LinkedIn, Pinterest** (`metaads`, `linkedinads`, `pinterestads`): use the login of the profile's posting account, no redirect. Optional `accountId` (the posting account), `adAccountIds` (up to 25). When that login cannot reach ads the answer is `409 reconnect_required`, naming the account to reconnect. Meta also takes `loginMode: "business"` (Facebook Login for Business, with `redirectUrl`, `pageId`, `permissionLevel`).
- **TikTok, X** (`tiktokads`, `xads`): their own marketing-API login, `redirectUrl` required. X Ads requires `accountId` (the X posting account); TikTok Ads takes it optionally.
- **Google, Reddit, Microsoft** (`googleads`, `redditads`, `microsoftads`): standalone login, `redirectUrl` required, optional `adAccountIds`.
- **Key-based**: `openaiads` (`apiKey` from ChatGPT Ads Manager), `snapchatads` (OAuth with `redirectUrl`, or `accessToken` and `pixelId` for conversions only), and the conversion destinations (`klaviyo`, `attentive`, `impact`, `awin`, `tradedeskads`, ...).
- `access: "ads_read"` (TikTok, X, Google, Microsoft, Snapchat, Amazon) stores a read-only connection: Zernio refuses its ad writes.

```bash
# Meta Ads from the profile's Facebook or Instagram login
curl -X POST https://api.zernio.com/v2/connections \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform": "metaads", "profileId": "PROFILE_ID"}'

# TikTok Ads (separate login)
curl -X POST https://api.zernio.com/v2/connections \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform": "tiktokads", "profileId": "PROFILE_ID", "accountId": "TIKTOK_POSTING_ACCOUNT_ID", "redirectUrl": "https://yourapp.com/callback"}'

# Google Ads (standalone)
curl -X POST https://api.zernio.com/v2/connections \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform": "googleads", "profileId": "PROFILE_ID", "redirectUrl": "https://yourapp.com/callback"}'
```

Ads accounts appear in `GET /v2/accounts` with the ads platform values (`metaads`, `googleads`, `tiktokads`, `linkedinads`, `pinterestads`, `xads`, `redditads`, `openaiads`, `microsoftads`, plus `snapchatads`). See `ads.md` for using them.

## HighLevel (CRM)

`{"platform": "gohighlevel", "profileId": "...", "redirectUrl": "..."}` returns an `authUrl`, or install the Zernio app from the HighLevel marketplace (an agency can bulk-install across sub-accounts). Each connected account (`platform: "gohighlevel"`) is one sub-account. Once connected:

- CRM events become server-side conversions (`source: "gohighlevel"`): inbound contacts as `Lead`, opportunities as `QualifiedLead`, won deals and paid invoices or orders as `Purchase`, bookings as `Schedule`, forwarded to the ad networks when forwarding is on.
- The CRM API reads and writes the sub-account, with the same requests as HubSpot and Salesforce: `GET` and `POST /v2/crms/{accountId}/contacts`, `GET` and `PATCH /v2/crms/{accountId}/contacts/{contactId}`, `POST /v2/crms/{accountId}/contacts/{contactId}/activities`, `GET /v2/crms/{accountId}/deals`, `GET` and `PATCH /v2/crms/{accountId}/deals/{dealId}`, `GET /v2/crms/{accountId}/owners`.

Docs: https://docs.zernio.com/platforms/gohighlevel

## Other Connection Settings

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET`, `POST` | `/v2/connections/oauth-apps` | Your own OAuth apps (login under your brand) |
| `GET`, `POST` | `/v2/connections/domains` | Custom domains for the connect pages |
| `GET`, `PATCH` | `/v2/connections/settings` | Connect welcome screen |
| `GET`, `POST` | `/v2/connections/invites` | Invite someone else to connect an account |

## Supported Platforms

| Platform | How it connects |
|----------|-----------------|
| X (`twitter`), Instagram, Facebook, LinkedIn, TikTok, YouTube, Pinterest, Threads, Snapchat, Discord, Slack | OAuth (`awaiting_authorization`), then a selection where the platform needs one |
| Google Business | OAuth, then location selection (or `fromAccountId` + `locationId` with a Google login the team already has) |
| Bluesky | App password (`identifier`, `appPassword`) |
| Telegram | `chatId` of a channel or group where the Zernio bot is admin |
| WhatsApp | OAuth, credentials, or Embedded Signup `code` |
| LINE, WeChat | Credentials |
| Snapchat (organic) | Closed beta, gated behind approval |
| Reddit (organic) | Not available |
