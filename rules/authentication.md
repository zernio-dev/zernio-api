# Authentication

## API Key Format

```
sk_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6
```

- Prefix: `sk_`
- Length: 67 characters
- Get yours at: [zernio.com/dashboard/api-keys](https://zernio.com/dashboard/api-keys)
- The same key works on API v2 (`https://api.zernio.com/v2`) and on API v1 (`https://zernio.com/api/v1`, deprecated, supported until March 7, 2027). OAuth access tokens work on v2 the same way.

## Usage Examples

### curl

```bash
curl "https://api.zernio.com/v2/profiles?limit=20" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### TypeScript

```typescript
const response = await fetch('https://api.zernio.com/v2/profiles?limit=20', {
  headers: {
    'Authorization': `Bearer ${process.env.ZERNIO_API_KEY}`
  }
});
const { data, pagination } = await response.json();
// data: [{ id, name, description, color, timezone, externalId, isDefault, ... }]
// pagination: { nextCursor, hasMore }
```

### Python

```python
import requests

response = requests.get(
    'https://api.zernio.com/v2/profiles',
    params={'limit': 20},
    headers={'Authorization': f'Bearer {api_key}'}
)
profiles = response.json()['data']
```

## Verify a Key

`GET /v2/auth/verify` (replaces v1 `GET /v1/auth/verify` and `GET /v1/users/me`) describes the key:

```json
{
  "key": { "id": "...", "permission": "read-write", "scope": "full", "profileIds": [], "disabledResourceGroups": [] },
  "user": { "id": "...", "name": "Jane", "email": "jane@example.com" },
  "team": { "ownerId": "...", "plan": "..." },
  "workspace": { "id": "...", "name": "My Workspace" },
  "limits": { "requestsPerMinute": 600, "remaining": 597, "resetAt": "2026-12-07T12:27:00.000Z" }
}
```

`key.permission` is `read-write` or `read`; `key.scope` is `full` or `profiles` (then `profileIds` lists the profiles the key can reach).

## Core Concepts

```
Profile (brand/project)
  └── Account (connected social account)
        └── Post (content to publish)
```

- **Profile** - Container that groups social accounts (think "brand" or "project")
- **Account** - Connected social media account (Twitter, Instagram, etc.)
- **Post** - Content to publish, can target multiple accounts at once

## Profiles

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v2/profiles` | List profiles (cursor) |
| `POST` | `/v2/profiles` | Create profile (`Idempotency-Key` required) |
| `GET` | `/v2/profiles/{profileId}` | Get profile |
| `PATCH` | `/v2/profiles/{profileId}` | Update profile |
| `DELETE` | `/v2/profiles/{profileId}` | Delete profile: `202` with a `profile_delete` job (`Idempotency-Key` required). `409 invalid_resource_state` while it has active accounts or a phone number |

A profile has `id`, `name`, `description`, `color`, `timezone`, `externalId`, `isDefault`, `createdAt`, `updatedAt`.
