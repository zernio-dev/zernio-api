# Posts API

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v2/posts` | Create post (`Idempotency-Key` required) |
| `GET` | `/v2/posts` | List posts (cursor) |
| `GET` | `/v2/posts/{postId}` | Get post |
| `PATCH` | `/v2/posts/{postId}` | Update a post that has not published yet |
| `DELETE` | `/v2/posts/{postId}` | Delete post (any status except `published`) |
| `POST` | `/v2/posts/{postId}/retries` | Retry the failed destinations |
| `POST` | `/v2/posts/{postId}/platform-deletions` | Delete a published post from one platform (job, `Idempotency-Key` required) |
| `POST` | `/v2/posts/{postId}/edits` | Edit a published post on one platform (job, `Idempotency-Key` required) |
| `GET` | `/v2/posts/{postId}/logs` | Publishing logs of a post |
| `POST` | `/v2/posts/validations` | Check a post per destination without creating it |
| `POST` | `/v2/post-jobs` | Bulk: import a CSV, delete many posts, reshuffle a queue (job, `Idempotency-Key` required) |

## Create Post

```typescript
const res = await fetch('https://api.zernio.com/v2/posts', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${apiKey}`,
    'Content-Type': 'application/json',
    'Idempotency-Key': crypto.randomUUID()
  },
  body: JSON.stringify({
    content: 'Your post content here',
    platforms: [
      {
        platform: 'twitter',
        accountId: 'ACCOUNT_ID_X',
        // Platform options go inside each destination
        platformOptions: {
          threadItems: [
            { content: 'Tweet 1' },
            { content: 'Tweet 2' },
            { content: 'Tweet 3', mediaItems: [{ type: 'image', url: 'https://...' }] }
          ]
        }
      },
      {
        platform: 'instagram',
        accountId: 'ACCOUNT_ID_IG',
        platformOptions: {
          contentType: 'story',  // only 'story' is explicit; feed/reel are decided by the media
          firstComment: 'First comment text'
        }
      }
    ],

    // When it publishes (pick one)
    publishNow: true,                          // Publish at once (wins over scheduledFor)
    // OR
    scheduledFor: '2026-12-10T09:00:00Z',      // ISO 8601 with Z or an offset
    // OR
    queuedFromProfile: 'PROFILE_ID',           // Next free slot of the profile's default queue (or queueId)
    // OR
    isDraft: true,                             // Save without publishing

    // Optional media (public http(s) URLs)
    mediaItems: [
      { type: 'image', url: 'https://...' },
      { type: 'video', url: 'https://...' }
    ]
  })
});

const post = await res.json();
// 201: the post, scheduled or draft
// 202: the post is due now; follow the job in the Location header (/v2/jobs/job_post_{postId})
console.log(post.id, post.status);
```

- With none of `publishNow`, `scheduledFor`, `queuedFromProfile` or `isDraft`, the post is saved as a draft, unless every destination carries its own `scheduledFor`.
- `timezone` is stored with the post; it does not shift a `scheduledFor` that has `Z` or an offset.
- `requiresApproval: true` saves the post as `pending_approval` until `POST /v2/posts/{postId}/reviews` approves it.
- `customContent` and `customMedia` on a destination replace the post's text and media for that destination.
- Other fields: `title`, `visibility` (`public`, `private`, `unlisted`), `tags`, `hashtags`, `mentions`, `metadata`, `recycling`, `profileId`, `externalId`.
- Retries: the same `Idempotency-Key` and body return the first answer. Separately, the same content and media to the same account within 24 hours answers `409 duplicate_content`.

### Response (201)

```json
{
  "id": "6740f1c2a1b2c3d4e5f60718",
  "status": "scheduled",
  "title": null,
  "content": "Your post content here",
  "profileId": "PROFILE_ID",
  "externalId": null,
  "scheduledFor": "2026-12-10T09:00:00.000Z",
  "timezone": "UTC",
  "visibility": null,
  "tags": [],
  "hashtags": [],
  "mentions": [],
  "mediaItems": [],
  "platforms": [
    {
      "id": "...",
      "platform": "twitter",
      "accountId": "ACCOUNT_ID_X",
      "profileId": "PROFILE_ID",
      "status": "scheduled",
      "scheduledFor": "2026-12-10T09:00:00.000Z",
      "publishedAt": null,
      "platformPostId": null,
      "platformPostUrl": null,
      "customContent": null,
      "error": null,
      "platformOptions": {}
    }
  ],
  "createdAt": "2026-12-07T12:00:00.000Z",
  "updatedAt": "2026-12-07T12:00:00.000Z"
}
```

## Post to Multiple Platforms

```typescript
await fetch('https://api.zernio.com/v2/posts', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${apiKey}`,
    'Content-Type': 'application/json',
    'Idempotency-Key': crypto.randomUUID()
  },
  body: JSON.stringify({
    content: 'Announcing our new feature!',
    platforms: [
      { platform: 'twitter', accountId: 'ACCOUNT_ID_X' },
      { platform: 'linkedin', accountId: 'ACCOUNT_ID_LI' },
      { platform: 'facebook', accountId: 'ACCOUNT_ID_FB' }
    ],
    publishNow: true
  })
});
```

## Wait for Publishing

A post due now answers `202`. Poll its job (or subscribe to the `post.published`, `post.failed` and `post.partial` webhooks):

```bash
curl "https://api.zernio.com/v2/jobs/job_post_POST_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

The job has `type: "post_publish"`, `status` (`queued`, `running`, `succeeded`, `failed`), `progress` (`done`, `total`) and `errors` (`legId`, `platform`, `message`). Read the post again for each destination's `platformPostUrl`.

## Schedule for Later

```typescript
await fetch('https://api.zernio.com/v2/posts', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${apiKey}`,
    'Content-Type': 'application/json',
    'Idempotency-Key': crypto.randomUUID()
  },
  body: JSON.stringify({
    content: 'Scheduled post',
    platforms: [{ platform: 'twitter', accountId: 'ACCOUNT_ID' }],
    scheduledFor: '2026-12-15T09:00:00Z'
  })
});
```

v2 is stricter than v1 about the date format: no space instead of `T`, no parts without a leading zero, no date without a time, and an offset needs a colon (`+02:00`).

## List Posts

```bash
curl "https://api.zernio.com/v2/posts?status=scheduled&limit=50" \
  -H "Authorization: Bearer YOUR_API_KEY"
# -> { "data": [ {post}, ... ], "pagination": { "nextCursor": "...", "hasMore": true } }

curl "https://api.zernio.com/v2/posts?status=scheduled&limit=50&cursor=NEXT_CURSOR" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Filters: `status` (`draft`, `pending_approval`, `scheduled`, `publishing`, `published`, `partial`, `failed`, `cancelled`), `profileId`, `accountId`, `fromDate`, `toDate`, `externalId`, `sort` (`scheduled-desc` default, `scheduled-asc`, `created-desc`, `created-asc`; the created sorts take no other filter). `include=total` adds `pagination.total`.

## Update a Post

`PATCH /v2/posts/{postId}` takes the fields of `POST /v2/posts`; fields left out keep their values. Draft, scheduled, failed, partial and cancelled posts can change. To schedule a draft, send `isDraft: false` with `scheduledFor`, `publishNow: true` or `queuedFromProfile`. A published post takes only `externalId` here.

```bash
curl -X PATCH "https://api.zernio.com/v2/posts/POST_ID" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"isDraft": false, "scheduledFor": "2026-12-15T09:00:00Z"}'
```

## Retry Failed Posts

```bash
# List failed posts
curl "https://api.zernio.com/v2/posts?status=failed" \
  -H "Authorization: Bearer YOUR_API_KEY"

# Retry every failed destination (or send {"platforms": [{"platform": "twitter", "accountId": "..."}]})
curl -X POST "https://api.zernio.com/v2/posts/POST_ID/retries" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
# -> 202 with the post_publish job
```

Prefer retrying to creating the post again, which would post twice where it already published.

## Edit / Delete After Publishing

```bash
# Delete a published post from one platform (the post stays in Zernio, that destination becomes cancelled)
curl -X POST "https://api.zernio.com/v2/posts/POST_ID/platform-deletions" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"platform": "twitter", "accountId": "ACCOUNT_ID"}'
# -> 202 with a post_unpublish job

# Edit the text of a published post on one platform
curl -X POST "https://api.zernio.com/v2/posts/POST_ID/edits" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"platform": "linkedin", "content": "Updated content"}'
# -> 202 with a post_edit job; result has platformPostId, url, updatedFields

# Update YouTube metadata (title, tags, visibility...) without uploading again
curl -X POST "https://api.zernio.com/v2/posts/POST_ID/edits" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"platform": "youtube", "platformOptions": {"title": "New title", "visibility": "unlisted"}}'
```

- Edits take `content` on X, Discord, Facebook, LinkedIn, Telegram, Pinterest, Google Business, YouTube (the description) and Slack. Media is never replaced. X needs X Premium, within 1 hour, at most 5 edits, single posts only. Facebook also takes `platformOptions.thumbnailUrl` (a video cover) instead of `content`.
- `accountId` picks the copy when the post published to several accounts on that platform (`409 ambiguous_account` without it).
- Instagram, TikTok and Snapchat do not let apps delete posts (`400`). A YouTube deletion is permanent.

## Delete a Post

```bash
curl -X DELETE "https://api.zernio.com/v2/posts/POST_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Deletes from Zernio a post in any status except `published` (`400 invalid_resource_state`; use platform-deletions instead). Nothing already live on a platform is removed.

## Bulk Upload, Bulk Delete

```bash
# Import posts from a CSV (at most 5,000 rows; check it first with POST /v2/post-jobs/validations)
curl -X POST "https://api.zernio.com/v2/post-jobs" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"type": "import", "csv": "<CSV text>"}'

# Delete up to 100 posts by id (or by "filters", the filters of GET /v2/posts)
curl -X POST "https://api.zernio.com/v2/post-jobs" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"type": "delete", "postIds": ["POST_ID_1", "POST_ID_2"]}'
```

Both answer `202` with a job; follow it at `GET /v2/jobs/{jobId}`.

## Validate Before Publishing

`POST /v2/posts/validations` takes the same body as `POST /v2/posts` (with `platforms`) and creates nothing. `valid` is false when any issue has `severity: error`; `destinations[].characters` gives the counted characters and the limit per destination.
