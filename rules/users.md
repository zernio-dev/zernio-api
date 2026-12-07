# Team Members & Invites

## Team Members

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/team/members` | List the members of the team, the owner included (cursor) |
| GET    | `/v2/auth/verify` | Who the calling key belongs to (`user`, `team`, `workspace`; replaces `GET /v1/users/me`) |

```bash
curl "https://api.zernio.com/v2/team/members?limit=50" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

```json
{
  "data": [
    {
      "id": "USER_ID",
      "name": "Jane",
      "image": null,
      "role": "owner",
      "isOwner": true,
      "profileAccess": "all",
      "profileIds": [],
      "disabledResourceGroups": [],
      "createdAt": "2026-01-15T10:30:00.000Z",
      "lastLoginAt": "2026-12-06T08:00:00.000Z"
    }
  ],
  "pagination": { "nextCursor": null, "hasMore": false }
}
```

- `role`: `owner`, `admin`, `billing_admin`, `member`, `viewer`, `approver`.
- `profileAccess`: `all`, or `restricted` with the `profileIds` the member can reach. Emails are not returned.
- There is no get-by-id: v1 `GET /v1/users/{userId}` maps to this list; find the member by `id`.

## Invites (still on v1)

Creating an invite link has no v2 operation yet. Keep calling v1 at `https://zernio.com/api/v1`:

| Method | Path | Purpose |
|--------|------|---------|
| POST   | `/v1/invite/tokens` | Create invite token + URL (v1 only) |

```bash
# Invite with access to specific profiles
curl -X POST https://zernio.com/api/v1/invite/tokens \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "scope": "profiles",
    "profileIds": ["64f0a1b2c3d4e5f6a7b8c9d0", "64f0a1b2c3d4e5f6a7b8c9d1"]
  }'

# Invite with access to all profiles
# {"scope": "all"}
```

Response (v1 shape):
```json
{
  "token": "inv_abc123def456ghi789",
  "scope": "profiles",
  "invitedProfileIds": ["..."],
  "expiresAt": "2024-11-08T10:30:00Z",
  "inviteUrl": "https://zernio.com/invite/inv_abc123def456ghi789"
}
```

- `scope: profiles` requires a non-empty `profileIds[]`. All IDs must be owned by the authenticated user (`403` otherwise).
- Invites are **single-use** and expire after 7 days.
- Share `inviteUrl` with the invitee: they sign up or log in at that link and the profile access is attached automatically.
