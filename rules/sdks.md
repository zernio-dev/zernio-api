# SDKs and Direct API Usage

## Node.js SDK

`@zernio/node` 0.3.1 and later has a `v2` namespace next to the unchanged v1 client. Methods are named after the v2 `operationId` and take `query`, `path` and `body`:

```typescript
import Zernio from '@zernio/node';

const zernio = new Zernio();

const page = await zernio.v2.posts.listPosts({ query: { limit: 20 } });
console.log(page.data[0]?.id, page.pagination.nextCursor);

// Every cursor list has an ...All iterator
for await (const post of zernio.v2.posts.listPostsAll({ query: { status: 'scheduled' } })) {
  console.log(post.id);
}

// Jobs
const job = await zernio.v2.media.createMediaPreparation({
  body: { url: 'https://example.com/video.mp4', target: 'instagram' },
});
const finished = await zernio.v2.waitForJob(job, { timeoutMs: 120_000 });
```

The SDK adds an `Idempotency-Key` when the operation requires one and you send none, and throws `ZernioV2Error` (with `status`, `code`, `param`, `requestId`) and `ZernioV2JobError`.

Other SDKs: check that your installed version has a v2 client before relying on it; otherwise call the HTTP API directly as below.

## Direct HTTP

```typescript
const BASE_URL = 'https://api.zernio.com/v2';

class ZernioError extends Error {
  constructor(public status: number, public body: { code: string; message: string; requestId: string; retryable: boolean }) {
    super(body.message);
  }
}

async function zernioApi<T>(endpoint: string, options: RequestInit & { idempotent?: boolean } = {}): Promise<T> {
  const response = await fetch(`${BASE_URL}${endpoint}`, {
    ...options,
    headers: {
      'Authorization': `Bearer ${process.env.ZERNIO_API_KEY}`,
      'Content-Type': 'application/json',
      ...(options.idempotent ? { 'Idempotency-Key': crypto.randomUUID() } : {}),
      ...options.headers,
    },
  });

  const body = await response.json();
  if (!response.ok) throw new ZernioError(response.status, body.error);
  return body as T;
}

// List (cursor pagination)
const { data: posts, pagination } = await zernioApi<{ data: { id: string }[]; pagination: { nextCursor: string | null; hasMore: boolean } }>('/posts?limit=50');

// Create (POST /posts requires an Idempotency-Key)
const newPost = await zernioApi<{ id: string; status: string }>('/posts', {
  method: 'POST',
  idempotent: true,
  body: JSON.stringify({
    content: 'Hello!',
    platforms: [{ platform: 'twitter', accountId: 'ACCOUNT_ID' }],
    publishNow: true
  })
});
```

Reuse the same `Idempotency-Key` when you retry the same request; generate a new one per new request.

## MCP

The v2 MCP server is `https://mcp.zernio.com/v2/mcp`. `https://mcp.zernio.com/mcp` stays on v1 for now.
