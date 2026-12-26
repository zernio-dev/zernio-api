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

## Invite a teammate

To create a link without emailing anyone, omit `emails`. Use an unrestricted full-access key with permission to invite. Set `IDEMPOTENCY_KEY` to a new UUID and reuse it only for retries of this invitation.

```bash
curl -X POST https://api.zernio.com/v2/team/invitations \
  -H "Authorization: Bearer $ZERNIO_API_KEY" \
  -H "Idempotency-Key: $IDEMPOTENCY_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scope":"profiles","profileIds":["64f0a1b2c3d4e5f6a7b8c9d0"]}'
```

Use real profile IDs for the intended access. Read `inviteUrl` from the `201` response and treat it as private. `scope: "all"` grants access to all profiles.
