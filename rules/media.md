# Media Upload

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v2/media/uploads` | Start an upload (up to 5 GB): presigned `uploadUrl` plus the public `url` (`Idempotency-Key` required) |
| `POST` | `/v2/media/uploads/{uploadId}/complete` | Confirm the file reached storage |
| `POST` | `/v2/media/validations` | Check a media URL (type, size, dimensions, per-platform limits) |
| `POST` | `/v2/media/preparations` | Convert a file for a platform (job, `Idempotency-Key` required) |

`mediaItems` in posts take public `http(s)` URLs, so a URL you already host needs no upload.

## Upload Flow

```bash
# 1. Start the upload
curl -X POST https://api.zernio.com/v2/media/uploads \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"filename": "image.jpg", "contentType": "image/jpeg"}'
# -> 201 { "id": "UPLOAD_ID", "uploadUrl": "https://...", "url": "https://...", "expiresIn": 3600 }
```

```typescript
const headers = { 'Authorization': `Bearer ${apiKey}`, 'Content-Type': 'application/json' };

// 1. Start the upload
const upload = await fetch('https://api.zernio.com/v2/media/uploads', {
  method: 'POST',
  headers: { ...headers, 'Idempotency-Key': crypto.randomUUID() },
  body: JSON.stringify({ filename: 'image.jpg', contentType: 'image/jpeg' })
}).then((r) => r.json());

// 2. PUT the bytes to uploadUrl with the same Content-Type, within expiresIn seconds
await fetch(upload.uploadUrl, {
  method: 'PUT',
  body: fileBuffer,
  headers: { 'Content-Type': 'image/jpeg' }
});

// 3. Confirm (answers { id, url, status: "completed" }; 404 while the file is not there yet)
const done = await fetch(`https://api.zernio.com/v2/media/uploads/${upload.id}/complete`, {
  method: 'POST',
  headers: { 'Authorization': `Bearer ${apiKey}` }
}).then((r) => r.json());

// 4. Use the url in a post or a message attachment
await fetch('https://api.zernio.com/v2/posts', {
  method: 'POST',
  headers: { ...headers, 'Idempotency-Key': crypto.randomUUID() },
  body: JSON.stringify({
    content: 'Check this out!',
    mediaItems: [{ type: 'image', url: done.url }],
    platforms: [{ platform: 'twitter', accountId: 'ACCOUNT_ID' }],
    publishNow: true
  })
});
```

`contentType` must be an image, video, audio, PDF or subtitle type (for example `image/jpeg`, `image/png`, `image/webp`, `image/gif`, `video/mp4`, `video/quicktime`, `video/webm`, `application/pdf`, `audio/mpeg`).

**Still on v1:** a single-request `multipart/form-data` upload (`POST https://zernio.com/api/v1/media/upload-direct`, max 25 MB) has no v2 equivalent yet. In v2, use the three-step flow above.

## Validate Media

```bash
curl -X POST https://api.zernio.com/v2/media/validations \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/video.mp4"}'
```

Answers `200` with the detected type, format, size, dimensions and `platformLimits`. A failed check is still `200`, with `valid: false` and a `code`: `MEDIA_UNDECODABLE`, `MEDIA_URL_UNREACHABLE` or `MEDIA_URL_NOT_ALLOWED`.

## Prepare Media for a Platform

```bash
curl -X POST https://api.zernio.com/v2/media/preparations \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/video.mp4", "target": "instagram"}'
# -> 202 { "id": "JOB_ID", "type": "media_preparation", "status": "queued", ... }
```

When the job succeeds, `result.url` is the prepared file (`changed: false` when the input already complied). `target`: `instagram`, `instagram_story`, `facebook`, `facebook_reel`, `facebook_story`, `threads`, `tiktok`, `linkedin`, `twitter`, `bluesky`, `pinterest`, `snapchat`, `telegram`, `googlebusiness`, `youtube_thumbnail`. 60 files per hour per team.

## Supported Formats

| Type | Formats | Max Size |
|------|---------|----------|
| Images | JPG, PNG, WebP, GIF | 5MB |
| Videos | MP4, MOV, WebM | 5GB |
| Documents | PDF (LinkedIn only) | 100MB |

## Platform Media Limits

| Platform | Max Images | Max Video | Special |
|----------|-----------|-----------|---------|
| Instagram | 8MB | 100MB stories, 300MB reels | 4:5 to 1.91:1 aspect |
| TikTok | 20MB | 4GB, 10min max | 9:16 strict |
| Twitter | 5MB | 512MB, 2min 20s | 1-4 images |
| LinkedIn | 8MB | 5GB | 20 image carousel |
| YouTube | 2MB thumbnail | 256GB | Resumable upload |
| Facebook | 10MB | 4GB | 10 multi-image |
| Threads | 8MB | 1GB, 5min | 10 carousel |
| Pinterest | 32MB | 2GB | Requires cover image |
| Bluesky | 1MB | 50MB, 3min | 4 images max |
| Snapchat | 20MB | 500MB | AES encryption required |
| Google Business | 5MB | N/A | Images only |
| Telegram | 10MB | 50MB | 4096 char limit |
