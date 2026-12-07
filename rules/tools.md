# Tools API

Validators run the same checks Zernio applies before publishing, without creating anything. In v2 they are sibling `/validations` operations.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v2/posts/validations` | Dry run of a post per destination: platform rules, character counts, media reachability (replaces v1 `validate/post` and `validate/post-length`) |
| `POST` | `/v2/media/validations` | Check a media URL: real type, format, size, dimensions, per-platform limits (replaces v1 `validate/media`) |
| `POST` | `/v2/post-jobs/validations` | Check a CSV for a bulk import before `POST /v2/post-jobs` |
| `POST` | `/v2/media/preparations` | Convert a file into a version a platform accepts (job; see `media.md`) |

## Validators

```bash
# Full pre-publish dry run: same body as POST /v2/posts
curl -X POST https://api.zernio.com/v2/posts/validations \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "long text...",
    "platforms": [
      {"platform": "twitter", "accountId": "ACCOUNT_ID_X"},
      {"platform": "bluesky", "accountId": "ACCOUNT_ID_BSKY"}
    ]
  }'
```

```json
{
  "valid": false,
  "issues": [
    { "severity": "error", "platform": "twitter", "code": "...", "message": "..." }
  ],
  "destinations": [
    { "platform": "twitter", "accountId": "ACCOUNT_ID_X", "characters": { ... } }
  ]
}
```

- `valid` is false when any issue has `severity: error`; `warning` flags content near a limit or media Zernio could not fetch.
- `destinations[].characters` gives the counted characters and the limit. X counts a URL as 23 characters and an emoji as 2; the limit is 280, or 25,000 with X Premium (280 again with a poll).
- Every `accountId` must be in the key's scope (`404 account_not_found` otherwise).

```bash
# Media checks
curl -X POST https://api.zernio.com/v2/media/validations \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/video.mp4"}'
```

A failed media check still answers `200`, with `valid: false` and `code` `MEDIA_UNDECODABLE`, `MEDIA_URL_UNREACHABLE` or `MEDIA_URL_NOT_ALLOWED`.

## Removed

- The v1 download tools (`/v1/tools/{platform}/download`), the Instagram hashtag checker and the YouTube transcript tool are no longer offered, on v1 or v2.
- The subreddit validator (`/v1/tools/validate/subreddit`) has no v2 operation: organic Reddit is unavailable.
