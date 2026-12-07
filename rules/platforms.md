# Platform-Specific Features

## Supported Platforms

`POST /v2/posts` publishes to these 15 platforms (the `platform` value of each destination is in brackets):

| Platform | Connect with | Features |
|----------|--------------|----------|
| X (`twitter`) | OAuth | Posts, threads, polls, quotes, replies, Articles, images, videos |
| Instagram (`instagram`) | OAuth | Feed, Stories, Reels, carousels, trial Reels |
| Facebook (`facebook`) | OAuth | Page posts, Reels, Stories, link carousels |
| LinkedIn (`linkedin`) | OAuth | Posts, images, videos, PDF documents, polls, reshares |
| TikTok (`tiktok`) | OAuth | Videos and photo posts with privacy controls |
| YouTube (`youtube`) | OAuth | Videos, Shorts |
| Pinterest (`pinterest`) | OAuth | Pins with images or videos |
| Bluesky (`bluesky`) | App password | Posts, threads, images, videos |
| Threads (`threads`) | OAuth | Posts, threads, images, videos |
| Google Business (`googlebusiness`) | OAuth | Updates, events, offers |
| Telegram (`telegram`) | Zernio bot in your channel or group | Messages, images, videos |
| Snapchat (`snapchat`) | OAuth (closed beta, gated behind approval) | Stories, saved Stories, Spotlight |
| WhatsApp (`whatsapp`) | OAuth or credentials | Text and media posts |
| Discord (`discord`) | OAuth | Channel posts, embeds, polls, forum threads, announcements |
| Slack (`slack`) | OAuth | Channel posts, thread replies |

Publishing to Reddit is no longer available (Reddit Ads is not affected). iMessage, LINE and WeChat are messaging channels: use the inbox and broadcasts, not `POST /v2/posts`.

## Platform Options

Each destination in `platforms` takes `platform`, `accountId`, and optionally `customContent`, `customMedia`, `scheduledFor` and `platformOptions`. v1's `platformSpecificData` is refused in v2: use `platformOptions`. An unknown option answers `400` naming it.

```json
{
  "platforms": [
    {
      "platform": "instagram",
      "accountId": "ACCOUNT_ID",
      "platformOptions": { "firstComment": "First!" }
    }
  ]
}
```

### X (`twitter`)

```json
{
  "platformOptions": {
    "threadItems": [
      { "content": "First tweet" },
      { "content": "Second tweet" },
      { "content": "Third tweet", "mediaItems": [{ "type": "image", "url": "https://..." }] }
    ]
  }
}
```

- `threadItems`: the complete thread in order, including the first post as item 0. When set, the top-level `content` is not published.
- `poll`: `{ "options": ["A", "B"], "durationMinutes": 1440 }` (2 to 4 options, 5 to 10080 minutes). Not with media or `threadItems`.
- `replyToTweetId`, `quoteTweetId` (not with media or poll), `replySettings` (`following`, `mentionedUsers`, `subscribers`, `verified`).
- `article`: a long-form X Article (`title`, `content_state`, optional `mode` `publish` or `draft`, `cover`). Not with media or other tweet options.
- `longVideo`, `geoRestriction` (`{ "countries": ["US"] }`), `paidPartnership`, `madeWithAi`, `sensitiveMedia` (`adultContent`, `graphicViolence`, `other`), `mediaTaggedUsers` (up to 10 usernames, photos only).

### Instagram (`instagram`)

```json
{
  "platformOptions": {
    "contentType": "story",
    "firstComment": "First comment!",
    "collaborators": ["username"],
    "shareToFeed": true,
    "userTags": [{ "username": "user", "x": 0.5, "y": 0.5 }],
    "trialParams": { "graduationStrategy": "SS_PERFORMANCE" },
    "audioName": "My Custom Audio",
    "thumbOffset": 5000
  }
}
```

- `contentType: "story"` publishes a Story. Leave it out for a feed post, carousel or Reel: the media decides.
- `trialParams.graduationStrategy`: `MANUAL` or `SS_PERFORMANCE` (trial Reels, shown to non-followers first).
- `audioName` renames the original audio of a Reel (once). `thumbOffset` (ms) or `thumbnailUrl` sets the Reel cover.
- `collaborators` (up to 3), `userTags` (`username`, `x`, `y`, `mediaIndex`), `productTags` (`productId`, `x`, `y`, `mediaIndex`).
- Also: `audioConfiguration` (`audioId`, `audioVolume`, `videoVolume`), `muteAudio`, `isAiGenerated`, `isPaidPartnership`, `brandedContentSponsors` (up to 2), `commentsEnabled`, `locationId`.

### TikTok (`tiktok`)

```json
{
  "platformOptions": {
    "privacyLevel": "PUBLIC_TO_EVERYONE",
    "allowComment": true,
    "allowDuet": true,
    "allowStitch": true,
    "contentPreviewConfirmed": true,
    "expressConsentGiven": true,
    "commercialContentType": "none",
    "videoMadeWithAi": false,
    "videoCoverTimestampMs": 1000
  }
}
```

- `privacyLevel`: one of the values TikTok returns for the account (for example `PUBLIC_TO_EVERYONE`, `SELF_ONLY`).
- `draft: true` sends the post to the TikTok Creator Inbox instead of publishing.
- `commercialContentType`: `none`, `brand_organic` (your own brand) or `brand_content` (paid partnership, cannot be `SELF_ONLY`). `brandPartnerPromote` and `isBrandOrganicPost` disclose both at once.
- Covers: `videoCoverTimestampMs` (default 1000), `thumbnailUrl`, `photoCoverIndex`.
- Photo posts: `description` (up to 4,000 characters, since photo titles are cut to 90), `autoAddMusic`.
- Business app accounts: `musicSoundInfo` (`musicSoundId`, `musicSoundVolume`, `musicSoundStart`, `musicSoundEnd`), `videoOriginalSoundVolume`, `locationId` with `locationName`, `isAdsOnly`.

### YouTube (`youtube`)

```json
{
  "platformOptions": {
    "title": "Video Title",
    "visibility": "public",
    "firstComment": "Check out my other videos!",
    "containsSyntheticMedia": false
  }
}
```

- `title` (cut to 100 characters, defaults to the first line of the content). The description comes from the content or `customContent`.
- `visibility`: `public`, `private`, `unlisted`.
- Also: `madeForKids`, `notifySubscribers`, `categoryId` (default `22`), `playlistId`, `tags` (replaces the post's tags), `thumbnailUrl`, `defaultLanguage`, `defaultAudioLanguage`.

### LinkedIn (`linkedin`)

```json
{
  "platformOptions": {
    "firstComment": "First comment on the post",
    "disableLinkPreview": false
  }
}
```

- `organizationUrn` posts as an organization (`urn:li:organization:123`). Without it the account's default is used.
- `documentTitle` (PDF posts), `reshareUrl` (reshare a LinkedIn post with your text, not with media), `poll` (`question`, 2 to 4 `options`, `duration` `ONE_DAY`, `THREE_DAYS`, `SEVEN_DAYS`, `FOURTEEN_DAYS`).
- `audience` (organization pages only: `countries`, `geoLocations`, `industries`, `jobFunctions`, `seniorities`, `staffCountRanges`, ...), `geoRestriction`.

### Facebook (`facebook`)

```json
{
  "platformOptions": {
    "contentType": "story",
    "firstComment": "First comment!",
    "pageId": "123456789"
  }
}
```

- `contentType`: `story` (Page Story, 24 hours, one media item) or `reel` (one vertical video, `title` optional). Leave it out for a feed post.
- `carouselCards` (`link`, `name`, `description`, one image per card in `mediaItems`) and `carouselLink` publish a multi-link carousel.
- Also: `draft`, `albumId`, `collaborators` (Reels, Page IDs), `geoRestriction`, `isAiGenerated`, `textFormatPresetId`.

### Threads (`threads`)

```json
{
  "platformOptions": {
    "threadItems": [
      { "content": "First post" },
      { "content": "Second post in thread" },
      { "content": "Third post", "mediaItems": [{ "type": "image", "url": "https://..." }] }
    ]
  }
}
```

`threadItems` includes the first post as item 0. Also: `topicTag`, `firstComment`, `isAiGenerated`.

### Bluesky (`bluesky`)

`threadItems` (same shape as X and Threads) and `langs` (1 to 3 BCP 47 codes).

### Pinterest (`pinterest`)

```json
{
  "platformOptions": {
    "title": "Pin Title",
    "boardId": "1234567890",
    "link": "https://example.com",
    "thumbnailUrl": "https://example.com/cover.jpg"
  }
}
```

- `title`: cut to 100 characters, defaults to the first line of the content.
- `boardId`: the numeric board id, not the name. Without it the account's default board, then its first board, is used. `boardSectionId` needs `boardId`.
- Video Pins: `thumbnailUrl`, or `coverImageKeyFrameTime` (seconds). Also `isAiGenerated`.

### Google Business (`googlebusiness`)

```json
{
  "platformOptions": {
    "callToAction": { "type": "LEARN_MORE", "url": "https://example.com" }
  }
}
```

- `callToAction.type`: `LEARN_MORE`, `BOOK`, `ORDER`, `SHOP`, `SIGN_UP`, `CALL` (`url` required except for `CALL`).
- `topicType`: `STANDARD` (default), `EVENT`, `OFFER`, `ALERT`. `EVENT` and `OFFER` need `event` (`title`, `schedule` with `startDate` and `endDate`); `OFFER` also takes `offer` (`couponCode`, `redeemOnlineUrl`, `termsConditions`).
- `locationId` (for example `locations/123456789`), `languageCode`.

### Telegram (`telegram`)

```json
{
  "platformOptions": {
    "parseMode": "HTML",
    "disableWebPagePreview": false,
    "disableNotification": false,
    "protectContent": false
  }
}
```

`parseMode`: `HTML` (default), `Markdown`, `MarkdownV2`. `messageThreadId` posts into a forum topic. Max 4,096 characters for text, 1,024 for a media caption.

### Snapchat (`snapchat`)

`contentType`: `story` (24 hours, default), `saved_story` (stays on the Public Profile, title up to 45 characters) or `spotlight`.

### Discord (`discord`)

A Discord account posts to its channel: pick the channel by `accountId` (each channel picked on `POST /v2/connections/{connectionId}/complete` becomes its own account, see [connect.md](connect.md)), or move an account to another channel of the server with `PATCH /v2/accounts/{accountId}/destinations/default` (list them with `GET /v2/accounts/{accountId}/destinations`). There is no `channelId` option.

```json
{
  "platformOptions": {
    "embeds": [
      {
        "title": "Release v2.0",
        "description": "Ships today",
        "color": 5814783,
        "fields": [{ "name": "Platform", "value": "All", "inline": true }]
      }
    ],
    "poll": {
      "question": { "text": "Favorite feature?" },
      "answers": [
        { "pollMedia": { "text": "Threads" } },
        { "pollMedia": { "text": "Polls" } }
      ],
      "duration": 24,
      "allowMultiselect": false
    },
    "webhookUsername": "My Brand",
    "webhookAvatarUrl": "https://example.com/logo.png",
    "crosspost": true,
    "threadFromMessage": { "name": "Discussion", "autoArchiveDuration": 1440 }
  }
}
```

- `embeds`: up to 10, 6,000 characters in total (`title`, `description`, `url`, `timestamp`, `color` as a decimal integer, `image.url`, `thumbnail.url`, `footer.text`/`iconUrl`, `author.name`/`url`/`iconUrl`, `fields`).
- `poll`: 1 to 10 answers, `duration` in hours (default 24). Not with media.
- `forumThreadName` is required on a forum channel; `forumAppliedTags` up to 5 tag ids.
- `threadFromMessage.autoArchiveDuration`: `60`, `1440`, `4320` or `10080` minutes; `rateLimitPerUser` 0 to 21600 seconds.
- `crosspost` (announcement channels), `tts`, `webhookUsername`, `webhookAvatarUrl` (defaults come from the account settings, `PATCH /v2/accounts/{accountId}/settings`).

### Slack (`slack`)

`threadTs` (reply in a thread), `unfurlLinks`, `unfurlMedia`, `username`, `iconUrl`.

### WhatsApp (`whatsapp`)

No platform options.
