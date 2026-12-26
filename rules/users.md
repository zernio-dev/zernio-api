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

In a Personal workspace, invite the first teammate from the dashboard. For a team workspace, set `ZERNIO_API_KEY` to an unrestricted full-access key for someone with permission to invite. Omit `emails` to create a link without emailing anyone.

Replace the sample ID with a profile `id` from `GET /v2/profiles`. Set `IDEMPOTENCY_KEY` to a new UUID and reuse it only for retries of this invitation.

```bash
curl -X POST https://api.zernio.com/v2/team/invitations \
  -H "Authorization: Bearer $ZERNIO_API_KEY" \
  -H "Idempotency-Key: $IDEMPOTENCY_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scope":"profiles","profileIds":["64f0a1b2c3d4e5f6a7b8c9d0"]}'
```

Read `inviteUrl` from the `201` response and treat it as private. `scope: "all"` grants access to all profiles.

In v1, `POST /v1/invite/tokens` returns a single-use `inviteUrl` that expires after seven days. For `scope: "profiles"`, include at least one profile you own in `profileIds`. The v1 response also includes `token`, `scope`, `invitedProfileIds` and `expiresAt`.
