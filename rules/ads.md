# Ads

Create and manage paid ad campaigns across 9 ad networks (Meta, Google, TikTok, LinkedIn, Pinterest, X, Reddit, OpenAI, Microsoft) from the same API used for organic posts.

**`platform` values:** `facebook`, `instagram`, `tiktok`, `linkedin`, `pinterest`, `google`, `twitter`, `reddit`, `openai`, `microsoft`

**Requires the Ads add-on.** Endpoints return `403 Ads add-on required` without it.

In v2 everything runs on a Zernio ad account id: list them with `GET /v2/ad-accounts` (each item's `id`, next to `platformAdAccountId` such as `act_123`). Ads, campaigns and ad sets also have Zernio ids (`adId`, `campaignId`, `adSetId`). When several ads connections reach the same ad account, add `connectionId` (a `409 ambiguous_account` lists them).

Creates, boosts and bulk status changes run as jobs (`202`, `Idempotency-Key` required). Most ad writes take `stage=true` to store the write as an ad change to confirm later (`/v2/ads/changes`).

## Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/ad-accounts` | List ad accounts (Zernio `id` + `platformAdAccountId`) |
| GET    | `/v2/ad-accounts/{adAccountId}/ads` | List ads (cursor; `include=metrics`) |
| GET    | `/v2/ads/{adId}` | Get a single ad (`include=details,post`; metrics via `/v2/metrics/ads`) |
| PATCH  | `/v2/ads/{adId}` | Update status, budget, name, targeting, creative |
| DELETE | `/v2/ads/{adId}` | Delete the ad on its network, mark it `cancelled` |
| GET    | `/v2/metrics/ads?adId=...` | Ad metrics: summary, daily series, live breakdowns |
| GET    | `/v2/ad-accounts/{adAccountId}/campaigns` | Campaigns with metrics; `include=adSets,ads` for the full tree |
| PATCH  | `/v2/campaigns/{campaignId}` | Update a campaign (status, name, budget, bidding) |
| POST   | `/v2/campaigns/status-changes` | Pause / activate up to 50 campaigns (job) |
| POST   | `/v2/ad-accounts/{adAccountId}/boosts` | Promote an existing published post into a paid campaign (job) |
| POST   | `/v2/ad-accounts/{adAccountId}/ads` | Create an ad from scratch (headline, body, link, media) (job) |
| GET    | `/v2/ad-accounts/{adAccountId}/targeting/search` | Search targeting options (`dimension=interest`, `geo`, ...) |
| GET    | `/v2/ad-accounts/{adAccountId}/audiences` | List custom audiences |
| POST   | `/v2/ad-accounts/{adAccountId}/audiences` | Create an audience (customer list, website, lookalike, engagement, ...) |
| GET    | `/v2/audiences/{audienceId}` | Audience details |
| DELETE | `/v2/audiences/{audienceId}` | Delete audience from the platform + Zernio |
| POST   | `/v2/audiences/{audienceId}/users` | Upload users to a `customer_list` audience |
| GET    | `/v2/tracking/destinations?adAccountId=...` | Pixels, conversion actions and other destinations of an ad account |
| POST   | `/v2/tracking/forwarding-rules` | Save which destinations receive your events |
| POST   | `/v2/tracking/events` | Send conversion events to every saved destination |
| POST   | `/v2/tracking/audits` | Conversion Leak Report: scan a site's ad tracking (job) |

Each write also has a `/validations` dry run (`POST /v2/ad-accounts/{adAccountId}/boosts/validations`, `.../ads/validations`, `/v2/ads/{adId}/validations`). Search every other ads operation with `GET /v2/operations?q=...`.

## Listing Ads

```bash
# Defaults to the last 90 days
curl "https://api.zernio.com/v2/ad-accounts/AD_ACCOUNT_ID/ads?status=active&limit=50&include=metrics" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Query params: `origin` (`zernio` = Zernio-created, `external` = created in the platform's ads manager, `all`), `status`, `platform`, `profileId`, `campaignId`, `adSetId`, `fromDate`, `toDate`, `limit` (max 100), `cursor`.

## Boost Existing Post

Fastest path to a live ad: boost a published organic post.

```bash
curl -X POST https://api.zernio.com/v2/ad-accounts/AD_ACCOUNT_ID/boosts \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "postId": "POST_ID",
    "name": "Spring sale boost",
    "goal": "engagement",
    "budget": { "amount": 20, "type": "daily" },
    "currency": "USD",
    "targeting": {
      "ageMin": 18,
      "ageMax": 45,
      "countries": ["US", "CA"]
    }
  }'
# -> 202 ad_boost job; result carries the Zernio campaignId and adSetId next to the platform ids
```

**Goal compatibility by platform:**

| Goal | Meta | TikTok | LinkedIn | X/Twitter | Pinterest | Google |
|------|:----:|:------:|:--------:|:---------:|:---------:|:------:|
| engagement | yes | yes | yes | yes | yes | yes |
| traffic | yes | yes | yes | yes | yes | yes |
| awareness | yes | yes | yes | yes | yes | yes |
| video_views | yes | yes | yes | yes | yes | yes |
| lead_generation | yes | yes | yes | no | no | no |
| conversions | yes | yes | yes | no | no | no |
| app_promotion | yes | yes | no | yes | no | no |

**Budget minimums:** TikTok $20, Pinterest $5, others $1. Lifetime budgets require `schedule.endDate`.

Provide either `postId` (Zernio post ID, resolved through the posting account on the same profile) or `platformPostId` (on Meta a Facebook `pageId_postId` or an Instagram media id). `budget` is required unless `adSetId` puts the ad under an existing Meta ad set. Meta-only extras: `bidAmount`, `tracking.pixelId`, `tracking.urlTags`, `specialAdCategories` (`HOUSING`, `EMPLOYMENT`, `CREDIT`, `ISSUES_ELECTIONS_POLITICS`). Send `status: "PAUSED"` to create it paused.

## Create Standalone Ad

Creates the full campaign > ad set > ad hierarchy with custom creative.

```bash
curl -X POST https://api.zernio.com/v2/ad-accounts/AD_ACCOUNT_ID/ads \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Black Friday campaign",
    "goal": "traffic",
    "budgetAmount": 50,
    "budgetType": "daily",
    "currency": "USD",
    "headline": "50% off everything",
    "body": "This weekend only. Shop now.",
    "linkUrl": "https://example.com/sale",
    "imageUrl": "https://example.com/creative.jpg",
    "callToAction": "SHOP_NOW",
    "countries": ["US"],
    "ageMin": 25,
    "ageMax": 54
  }'
# -> 202 ad_create job
```

**Headline limits:** Meta 255, Google 30, Pinterest 100.
**Body limits:** Google 90, Pinterest 500.
**`callToAction`** (Meta only): `LEARN_MORE`, `SHOP_NOW`, `SIGN_UP`, `BOOK_TRAVEL`, `CONTACT_US`, `DOWNLOAD`, `GET_OFFER`, `GET_QUOTE`, `SUBSCRIBE`, `WATCH_MORE`.

Other shapes: `creatives[]` (Meta, up to 50 ads in one ad set), `adSetId` (one more ad in an existing ad set), `existingCampaignId` (a new ad set in an existing campaign). A missing field the network needs answers 400 naming it in `param`.

Platform-specific fields:
- **Google:** `campaignType` (`search`, `display`, `pmax` with `assetGroup`, `demand_gen` with `demandGen`). Display: `longHeadline` (max 90), `businessName` (max 25). Search: `keywords`, `additionalHeadlines`, `additionalDescriptions` (RSA)
- **Pinterest:** `boardId` (auto-creates if omitted)
- **TikTok:** use `imageUrl` for the video URL
- Other network options go in `platformSpecificData`.

## Update Ad

```bash
curl -X PATCH https://api.zernio.com/v2/ads/AD_ID \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "paused",
    "budget": { "amount": 30, "type": "daily" }
  }'
```

`status` (`active` / `paused`) writes only the ad's own switch. Meta takes every field. TikTok: status, budget, `name`, targeting and creative. LinkedIn: status, budget, targeting (replaces the whole targeting) and creative. Reddit: status, budget, `name` and targeting. Pinterest, X and OpenAI: status and budget (`targeting` or `creative` answer 501).

Google: status, budget and targeting of keywords, devices, locations and languages (each list sent becomes the full new set). Search ads also take `headlines` (3-15), `descriptions` (2-4), `finalUrls`, and the display paths `path1` and `path2` (15 characters each; `path2` needs `path1`; an empty string clears one); Performance Max takes `assetGroup`, Demand Gen `demandGen`.

## Campaign Controls

```bash
curl -X PATCH https://api.zernio.com/v2/campaigns/CAMPAIGN_ID \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "status": "paused" }'
```

`status` writes only the campaign's own switch: its ad sets and ads keep theirs. Also `name` and `budget` (on a campaign that holds the budget) on most networks, `bidStrategy` on Meta and Google, and more Google bidding fields. A field the campaign's network does not take is refused, never silently dropped.

Up to 50 campaigns at once: `POST /v2/campaigns/status-changes` (job, `Idempotency-Key` required); `result.results` has one row per campaign and `result.totals` the counts updated, skipped and failed.

The full Campaign > Ad Set > Ad tree with metrics rolled up at every level (v1's `/v1/ads/tree`): `GET /v2/ad-accounts/{adAccountId}/campaigns?include=adSets,ads`. Add `granularity=day` for a daily series and `compare=previous` for the previous window. Ad sets: `GET`/`PATCH`/`DELETE /v2/ad-sets/{adSetId}`.

## Analytics

```bash
curl "https://api.zernio.com/v2/metrics/ads?adId=AD_ID&fromDate=2026-11-01&toDate=2026-11-30&granularity=day&breakdowns=age,gender,country" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

`adId` takes up to 100 Zernio ad ids (comma separated), summed over the window: the last 90 days by default, at most 366 days. With one ad, `granularity=day` adds `daily`, and `breakdowns` reads them live from the network (age, gender, country, placement...), with `attributionWindows` on Meta. Breakdowns the network cannot give come back in `unsupportedBreakdowns`. Money is in the ad account currency.

## Targeting Search

Targeting ids are platform-specific; always look them up per ad account before passing them to a boost, create or update.

```bash
curl "https://api.zernio.com/v2/ad-accounts/AD_ACCOUNT_ID/targeting/search?dimension=interest&q=fitness" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Results share one shape across networks: `id`, `name`, `type`, and when the network reports them `path`, `audienceSize`, `countryCode`. `dimension`: `geo` (with `geoType` and `countryCode`; send only the place name in `q`), `interest`, `behavior`, `income`, `language`, plus network-specific ones (Meta `interestSuggestion`, `workPosition`; TikTok `interestKeyword`, `hashtag`; LinkedIn `industry`, `jobTitle`, `skill`...; Reddit `community`). A dimension the network cannot search answers 400. Pass the returned objects (`id` and `name`) into `targeting.interests` on `PATCH /v2/ads/{adId}`, or `interests` on create. A boost `targeting` takes no interests (400 `unknown_field`). Meta boosts take interests in `rawTargeting` (Meta's own targeting object, for example `flexible_spec`); other networks refuse `rawTargeting` on a boost, so create the ad with `interests` or edit it with `PATCH /v2/ads/{adId}`.

## Custom Audiences

### Create

```bash
# Customer list
curl -X POST https://api.zernio.com/v2/ad-accounts/AD_ACCOUNT_ID/audiences \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{ "name": "Past customers 2025", "type": "customer_list" }'

# Website retargeting: type "website", pixelId + retentionDays (Meta, TikTok, Pinterest, Google, Reddit)
# Lookalike: type "lookalike", sourceAudienceId + country, with ratio (Meta, Pinterest) or size (TikTok, Google)
```

- `customer_list`: Meta, Google, X, LinkedIn, TikTok, Pinterest, Reddit and Snapchat. Created empty; on TikTok and Pinterest it is created on the network at the first upload (`status: pending` until then).
- Also `meta_engagement`, `tiktok_engagement`, `pinterest_engagement`, and LinkedIn's `company_list`, `engagement`, `website_retargeting`. A type the network does not offer answers 422.

### Upload Users

```bash
curl -X POST https://api.zernio.com/v2/audiences/AUDIENCE_ID/users \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "users": [
      { "email": "alice@example.com" },
      { "phone": "+14155551234" },
      { "email": "bob@example.com", "phone": "+14155555678" }
    ]
  }'
# -> { "numReceived": 3, "numInvalid": 0, "numDroppedForConsent": 0 }
```

Max 10,000 users per request; larger lists go as several requests. Plain values are normalized and SHA-256 hashed before they leave Zernio (send phones in plain text). Each network uses only some keys (TikTok, LinkedIn, Pinterest and Reddit `email` only). A person in the EEA, UK or Switzerland without granted `consent` is not uploaded (`numDroppedForConsent`). `DELETE` on the same path removes users.

## Conversions API

`POST /v2/tracking/events` sends server-side conversions to 18 destinations: the 9 ad networks plus Snapchat, The Trade Desk, Amazon Ads, AppLovin, GA4, Klaviyo, Attentive, Impact and Awin. Each event is formatted and hashed the way each platform needs.

```bash
# 1. Find the destination (a Meta pixel, a Google conversion action...)
curl "https://api.zernio.com/v2/tracking/destinations?adAccountId=AD_ACCOUNT_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"

# 2. Save a forwarding rule, once per destination (accountId: the ads connection from GET /v2/accounts)
curl -X POST https://api.zernio.com/v2/tracking/forwarding-rules \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "profileId": "PROFILE_ID", "accountId": "ADS_ACCOUNT_ID", "destinationId": "123456789012345" }'

# 3. Send events: each one reaches every saved destination
curl -X POST https://api.zernio.com/v2/tracking/events \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "profileId": "PROFILE_ID",
    "events": [{
      "eventName": "Purchase",
      "eventTime": 1713600000,
      "eventId": "order_42",
      "value": 49.99,
      "currency": "USD",
      "user": { "email": "alice@example.com", "country": "US" },
      "consent": { "adStorage": "GRANTED", "adUserData": "GRANTED", "adPersonalization": "GRANTED" }
    }]
  }'
```

- **Required:** `eventName`, `eventTime` (unix **seconds**), `eventId`, `user`. Up to 1,000 events per request.
- **Hashing:** send plain identifiers; Zernio hashes them per platform.
- **Dedup:** `eventId` is unique per profile. Resending it replaces the stored event, and platforms use it to drop the pixel's copy.
- **Click ids** (`fbc`, `gclid`, `ttclid`...) go in `user.clickIds` and tie the event to its campaign.
- **Consent:** `consent` carries `adStorage`, `adUserData`, `adPersonalization` and `analyticsStorage` (`GRANTED` / `DENIED`). On profiles created since 2026-11-22, for a visitor in the EEA, UK or Switzerland a missing signal counts as denied: Google Ads still gets the event with the denied signals, GA4 only with `analyticsStorage` granted, and every other destination only with `adUserData` granted and no ad signal denied. An event left out is still stored, and its send shows `dropped` with `consent_denied` or `consent_missing`.
- **Test:** `testCode` routes events to each platform's test mode; test events are not stored. `mode: "sync"` (up to 50 events) answers each destination's outcome instead of queueing.
- `destinations` sends to those destinations instead of the forwarding rules (v1's `POST /v1/ads/conversions`, one destination per call, is `POST /v2/tracking/conversions`).

Follow deliveries with `GET /v2/tracking/events?profileId=...` and `GET /v2/tracking/events/{eventId}?profileId=...`.

Docs: https://docs.zernio.com/products/conversions-api

## Conversion Leak Report

A free scan of a site's ad tracking: which pixels fire, which wait for consent, which keep sending after Reject, and which networks also get server-side conversions.

- Web: [is-bleeding.com](https://is-bleeding.com). Terminal: `npx is-bleeding yourshop.com` (`--prompt` prints a fix prompt for a coding agent, `--json` the raw response).
- `POST /v2/tracking/audits` with `{"url": "https://yourshop.com"}` and an `Idempotency-Key` scans (`202` with a `conversion_audit_scan` job; its result is the report). `GET /v2/tracking/audits/{host}` reads a host's stored report without scanning again.
- `GET /v2/tracking/tags/{tagId}/audit?adAccountId=...` reads what Meta Events Manager recorded for a connected pixel over the last 7 days (server share, Event Match Quality, dedup coverage).
- `POST /v2/tracking/audit-monitors` with `url` rescans the homepage daily and emails when tracking breaks (up to 25 domains; `GET` lists them).

To fix what it finds, follow [fix-conversion-tracking.md](fix-conversion-tracking.md).

## Managed Ad Accounts (Ad Accounts by Zernio)

Open and run ad accounts that Zernio owns and pays for from your Zernio balance (no Google/Meta billing setup; pay your ad spend only with no Zernio fee and no Zernio spend caps, bounded by your funded balance and any optional per-account cap you set). Enrollment requires only 3 fields (`legalName`, `website`, `vatId`): `country` and `industry` are inferred, `contactEmail` is optional (defaults to the workspace email), and there is no client email code or upfront document step. Pixel and Google conversion tracking are created automatically when an account opens.

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/v2/ads/managed-businesses` | Onboard a business (`legalName`, `website`, `vatId`; `contactEmail` optional; `Idempotency-Key` required) |
| GET | `/v2/ads/managed-businesses` | List businesses and application statuses (`pending`, `approved`, `rejected`; `include=googleVerifications`) |
| POST | `/v2/ads/managed-businesses/{enrollmentId}/info-answer` | Answer a review `infoRequest` while `pending` |
| POST | `/v2/ads/managed-ad-accounts` | Open a managed ad account (`Idempotency-Key` required): `201 state: open` (`account.accountId`, auto pixel/conversions) or `202 state: requested` (`waitingFor: enrollment \| capacity \| provisioning`) |
| GET | `/v2/ads/managed-ad-accounts` | List managed ad accounts across all states (`requested`, `open`, `paused`, `suspended`, `settling`, `closed`, `failed`) |
| GET | `/v2/ads/managed-ad-accounts/{managedAdAccountId}` | Get one managed account's status, `waitingFor`, `reason`, and available actions |
| GET | `/v2/ads/managed-budget` | Read funded balance, spend, runway, and every managed account's state |
| GET | `/v2/ads/managed-spend-statement` | Read itemized ad spend charged to the balance per account, day, and business |
| GET | `/v2/ads/managed-reviews` | List Zernio pre-check review decisions (`pending`, `approved`, `rejected`) |
| GET | `/v2/ads/managed-capabilities` | Read network restrictions and reviewed edits |
| POST | `/v2/ad-accounts/{adAccountId}/{pause\|resume\|spend-stops\|keep\|close}` | Pause, resume, stop spend, keep an unused account, or close it |
| PATCH | `/v2/ad-accounts/{adAccountId}/monthly-cap` | Set or clear (`null`) an optional customer monthly spend cap in USD cents |

Once `state` is `open`, pass `account.accountId` to the standard `/v2/ad-accounts/{adAccountId}/...` endpoints. Agencies and platforms submit one enrollment per customer business and isolate each customer in its own `profileId`.

Docs: https://docs.zernio.com/products/ads/zernio-ad-accounts

## Ad Account Prerequisites

Ad accounts come from an ads connection, made with `POST /v2/connections` and the ads platform value (`metaads`, `googleads`, `tiktokads`, `linkedinads`, `pinterestads`, `xads`, `redditads`, `microsoftads`, `openaiads`, `snapchatads`). Meta, LinkedIn and Pinterest reuse the posting account's login; TikTok, X, Google, Reddit and Microsoft need their own login; OpenAI takes an `apiKey`. See [connect.md](connect.md).

## Still on v1

Google negative keyword edits have no v2 operation yet; call them on `https://zernio.com/api/v1`. `remove` wins over `add` for the same keyword, existing keywords are not added twice, and bare strings mean broad match:

```bash
curl -X PATCH https://zernio.com/api/v1/ads/campaigns/CAMPAIGN_ID/negative-keywords \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "accountId": "ACCOUNT_ID", "add": ["free"], "remove": [{ "text": "jobs", "matchType": "phrase" }] }'
```

The same `add` / `remove` body on `PATCH /v1/ads/accounts/negative-keyword-lists/{listId}/keywords` edits a shared list, which changes every campaign using it. `PUT` on either path replaces the full set.
