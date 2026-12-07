# Account Groups

Group social accounts for bulk operations in your UI (e.g. "Marketing Accounts", "Personal Brand"). Groups are a thin organizational layer: they don't change account behavior, they just label sets of account ids. A group can hold accounts from several profiles.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/accounts/groups` | List groups (cursor) |
| POST   | `/v2/accounts/groups` | Create (`name` + `accountIds[]`, at least one; `Idempotency-Key` required) |
| PATCH  | `/v2/accounts/groups/{groupId}` | Rename or replace `accountIds` |
| DELETE | `/v2/accounts/groups/{groupId}` | Delete group (accounts unaffected); answers `{ "id": "...", "deleted": true }` |

A name already used answers `409 account_group_name_conflict`. A key limited to some profiles sees only the groups whose accounts all live in those profiles.

```bash
curl -X POST https://api.zernio.com/v2/accounts/groups \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Marketing Accounts",
    "accountIds": ["64e1f0a9e2b5af0012ab34cd", "64e1f0a9e2b5af0012ab34ce"]
  }'
# -> 201 { "id": "GROUP_ID", "name": "Marketing Accounts", "accountIds": [...], "createdBy": "...", "createdAt": "...", "updatedAt": "..." }
```

`PATCH /v2/accounts/groups/{groupId}` accepts partial updates: send only `name`, only `accountIds`, or both.
