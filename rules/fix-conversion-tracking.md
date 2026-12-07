# Fix conversion tracking with Zernio

Goal: every ad network the site runs reaches `setup: "verified"` (server-side verified) in the Conversion Leak Report, with the score higher than at the start.

With the Zernio MCP server for API v2 (`https://mcp.zernio.com/v2/mcp`), each step names a v2 operation id: find it with `search_operations` and run it with `call_operation` (`operation_id`, `arguments`). Without the MCP server, call the REST API at `https://api.zernio.com/v2` with `Authorization: Bearer <API key>`; each step names its route. Jobs (`202`) are followed with `get_job` / `GET /v2/jobs/{jobId}`.

Ask the user before you change production code, deploy, or change an ad account. Never guess an id: read it from a tool result.

## Before you start

- The user needs a Zernio account (https://zernio.com/signup) and the MCP server signed in, or an API key from https://zernio.com/dashboard/api-keys.
- Ad tools need the Ads add-on, included with usage-based billing. A `403` "Ads add-on required" means it is off: tell the user, don't work around it.
- You need write access to the website's code, and the user needs a login to each ad account.

## 1. Scan

`createConversionAudit` with `url` and an idempotency key (REST: `POST /v2/tracking/audits`, a job whose `result` is the report). Write down:

- `report.score`.
- Each entry of `networks`: `key` and `setup`.
- The pixel and tag ids the page runs, listed per network in `fixPrompt` ("Ad pixels: Meta (id ...)").

A network with `setup: "verified"` is done. The others are the ones to fix. `topFixes` lists the fixes in order, and `fixPrompt` the same findings in prose.

## 2. Pick the profile and connect the ad accounts

1. `listProfiles` (`GET /v2/profiles`), and ask the user which profile the site belongs to when there is more than one.
2. `listAccounts` with that `profileId` and the ads platform (`metaads`, `googleads`, `tiktokads`, `linkedinads`, `pinterestads`, `xads`, `redditads`, `microsoftads`, `snapchatads`, `openaiads`). Keep each ads account's `id`; `listAdAccounts` (`GET /v2/ad-accounts?profileId=`) gives the Zernio ad account ids.
3. For a network with no ads account: `createConnection` (`POST /v2/connections`) with `profileId` and the ads `platform`. Meta, LinkedIn and Pinterest reuse the posting login and connect at once; TikTok, X, Google, Reddit and Microsoft answer `awaiting_authorization` with an `authUrl` (send `redirectUrl`). Give `authUrl` to the user to open in their browser, wait until they say it is done, then list the accounts again. Google Analytics 4 is `platform: "googleanalytics"` (then pick the property with `completeConnection`). Snapchat connects with its Snap Pixel ID and a Conversions API token (`snapchatads` with `pixelId` and `accessToken`), OpenAI Ads with an API key from ChatGPT Ads Manager (`openaiads` with `apiKey`): ask the user for them. See `connect.md`.

## 3. Create the tracking site

First `listTrackingSites` with `profileId`: reuse a site whose `domains` already hold the scanned host.

Otherwise `createTrackingSite` with an idempotency key (a fresh UUID; reuse it on a retry) and:

- Any website: `{ "profileId": "...", "url": "https://brand.com" }`.
- A Shopify, WordPress (WooCommerce), Wix or Webflow store connected to the profile: `{ "profileId": "...", "storeAccountId": "..." }`. Zernio installs the tag through the store's app, so skip step 4. A `409` `store_already_tracked` means the store has a site already: find it with `listTrackingSites`.

REST: `POST /v2/tracking/sites` with an `Idempotency-Key` header. Keep `id` and `install.snippet`.

## 4. Install the tag

In the site's code, before `</head>` on every page (the shared layout or document template):

```html
<script>if (typeof window.zernio !== 'function') window.zernio = function () { (window.zernio.q = window.zernio.q || []).push(arguments); };</script>
<!-- then install.snippet, exactly as returned -->
```

Where the site converts, send the conversion with the same id its pixel uses, so each network counts it once:

```js
const eventId = 'order_' + order.id;
zernio('track', 'Purchase', { eventId, value: order.total, currency: 'USD', orderId: String(order.id) });
fbq('track', 'Purchase', { value: order.total, currency: 'USD' }, { eventID: eventId });
```

- Conversions are `Purchase`, `Lead`, `CompleteRegistration`, `Subscribe`, `StartTrial`, `SubmitApplication`, `Schedule` and `Contact`. Only these are stored and sent to Google Ads and LinkedIn.
- GA4 and Elevar ecommerce events the site already pushes to `dataLayer` (`purchase`, `generate_lead`, `sign_up`...) are read without code: don't send them twice.
- After a form or login, `zernio('identify', { email, phone, externalId })` raises match quality. LinkedIn drops events without an email, an external id or its click id.
- The tag reads the site's cookie banner and, with the site's `consentModeBridge` on (the default for new sites), writes the banner's answer into Google Consent Mode v2. Without ad storage consent nothing is forwarded: don't bypass the banner.
- A Content Security Policy must allow `edge.zernio-edge.com` in `script-src` and `connect-src`.

Show the user the diff, and deploy only when they agree.

## 5. Serve the tag from the site

Do this when the scan shows cookies Safari cuts to 7 days. A path of the site itself, forwarded to Zernio, sets the cookies from the site's own server, which Safari keeps.

1. `updateTrackingSite` with `siteId` and `{ "proxyPath": "/zt" }` (REST: `PATCH /v2/tracking/sites/{siteId}`), using a path the site does not serve pages on. Keep `siteKey` and `proxy.secret`.
2. Add the ready-made proxy for the site's platform (Next.js, Vercel, Cloudflare Workers, Netlify, nginx, WordPress) from https://docs.zernio.com/products/server-side-tracking/own-domain-path, with `ZERNIO_SITE_KEY` and `ZERNIO_PROXY_SECRET` set to those two values. A plain rewrite rule is not enough: it cannot sign the request.
3. Replace the tag with the new `install.snippet`, which loads from the site's own path.
4. After the deploy, check the proxy until `proxy.status` is `verified`. This check has no v2 operation yet: call `POST https://zernio.com/api/v1/tracking-sites/{siteId}/proxy-check` (v1 MCP tool `conversions_check_tracking_site_proxy`).

A Shopify store can do this only when its domain runs through its own Cloudflare zone (the Cloudflare Worker proxy on `store.com/zt/*`). Otherwise skip this step and tell the owner Safari's cap stays.

## 6. Forward to each network's own pixel

`listForwardingRules` with `profileId` first (`GET /v2/tracking/forwarding-rules`): a rule to the right destination may exist already.

For each network to fix, `listTrackingDestinations` with the Zernio `adAccountId` (REST: `GET /v2/tracking/destinations?adAccountId=`) and pick the destination that matches the page:

| Network | Destination to pick |
|---|---|
| Meta | The pixel whose `id` equals the id the scan read |
| TikTok | `pixel:<code>` for the pixel code the scan read, not an Offline Event Set |
| Google Ads | A conversion action per conversion you send, in the account behind the page's `AW-` tag (create one with `createTrackingDestination` if none fits) |
| Google Analytics 4 | The `G-...` measurement id the scan read. On a page that also runs an `AW-` tag, only a Google Ads rule verifies the network |
| LinkedIn | A conversion rule per conversion you send |
| Others | The pixel the page runs |

Then `createForwardingRule` with `profileId`, `accountId` (the ads account from step 2), `destinationId` and `sources: ["web"]` (REST: `POST /v2/tracking/forwarding-rules`). For Google Ads and LinkedIn add `eventNames`, such as `["Purchase"]`, one rule per conversion action. A `409` means the rule exists: keep it.

If the destination the page runs is not in the list, the ads account the user connected doesn't own that pixel: ask them to connect the one that does. Never forward to another pixel; the rescan would not verify it, and the network would count the conversions on a pixel the site does not use.

## 7. Load the pixels behind the banner

Do this when the scan shows pixels firing before consent, or no Google Consent Mode v2.

`updateTrackingSite` with `siteId` and a body holding the site's `pixels`, one per pixel id the scan read, and `consentModeBridge: true`:

```json
{ "pixels": [{ "platform": "meta", "id": "1234567890123456" }, { "platform": "google", "id": "G-TEST1234" }], "consentModeBridge": true }
```

`platform` is `meta`, `google` (`AW-` or `G-` ids), `tiktok`, `linkedin`, `pinterest`, `snapchat`, `reddit`, `x` or `microsoft`. The list replaces the one before.

Then remove the hand-installed copies of those pixels from the page code, Tag Manager and store apps, so each loads once, through the tag. Show the user the diff first.

In the EEA, UK and Switzerland the tag loads them only after the cookie banner grants consent. Visitors who decline stay untracked: nothing recovers their conversions. See https://docs.zernio.com/products/server-side-tracking/pixels.

## 8. Verify the events arrive

After the deploy, ask the user to open the site in a normal browser, accept cookies, and make one test conversion. Headless browsers are flagged as bots and their conversions are never stored or forwarded, so a headless test proves nothing.

1. `getTrackingSite` with `siteId`: `setup.status` turns `ready` with the first real visit. Still `pending`: the snippet is not on the live page, or no real browser loaded it yet.
2. `listTrackingEvents` with `profileId` and `source: "web"` (`GET /v2/tracking/events`): the test conversion is listed, with one delivery per network. None listed: no ad storage consent, or the page's host is not in the site's `domains` (`updateTrackingSite`).
3. `getTrackingEvent` with the event's `eventId` and `profileId` shows each delivery and the platform's error for a failed one. `getEventsOverview` with `profileId` (`GET /v2/metrics/events/overview`) shows each rule's `sentToday` and `lastError`.

Tell the user where to see it on each platform too: Meta Events Manager (events received from Server, about 20 minutes), TikTok Events Manager (about 30 minutes), Google Ads conversion diagnostics (hours).

## 9. Rescan

`createConversionAudit` again. A network turns `setup: "verified"` once the site's events reached that network's destination in the last 7 days; Meta, TikTok and GA4 also need it to be the pixel or measurement id on the page. Report the old and new score and each network's `setup`.

A network still `likely` means server-side delivery was not matched: recheck step 6 (the destination id must equal the page's id) and step 8. When `fixPrompt` says another server-side tool is installed (such as Elevar or a server Tag Manager container), the scan cannot verify the Zernio tag alone: tell the user, don't loop.

## How the scan credits it

- On a page whose Zernio tag runs the Consent Mode bridge, the scan passes Consent Mode.
- When every pixel on the page is one the tag loads, and the scan observed no consent timing of its own, it marks the pixels as waiting for consent by the tag's settings, not as observed. What a browser in those countries observes always wins.

## If it fails

- `proxy.status` is `unsigned`: the proxy reaches Zernio without a valid signature. Set the current `proxy.secret` in the proxy and redeploy, then check again.
- `proxy.status` is `unreachable`: the proxy is not deployed, or forwards another path. Open `https://<domain>/zt/z.js` to check.

## If it fails

- `proxy.status` is `unsigned`: the proxy reaches Zernio without a valid signature. Set the current `proxy.secret` in the proxy and redeploy, then check again.
- `proxy.status` is `unreachable`: the proxy is not deployed, or forwards another path. Open `https://<domain>/zt/z.js` to check.

## What this does not do

- It forwards the site's browser conversions server-side. Conversions that only your backend knows (renewals, offline sales, CRM stages) go to `createTrackingEvents` (`POST /v2/tracking/events`) with the same `eventId` the browser used; see https://docs.zernio.com/products/conversions-api.
- It cannot see or change an ad network's own settings beyond the pixel and conversion actions above.

Full guide: https://docs.zernio.com/products/server-side-tracking/fix-with-agent
