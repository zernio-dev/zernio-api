<p align="center">
  <a href="https://zernio.com">
    <img src="https://zernio.com/brand/icon-primary.png" alt="Zernio" width="60">
  </a>
</p>

<h1 align="center">Zernio API Skill</h1>

<p align="center">
  <a href="https://clawhub.ai/mikipalet/zernio-api"><img src="https://img.shields.io/badge/ClawHub-zernio--api-blue" alt="ClawHub"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License"></a>
</p>

Official Claude Code skill for the [Zernio](https://zernio.com) Social Media Scheduling API, on API v2 (`https://api.zernio.com/v2`). API v1 is deprecated and supported until March 7, 2027; the few routes with no v2 operation yet are marked "Still on v1" in the rule files.

## Installation

```bash
npx clawhub@latest install mikipalet/zernio-api
```

## What's Included

- **Authentication** - API key setup and usage
- **Quick Start** - Get posting in 4 steps
- **All Endpoints** - Posts, accounts, profiles, webhooks, media, inbox, ads, conversions, automations
- **Platform-Specific** - Features for each platform
- **Webhooks** - Setup and signature verification
- **Error Handling** - Common errors and solutions
- **Code Examples** - curl, TypeScript, Python

## Platforms

**Posting (15):** Instagram, TikTok, X, LinkedIn, Facebook, YouTube, Threads, Pinterest, Bluesky, Google Business, Snapchat, WhatsApp, Telegram, Discord, Slack

**Messaging only:** iMessage, LINE, WeChat

**Ads (9):** Meta, Google, TikTok, LinkedIn, Pinterest, X, Reddit, OpenAI, Microsoft

## Usage

Once installed, Claude Code will help you with Zernio API integration:

```
/zernio-api
```

## Example Prompts

- "How do I create a post with the Zernio API?"
- "Show me how to set up webhooks"
- "What's the endpoint for connecting a Twitter account?"
- "How do I upload media to Zernio?"

## Quick Example

```typescript
const response = await fetch('https://api.zernio.com/v2/posts', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${process.env.ZERNIO_API_KEY}`,
    'Idempotency-Key': crypto.randomUUID(),
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    content: 'Hello from Zernio API!',
    platforms: [{ platform: 'twitter', accountId: 'ACCOUNT_ID' }],
    publishNow: true
  })
});
```

## Resources

- **Website:** [zernio.com](https://zernio.com)
- **Docs:** [docs.zernio.com/v2](https://docs.zernio.com/v2)
- **OpenAPI spec:** [zernio.com/openapi-v2.json](https://zernio.com/openapi-v2.json)
- **Dashboard:** [zernio.com/dashboard](https://zernio.com/dashboard)
- **API Keys:** [zernio.com/dashboard/api-keys](https://zernio.com/dashboard/api-keys)

## License

MIT

---

*[Zernio](https://zernio.com) - Social Media Scheduling API for Developers*
