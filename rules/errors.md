# Error Handling

## Error Response Format

Every v2 error has the same body:

```json
{
  "error": {
    "code": "unknown_field",
    "type": "invalid_request_error",
    "message": "Unknown field \"page\".",
    "param": "page",
    "issues": [{ "path": "page", "code": "unknown_field", "message": "Unknown field \"page\"." }],
    "accepted": ["limit", "cursor", "status", "profileId", "accountId", "fromDate", "toDate", "externalId", "sort", "include"],
    "requestId": "d5862aee-bf48-48eb-8ad1-1f9be6e09f7c",
    "retryable": false,
    "docUrl": "https://docs.zernio.com/errors/unknown_field"
  }
}
```

- Branch on `error.code` (stable). Never branch on `message` (it can be reworded).
- Retry only when `error.retryable` is true.
- Log `error.requestId` (also sent as the `x-request-id` header) when you contact support.
- `accepted` comes with `unknown_field`; a `429` carries `details.scope`.

## Common Codes

| Status | `error.code` | Meaning |
|--------|--------------|---------|
| 400 | `unknown_field` | A field the operation does not take (v2 inputs are strict). `error.accepted` lists the valid ones |
| 400 | `missing_required_field` | A required field or header is missing (also a missing `Idempotency-Key`) |
| 400 | `invalid_field_value` | Wrong type, format or enum value (also a changed or foreign `cursor`) |
| 400 | `mutually_exclusive_fields` | Two fields that cannot be sent together |
| 400 | `invalid_json_body` | The body is not valid JSON |
| 401 | `missing_credentials` / `invalid_credentials` | No key, or an invalid key |
| 403 | `insufficient_permissions`, `feature_not_available`, `ads_addon_required` | The key or plan cannot do this |
| 404 | `post_not_found`, `account_not_found`, `profile_not_found`, `resource_not_found`, ... | Not found, or not visible to this key |
| 400, 403, 409, 422 | `invalid_resource_state` | The resource is in a state that forbids the action (for example deleting a published post answers 400). Retrying unchanged never succeeds |
| 409 | `duplicate_content` | Same content and media to the same account within 24 hours (`error.details.existingPostId` names the post when you can read it) |
| 409 | `idempotency_conflict` | The first request with this `Idempotency-Key` is still running (`Retry-After` is sent) |
| 409 | `reconnect_required` | The account must be reconnected |
| 413 | `payload_too_large` | Body or file too large |
| 422 | `idempotency_key_reused` | The `Idempotency-Key` was already used with a different request: use a new key |
| 429 | `rate_limited` | A rate limit refused the call (see below) |

## Idempotency

Writes that declare the `Idempotency-Key` header (`x-idempotency: required` in the spec, for example `POST /v2/posts`, `POST /v2/profiles`) refuse a call without it. Send a fresh key (a UUID) per logical request and the same key on its retries: a retry with the same key and body replays the first answer.

## Jobs

Slow operations answer `202`. Poll the job until it ends:

```bash
curl "https://api.zernio.com/v2/jobs/JOB_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

```json
{ "id": "job_post_...", "type": "post_publish", "status": "running", "progress": { ... }, "result": null, "errors": [] }
```

`status` is `queued`, `running`, `succeeded` or `failed`. On `failed`, read `errors`.

## Rate Limits

v1 and v2 share one per-minute budget per billing account:

| Plan | Requests/Minute |
|------|-----------------|
| Free | 60 |
| Build | 120 |
| Accelerate | 600 |
| Unlimited | 1,200 |

Each v2 operation has a cost class (`x-cost-class` in the spec) that sets its weight and how many calls of that class can run at once:

| Cost class | Weight | In flight at once |
|---|---|---|
| `readById` | 1 | no cap |
| `list` | 2 | 20 |
| `search` | 5 | 5 |
| `write` | 2 | 20 |
| `send` | 3 | 10 |
| `live` | 3 | 5 |
| `job` | 10 | 5 |

### Rate Limit Headers

```
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 1796646360
X-RateLimit-Limit: 600
X-RateLimit-Remaining: 597
X-RateLimit-Reset: 1796646360
```

### Handle Rate Limits

A Zernio refusal is `429` `rate_limited` with `Retry-After` and `error.details.scope` (`minute`, `in_flight`, `second`, `team_group`, `team_budget`, `account_route`, `platform_query_target`, `concurrent_analytics_queries`). It did no work, so retrying is safe, writes included. A `429` without `details.scope` comes from the platform and may follow a partial write: read what exists before retrying. On `in_flight`, run fewer calls in parallel.

```typescript
async function fetchWithRetry(url: string, options: RequestInit, attempt = 0): Promise<Response> {
  const response = await fetch(url, options);
  if (response.ok || attempt >= 5) return response;

  const body = await response.clone().json().catch(() => null);
  if (!body?.error?.retryable) return response;

  const retryAfter = Number(response.headers.get('Retry-After'));
  const waitMs = retryAfter > 0 ? retryAfter * 1000 : 1000 * 2 ** attempt;
  await new Promise((resolve) => setTimeout(resolve, waitMs));
  return fetchWithRetry(url, options, attempt + 1);
}
```

## Publishing Logs

Check a post's logs for platform-specific errors:

```bash
curl "https://api.zernio.com/v2/posts/POST_ID/logs?limit=50" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Logs API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v2/logs?type=publishing` | List logs. `type` is required: `publishing`, `connections`, `messaging`, `workflow_event` or `api_request`. Filters: `status`, `platform`, `accountId`, `profileId`, `postId`, `requestId`, `fromDate`, `toDate` |
| `GET` | `/v2/posts/{postId}/logs` | Logs of one post |

Each log has `id`, `type`, `createdAt`, `status`, `action`, `platform`, `accountId`, `postId`, `platformPostId`, `platformPostUrl`, `attemptNumber`, `statusCode`, `errorCode`, `errorMessage`, and more. Both lists use cursor pagination.

## Usage & Quota

```bash
curl "https://api.zernio.com/v2/usage" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Response:
```json
{
  "planName": "Usage-Based",
  "usageBased": true,
  "limits": { "uploadsPerPeriod": null, "profiles": null },
  "connectedAccounts": 31,
  "liveAds": 12,
  "currentPeriod": {
    "messages": 29,
    "automationRuns": 0,
    "websiteEvents": 1,
    "xSpend": { "amountMinor": 0, "currency": "USD" }
  },
  "xSpendLimit": null
}
```

A `null` limit means unlimited. `GET /v2/usage/calls` and `GET /v2/usage/messages` break down voice and message usage.
