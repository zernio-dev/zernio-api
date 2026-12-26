# Analytics API

In v2, analytics is one `GET /v2/metrics/{entity}` operation per entity. `GET /v2/metrics/catalog` lists each entity's metrics, groupings, sorts, includes, scope rules and date limits: read it before building a query.

## Endpoints

All analytics endpoints require the **analytics add-on**.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v2/metrics/catalog` | Metrics, `groupBy` values, sorts and limits per entity |
| `GET` | `/v2/metrics/posts` | Post metrics: per post, per day, best time, content decay |
| `GET` | `/v2/metrics/accounts` | Account metrics: followers, daily metrics, posting frequency, dashboard totals |
| `GET` | `/v2/metrics/insights` | Platform-native insights for one account (Instagram, Facebook, TikTok, YouTube, LinkedIn, Pinterest, Google Business, Search Console), demographics |
| `GET` | `/v2/metrics/inbox` | Inbox volume, response time, sources |
| `GET` | `/v2/accounts/{accountId}/posts/{postId}/reactions` | Reactions of a Facebook or LinkedIn post |

Ads metrics (`/v2/metrics/ads`, `/v2/metrics/campaigns`, `/v2/metrics/ad-accounts`) are in `ads.md`.

## Response Shape

The posts and accounts metrics endpoints return `{ data, pagination, meta }`.

```json
{
  "data": [
    {
      "date": "2026-09-09",
      "accountId": "ACCOUNT_ID",
      "platform": "facebook",
      "profileId": "PROFILE_ID",
      "username": "mybrand",
      "metrics": { "followers": 2627 }
    }
  ],
  "pagination": { "nextCursor": "...", "hasMore": true },
  "meta": {
    "entity": "accounts",
    "granularity": "total",
    "groupBy": "account",
    "fromDate": "2026-09-09",
    "toDate": "2026-12-07",
    "stale": false,
    "staleSince": null
  }
}
```

- `fromDate` / `toDate` are dates (`YYYY-MM-DD`). Defaults and the longest range per entity are in the catalog (posts: 90 days by default, at most 366).
- `meta.stale: true` means a saved copy was served while the analytics store was busy. A metrics read can also answer `503 temporarily_unavailable` with `Retry-After`.
- Read many accounts or posts in one call (`accountId` takes several, comma separated, up to the catalog's `maxScopeIds`) instead of one call each.

## v1 to v2 Map

| v1 route | v2 call |
|---|---|
| `GET /v1/analytics?postId=…` | `GET /v2/metrics/posts?postId=…` |
| `GET /v1/analytics?accountId=…` | `GET /v2/metrics/posts?accountId=…&fromDate=…&toDate=…` |
| `GET /v1/analytics/post-timeline` | `GET /v2/metrics/posts?postId=…&granularity=day` |
| `GET /v1/analytics/best-time` | `GET /v2/metrics/posts?accountId=…&groupBy=dayOfWeek,hour` |
| `GET /v1/analytics/content-decay` | `GET /v2/metrics/posts?accountId=…&groupBy=postAge` |
| `GET /v1/analytics/daily-metrics` | `GET /v2/metrics/accounts?accountId=…&granularity=day` |
| `GET /v1/analytics/posting-frequency` | `GET /v2/metrics/accounts?accountId=…&granularity=week&groupBy=platform&metrics=postCount,engagementRate` |
| `GET /v1/accounts/follower-stats` | `GET /v2/metrics/accounts?accountId=…&metrics=followers,followersGrowth` |
| `GET /v1/analytics/instagram/account-insights` | `GET /v2/metrics/insights?accountId=…&fromDate=…&toDate=…&metrics=reach,views,profile_views` |
| `GET /v1/analytics/instagram/demographics` | `GET /v2/metrics/insights?accountId=…&groupBy=demographic&metrics=follower_demographics` |
| `GET /v1/analytics/youtube/daily-views` | `GET /v2/metrics/insights?accountId=…&platformPostId=…&metrics=views&granularity=day` |
| `GET /v1/analytics/youtube/demographics` | `GET /v2/metrics/insights?accountId=…&groupBy=demographic&metrics=viewer_demographics` |
| `GET /v1/analytics/googlebusiness/performance` | `GET /v2/metrics/insights?accountId=…&fromDate=…&toDate=…` |
| `GET /v1/analytics/googlebusiness/search-keywords` | `GET /v2/metrics/insights?accountId=…&fromDate=…&toDate=…&groupBy=keyword` |
| `GET /v1/accounts/{accountId}/linkedin-aggregate-analytics` | `GET /v2/metrics/insights?accountId=…&fromDate=…&toDate=…` |
| `GET /v1/accounts/{accountId}/linkedin-post-analytics` | `GET /v2/metrics/insights?accountId=…&platformPostId=` the post URN |
| `GET /v1/accounts/{accountId}/linkedin-post-reactions` | `GET /v2/accounts/{accountId}/posts/{postId}/reactions` |

## Post Metrics

```bash
# One post
curl "https://api.zernio.com/v2/metrics/posts?postId=POST_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"

# Every post of a profile in a window, best first
curl "https://api.zernio.com/v2/metrics/posts?profileId=PROFILE_ID&fromDate=2026-11-01&toDate=2026-11-30&sort=engagement-desc&limit=20" \
  -H "Authorization: Bearer YOUR_API_KEY"

# Best time to post: engagement by day of week and hour
curl "https://api.zernio.com/v2/metrics/posts?accountId=ACCOUNT_ID&groupBy=dayOfWeek,hour" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Grouped rows look like `{ "dayOfWeek": 5, "hour": 14, "postCount": 1, "metrics": { "impressions": 1800, "reach": 926, "likes": 3, "clicks": 3, "engagement": 3, "engagementRate": 0.17, ... } }`.

Other parameters: `platform`, `platformPostId`, `metrics` (comma separated), `origin` (`all`, `zernio`, `external`), `include` (for example `samples`), `changedSince` (incremental sync). `meta.analyticsOff` lists accounts whose analytics is off (for example X accounts without `xCapabilities.analytics`).

## Account Metrics / Follower Stats

```bash
curl "https://api.zernio.com/v2/metrics/accounts?profileId=PROFILE_ID&metrics=followers,followersGrowth&granularity=day&fromDate=2026-11-01&toDate=2026-11-30" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

`granularity`: `total`, `day`, `week`, `month`. `attribution`: `publish` or `received`. Follower counts refresh once per day.

## Platform Insights

`GET /v2/metrics/insights` takes exactly one `accountId` and the platform's own metric names (as the catalog lists them). Without dates it reads the last 30 days (shorter where the platform caps it).

```bash
# Instagram account reach, views, profile views
curl "https://api.zernio.com/v2/metrics/insights?accountId=IG_ACCOUNT_ID&fromDate=2026-11-01&toDate=2026-11-30&metrics=reach,views,profile_views" \
  -H "Authorization: Bearer YOUR_API_KEY"

# Instagram audience demographics
curl "https://api.zernio.com/v2/metrics/insights?accountId=IG_ACCOUNT_ID&groupBy=demographic&metrics=follower_demographics" \
  -H "Authorization: Bearer YOUR_API_KEY"

# YouTube daily views of one video
curl "https://api.zernio.com/v2/metrics/insights?accountId=YT_ACCOUNT_ID&platformPostId=VIDEO_ID&metrics=views&granularity=day" \
  -H "Authorization: Bearer YOUR_API_KEY"

# Google Business performance and search keywords
curl "https://api.zernio.com/v2/metrics/insights?accountId=GBP_ACCOUNT_ID&fromDate=2026-11-01&toDate=2026-11-30" \
  -H "Authorization: Bearer YOUR_API_KEY"
curl "https://api.zernio.com/v2/metrics/insights?accountId=GBP_ACCOUNT_ID&fromDate=2026-09-01&toDate=2026-11-30&groupBy=keyword" \
  -H "Authorization: Bearer YOUR_API_KEY"

# LinkedIn post analytics
curl "https://api.zernio.com/v2/metrics/insights?accountId=LI_ACCOUNT_ID&platformPostId=urn:li:share:123" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Facebook, LinkedIn (organizations only) and TikTok demographics use the Instagram call. YouTube analytics needs the `yt-analytics.readonly` scope on the account.

## Inbox Metrics

```bash
curl "https://api.zernio.com/v2/metrics/inbox?granularity=day" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

`groupBy`: `hourOfWeek`, `source`, `responseTimeBucket`, `account`, `conversation`.

## More metrics

- Google Analytics metadata uses `GET /v2/metrics/platform-queries/google-analytics/metadata` with `accountId`.
- For Search Console, use `GET /v2/metrics/platform-queries/google-search-console/sitemaps` with `accountId` or `POST /v2/metrics/platform-queries/google-search-console/url-inspections` with `accountId` and `inspectionUrl` in the body. The URL must belong to the connected site.
- Read a share card with `GET /v2/metrics/share-card` and `fromDate` (`YYYY-MM-DD`).
- List tracking windows with `GET /v2/metrics/post-windows`. To create one, send `POST /v2/metrics/post-windows` with an `Idempotency-Key` header and a JSON body containing either `postId` (stored external post ID or platform post ID) or both `accountId` and the post's public `url`.

In v1, metadata uses `GET /v1/analytics/googleanalytics/metadata` and tracking windows use `/v1/analytics/tracking`. Search Console and share cards remain under `/v1/analytics`.
