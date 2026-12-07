# Twitter / X Engagement

Actions beyond posting: search, read, retweet, bookmark, follow. The account is in the path.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/channels/x/{accountId}/search?query=...` | Search public tweets of the last 7 days (cursor; `sinceId` to poll) |
| GET    | `/v2/channels/x/{accountId}/tweets/{tweetId}` | Read one tweet |
| POST   | `/v2/channels/x/{accountId}/retweets` | Retweet (`tweetId`) |
| DELETE | `/v2/channels/x/{accountId}/retweets/{tweetId}` | Undo retweet |
| POST   | `/v2/channels/x/{accountId}/bookmarks` | Bookmark (`tweetId`) |
| DELETE | `/v2/channels/x/{accountId}/bookmarks/{tweetId}` | Remove bookmark |
| POST   | `/v2/channels/x/{accountId}/follows` | Follow (`userId`, numeric) |
| DELETE | `/v2/channels/x/{accountId}/follows/{userId}` | Unfollow |

## Examples

```bash
# Retweet
curl -X POST https://api.zernio.com/v2/channels/x/ACCOUNT_ID/retweets \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tweetId": "1234567890"}'
# -> { "tweetId": "1234567890", "retweeted": true }

# Bookmark
curl -X POST https://api.zernio.com/v2/channels/x/ACCOUNT_ID/bookmarks \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tweetId": "1234567890"}'

# Follow
curl -X POST https://api.zernio.com/v2/channels/x/ACCOUNT_ID/follows \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"userId": "44196397"}'
# -> { "userId": "44196397", "following": true, "pendingFollow": false }

# Undo a retweet
curl -X DELETE https://api.zernio.com/v2/channels/x/ACCOUNT_ID/retweets/1234567890 \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Notes

- `tweetId` takes the numeric id or a tweet URL (URL-encoded in a path).
- **Rate limits:** X limits how many retweets an account makes in a window and answers its own error past it (a `429` without `error.details.scope`).
- **Scopes:** bookmarks need the account connected with X's bookmark permission.
- **Protected accounts:** following a protected user answers `pendingFollow: true` until they approve.
- `userId` must be the **numeric** X user id (not the username).
- To reply to a tweet found with search, pass its `id` as `platformOptions.replyToTweetId` in `POST /v2/posts`.
