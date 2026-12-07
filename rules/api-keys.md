# API Keys

Programmatic lifecycle for Bearer tokens. The full key value is returned **once, at creation time**: store it immediately. List calls only return a `keyPreview` like `sk_12345678...abcdef01`.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/api-keys` | List keys (preview only, cursor) |
| POST   | `/v2/api-keys` | Create a new key |
| DELETE | `/v2/api-keys/{keyId}` | Revoke permanently; answers `{ "id": "...", "deleted": true }` |

Only a full-access API key that is not restricted or handed over, of a member who can manage API keys, can manage keys (`403 insufficient_permissions` otherwise).

## Create

```bash
curl -X POST https://api.zernio.com/v2/api-keys \
  -H "Authorization: Bearer YOUR_MASTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Analytics Read-Only",
    "scope": "profiles",
    "profileIds": ["6507a1b2c3d4e5f6a7b8c9d0"],
    "permission": "read",
    "expiresIn": 90
  }'
```

| Field | Values | Default | Notes |
|-------|--------|---------|-------|
| `name` | string | | **Required.** Display label. |
| `scope` | `full`, `profiles` | `full` | `full` = all profiles; `profiles` = restricted to `profileIds[]`. |
| `profileIds` | array | | **Required when `scope: profiles`.** |
| `permission` | `read-write`, `read` | `read-write` | `read` makes the key read-only. |
| `expiresIn` | integer | | Days until expiry. Omit for a non-expiring key. |
| `disabledResourceGroups` | array | | Groups the key cannot use (`publishing`, `engagement`, `messages`, `contacts`, `analytics`, `ads`, `telephony`, `accounts`, `billing`, `webhooks`, `commerce`, ...). Such a restricted key starts with `zrk_`. |

The answer is the key resource (`id`, `name`, `keyPreview`, `scope`, `profileIds`, `permission`, `expiresAt`, ...) plus `key`, the full value: save it now, it won't be shown again. The key's owner is emailed about it.

## Delete

```bash
curl -X DELETE https://api.zernio.com/v2/api-keys/KEY_ID \
  -H "Authorization: Bearer YOUR_MASTER_API_KEY"
```

Revocation takes effect immediately. A revoked key cannot be restored.

## Security notes

- Narrow `scope`, `permission` and `disabledResourceGroups` for third-party or automation keys. A read-only, profile-scoped key is safe to hand to a reporting integration.
- Rotate keys periodically by creating a new one, deploying it, then deleting the old one.
- The same key value is never returned a second time: if you lose it, delete and recreate.
