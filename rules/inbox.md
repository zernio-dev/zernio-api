# Inbox

Unified DMs, comments, and reviews across all messaging-capable platforms. Inbox access is included on usage-based plans; legacy plans need the Inbox add-on.

## Conversations & Messages (DMs)

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/conversations` | List conversations across all accounts (cursor) |
| GET    | `/v2/conversations/{conversationId}` | Conversation details |
| PATCH  | `/v2/conversations/{conversationId}` | Archive / reopen (`{"status": "archived"}` or `"active"`) |
| GET    | `/v2/conversations/{conversationId}/messages` | List messages (cursor, `sort=sent-asc` or `sent-desc`) |
| POST   | `/v2/messages` | Send a message in a conversation, or start one (`Idempotency-Key` required) |
| PATCH  | `/v2/conversations/{conversationId}/messages/{messageId}` | Edit a message you sent (Telegram, iMessage) |
| DELETE | `/v2/conversations/{conversationId}/messages/{messageId}` | Delete a message you sent |
| POST   | `/v2/conversations/{conversationId}/typing-indicators` | Typing indicator |
| POST   | `/v2/conversations/{conversationId}/messages/{messageId}/reactions` | Add reaction (`emoji`) |
| DELETE | `/v2/conversations/{conversationId}/messages/{messageId}/reactions` | Remove reaction |

The conversation `id` is Zernio's id and is enough on its own: v2 calls do not take `accountId` next to it. `platformConversationId` is the thread id on the platform.

### List conversations

```bash
curl "https://api.zernio.com/v2/conversations?platform=instagram&status=active&limit=50" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

```json
{
  "data": [
    {
      "id": "CONVERSATION_ID",
      "platform": "instagram",
      "accountId": "ACCOUNT_ID",
      "accountUsername": "mybrand",
      "platformConversationId": "...",
      "participantId": "...",
      "participantName": "Jane",
      "participantUsername": "jane",
      "participantPicture": "https://...",
      "status": "active",
      "lastMessage": "Hi!",
      "updatedTime": "2026-12-07T10:00:00.000Z"
    }
  ],
  "pagination": { "nextCursor": "...", "hasMore": true },
  "meta": { "accountsQueried": 3, "accountsFailed": 0, "failedAccounts": [] }
}
```

Filter by `profileId`, `accountId`, `platform`, `status` (`active`/`archived`), `tags` (contact tags), `unread=true`, `folder=requests` (Facebook Page message requests, one page). Set `sort` (`last-message-desc` by default, or `last-message-asc`).

Use `include=unreadCount,adAttribution` for unread counts and ad attribution. For an unread badge, send `unread=true&include=total&limit=1` and read `pagination.total.count`. `meta.failedAccounts` names accounts that could not be read (for example one that must be reconnected).

**Twitter/X limitation:** encrypted X Chat messages are not exposed by X's API, so some X conversations show only outgoing messages or none.

### Send message

```bash
# Reply in a conversation: plain text + quick replies (Meta)
curl -X POST https://api.zernio.com/v2/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "conversationId": "CONVERSATION_ID",
    "message": "Pick an option",
    "quickReplies": [
      { "title": "Pricing", "payload": "PRICING" },
      { "title": "Support", "payload": "SUPPORT" }
    ]
  }'
# -> { "conversationId": "...", "messageId": "...", "messageIds": ["..."] }

# Attachment via public URL (upload local files first with POST /v2/media/uploads)
# {"conversationId": "...", "attachmentUrl": "https://...", "attachmentType": "image"}

# Start a conversation (WhatsApp, SMS, RCS, iMessage, X, Bluesky, Slack, email)
curl -X POST https://api.zernio.com/v2/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"accountId": "X_ACCOUNT_ID", "toUsername": "jack", "message": "Hello"}'
```

- Starting a conversation: `accountId` with `to` (phone number in international format, email, Slack member id, X user id) or `toUsername` (X username, Bluesky handle). X checks that the recipient accepts DMs unless `skipDmCheck: true` (`422 dm_not_allowed`). On non-WhatsApp platforms a start takes `message` only (plus `subject` and `cc` on email, `mediaUrls` and `sendAt` on SMS, `rcs` on RCS): send the rest with the new `conversationId`.
- WhatsApp: a number with no conversation needs `template` (or `category`), and a contact outside the 24-hour window needs an approved `template` (`400 template_required`).
- Replying to a Facebook or Instagram message request accepts it.
- The same `Idempotency-Key` returns the first result instead of sending twice.

**Option matrix:**

| Field | Purpose | Platforms |
|-------|---------|-----------|
| `quickReplies` | Up to 13, mutually exclusive with `buttons` | Meta |
| `buttons` | Up to 3, types `url` / `postback` / `phone` (FB only) | Meta |
| `template` | Generic carousel (Meta) or a WhatsApp template (`name`, `language`, `components`) | Instagram, Facebook, WhatsApp |
| `interactive` | WhatsApp `list` / `cta_url` (Meta Cloud API verbatim) | WhatsApp |
| `flow` | A button that opens a WhatsApp Flow (`flowId`, `cta`, `body`, `action`, `actionPayload`), sent alone | WhatsApp |
| `location`, `contacts`, `sticker`, `voiceNote` | Rich content | Where the platform supports it |
| `replyMarkup` | Telegram inline / reply keyboard | Telegram |
| `messagingType` + `messageTag` | Send outside the 24h window (`HUMAN_AGENT`, ...) | Facebook, Instagram |
| `replyTo` | Quote-reply to a platform message id (WhatsApp `wamid`, Telegram message id) | WhatsApp, Telegram |

### Edit / delete messages

- **Edit:** Telegram (`text` and/or `replyMarkup`) and iMessage (`text`, within 15 minutes).
- **Delete:** your own sent messages, where the platform allows it.

### Reactions

`{"emoji": "👍"}` on Telegram, WhatsApp, Slack, Instagram, Facebook and iMessage.

## Comments

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/comments/posts` | Posts with comments, across accounts (cursor) |
| GET    | `/v2/comments?accountId=...&postId=...` | Comments of a post (`parentCommentId` for replies of one comment) |
| POST   | `/v2/comments` | Top-level comment on a post (`Idempotency-Key` required) |
| POST   | `/v2/comments/{commentId}/replies` | Reply to a comment (`Idempotency-Key` required) |
| PATCH  | `/v2/comments/{commentId}` | Hide, like, pin or moderate, one change per call |
| DELETE | `/v2/comments/{commentId}` | Delete a comment |
| POST   | `/v2/comments/{commentId}/private-replies` | Private DM to the commenter (Facebook, Instagram; `Idempotency-Key` required) |

`postId` takes a Zernio post id or the platform post id. Each comment's `id` (`{accountId}:{postId}:{commentId}`) is what the other comment operations take, URL-encoded in the path; `platformCommentId` is the platform's id.

```bash
# Reply to a comment
curl -X POST "https://api.zernio.com/v2/comments/COMMENT_ID/replies" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"text": "Thanks!"}'
# -> 201 { "id": "...", "platformCommentId": "...", "platform": "instagram", "isReply": true }

# Hide a comment
curl -X PATCH "https://api.zernio.com/v2/comments/COMMENT_ID" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"hidden": true}'
```

`PATCH /v2/comments/{commentId}` fields: `hidden` (Facebook, Instagram, Threads, X, TikTok), `liked` (Facebook, Instagram, X, Bluesky, LinkedIn, TikTok; LinkedIn takes `reactionType`, Bluesky `cid` to like and `likeUri` to unlike), `pinned` (TikTok for Business), `moderationStatus` (`published`, `rejected`, `heldForReview`) and `banAuthor` (YouTube).

### Private reply (Instagram + Facebook)

Turn a public comment into a private DM. **One reply per comment, within 7 days.**

```bash
curl -X POST "https://api.zernio.com/v2/comments/COMMENT_ID/private-replies" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"text": "Hi, reaching out privately."}'
# -> 201 { "messageId": "...", "platform": "instagram" }
```

`quickReplies` (up to 13) or `buttons` (1 to 3) can go with the text.

## Reviews

Google Business and Facebook Pages.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/reviews` | List reviews (cursor, newest first) |
| GET    | `/v2/reviews/{reviewId}` | One review |
| POST   | `/v2/reviews/{reviewId}/replies` | Reply, or replace the existing reply (`text`, up to 4,000 characters) |
| DELETE | `/v2/reviews/{reviewId}/replies` | Delete the reply |

Filters: `accountId`, `profileId`, `platform` (`googlebusiness`, `facebook`), `minRating`, `maxRating`, `hasReply`, `recommendation` (Facebook). `include=summary` adds rating counts and the average on the first page; `include=total` adds `pagination.total`. Each review's `id` is `{accountId}:{reviewId}`.

To sort reviews by rating, pass `sort=rating-desc` or `sort=rating-asc` to `GET /v2/reviews`. Omit `updatedSince` when sorting. The v1 equivalent uses `sortBy=rating` and `sortOrder` on `GET /v1/inbox/reviews`.

## Chat config (messaging profile)

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/accounts/{accountId}/messaging-profile` | Persistent menu, Get Started, greeting, ice breakers, Telegram commands |
| PATCH  | `/v2/accounts/{accountId}/messaging-profile` | Set parts of it; `null` deletes a part |

Fields: `menu` (Facebook and Instagram, per locale), `getStarted` (Facebook), `greeting` (Facebook), `iceBreakers` (up to 4 questions per locale; Instagram takes one entry, locale `default`), `commands` (Telegram).

```bash
curl -X PATCH "https://api.zernio.com/v2/accounts/ACCOUNT_ID/messaging-profile" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "commands": [
      { "command": "help", "description": "Show help" },
      { "command": "pricing", "description": "See pricing plans" }
    ]
  }'
```

## Media for messages

Upload a local file with `POST /v2/media/uploads` (see `media.md`) and pass the resulting `url` as `attachmentUrl`.

## Migrating conversations

- As with `GET /v1/inbox/conversations`, pass `updatedSince` (ISO timestamp with offset) to `GET /v2/conversations` for incremental sync. Omit `sort`, `include=total`, `unread=true` and `folder=requests`.
- Update records by `id` because results can repeat. Finish paging and retry any accounts in `meta.failedAccounts` with the original `updatedSince` and their `accountId` before saving the last page's `sync.nextUpdatedSince` for the next run.
- Send `POST /v2/messages` with an `Idempotency-Key` and the recipient or conversation fields [above](#send-message). In JSON, use `attachmentUrl` for a file or `mediaUrls` for SMS. For a local file, use `multipart/form-data` with `attachment` and keep the whole request under about 4 MB.
- Move WhatsApp template fields from `POST /v1/inbox/conversations` (`templateName`, `templateLanguage`, `templateParams`) into `template` (`name`, `language`, `components`).
- To refresh an attachment, call `GET /v2/conversations/{conversationId}/messages/{messageId}/attachments/{index}` with the platform message ID and zero-based index. Read `url` and `refreshed` from the `200` response. The v1 route under `/v1/inbox/conversations` requires `accountId` and defaults to a `302` redirect.
- Subscribe to `message.received`, `comment.received` and `review.new` through [v2 webhooks](webhooks.md).
