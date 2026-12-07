# Automations, Sequences & Comment Automations

In v2 every kind of automation lives under `/v2/automations`: ad rules, event automations, scheduled checks, sequences, comment to DM and flows. v1's `/v1/sequences` and `/v1/comment-automations` routes map onto it.

## Automations (`/v2/automations`)

| Kind (`kind`) | `trigger.type` |
|------|----------------|
| `event` (a post failed, an order came in...) | The event, e.g. `post.failed` |
| `scheduled` (scheduled check of recent posts, e.g. boost winners) | `schedule` with `subjects.each: "post"` |
| `ad_rule` (campaigns, ad sets, ads, keywords, search terms) | `schedule` with `subjects.each`: `campaign`, `adset`, `ad`, `keyword` or `search_term` |
| `sequence` | `enrollment` |
| `comment` (comment to DM) | `comment.keyword`, `comment.live`, `story.reply`, `story.mention` |
| `workflow` (flows built in the workflow builder) | `inbound_message`, `api_call`, `whatsapp_event`, `referral`, `story_mention`, `comment`, `reaction`, `lead_received` |

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/automations/catalog` | Every trigger, event, filter, condition and step, plus the full JSON `schema` of an automation |
| GET    | `/v2/automations?kind=...` | List automations of one kind (cursor; `profileId`, `q`). Items leave out `graph` |
| POST   | `/v2/automations` | Create (`Idempotency-Key` required) |
| GET    | `/v2/automations/{automationId}` | Get (with `version`) |
| PATCH  | `/v2/automations/{automationId}` | Replace the top-level fields you send (`If-Match: <version>`) |
| DELETE | `/v2/automations/{automationId}` | Delete |
| POST   | `/v2/automations/{automationId}/activate` / `pause` | Turn on / off |
| POST   | `/v2/automations/{automationId}/enrollments` | Enroll contacts in a sequence (job, `Idempotency-Key` required) |
| DELETE | `/v2/automations/{automationId}/enrollments/{contactId}` | Unenroll |
| GET    | `/v2/automations/{automationId}/runs` | Runs of any kind (sequence enrollments, comment-to-DM triggers, ad rule checks) |
| GET    | `/v2/automations/{automationId}/runs/{runId}` | One run with its steps |
| POST   | `/v2/automations/previews`, `/v2/automations/backtests` | Try an ad rule draft (backtest replays the last 30 days) |

```bash
curl -X POST https://api.zernio.com/v2/automations \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Failed Instagram posts to Slack",
    "trigger": {
      "type": "post.failed",
      "profileId": "PROFILE_ID",
      "filter": { "field": "platform", "op": "equals", "value": "instagram" }
    },
    "steps": [{ "type": "notify.send", "to": [{ "accountId": "SLACK_ACCOUNT_ID", "channelId": "C0123456789" }] }],
    "limits": { "cooldown": "1h" }
  }'
# -> 201 { "id": "AUTOMATION_ID", "kind": "event", "name": "...", "status": "active", "version": "...", ... }
```

- Event steps: `notify.send`, `messages.send`, `workflows.start`, `sequences.enroll`, `webhook.call`, `contacts.tag`.
- `PATCH` replaces each top-level field you send (to change one step, send all of `steps`), with the `version` you read as `If-Match` (`409 automation_stale` if someone saved since). An automation keeps its kind.
- A refused automation answers `400` with every problem and its JSON path in `error.details.problems`. `warnings` on the answer lists settings saved but without effect.
- Ad rules stay paused unless created with `status: "active"`; an `approval.request` step makes each change wait for a team member.
- Sequences and comment to DM need inbox access and a key with the `messages` group; flows need a full-access key.

Docs: https://docs.zernio.com/guides/automations

## Sequences

Lifecycle: `draft` → `active` ↔ `paused`. Runs (enrollments) are listed at `/runs`.

### Create

```bash
curl -X POST https://api.zernio.com/v2/automations \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Onboarding 3-day drip",
    "status": "draft",
    "trigger": { "type": "enrollment", "profileId": "PROFILE_ID", "accountId": "WA_ACCOUNT_ID" },
    "steps": [
      {
        "type": "messages.send",
        "after": "0m",
        "template": {
          "name": "welcome_msg",
          "language": "en_US",
          "variableMapping": { "1": { "field": "name" } }
        }
      },
      { "type": "messages.send", "after": "1d", "message": { "text": "Any questions after your first day? Reply here." } },
      { "type": "messages.send", "after": "2d", "template": { "name": "day_3_followup", "language": "en_US" } }
    ],
    "limits": { "stopOn": ["reply", "unsubscribe"] }
  }'
```

**Step shape:**

- `type`: `messages.send`.
- `after`: the wait before this step, as a number and a unit (`s`, `m`, `h`, `d`), e.g. `30m`, `1d`.
- `message` (`text`, `attachments`) for non-WhatsApp channels, or `template` (`name`, `language`, optional `components`, `variableMapping`) for WhatsApp.

**Template variable mapping** (WhatsApp):
```json
"variableMapping": {
  "1": { "field": "name" },
  "2": { "field": "custom", "customValue": "May promo" },
  "3": { "field": "email" }
}
```
Keys are positional (`"1"`, `"2"`...). At send time Zernio resolves each variable from the enrolled contact.

**Exit conditions:** `limits.stopOn` takes `reply` (the contact replies on that channel) and `unsubscribe` (the contact is marked unsubscribed). It replaces v1's `exitOnReply` / `exitOnUnsubscribe`.

A sequence is created active unless `status` is `draft`. Activate it with `POST /v2/automations/{automationId}/activate`.

### Enrolling contacts

```bash
curl -X POST https://api.zernio.com/v2/automations/AUTOMATION_ID/enrollments \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{"contactIds": ["CID1", "CID2", "CID3"]}'
# -> 202 sequence_enrollment job
```

Up to 5,000 contacts. The job's `result.enrolled` counts those enrolled, and `result.failed` lists each one left out, by index, with `already_enrolled`, `unsubscribed`, `no_subscribed_channel` or `enroll_failed`. A sequence with no steps answers `409 invalid_resource_state`.

Unenroll one contact:
```bash
curl -X DELETE https://api.zernio.com/v2/automations/AUTOMATION_ID/enrollments/CONTACT_ID \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Listing enrollments (runs)

```bash
curl "https://api.zernio.com/v2/automations/AUTOMATION_ID/runs?status=live&limit=50" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

A sequence's runs are its enrollments, one per contact, with `subject`, `status` (`live`, `paused`, `completed`, `exited`, `failed`), start and end times, and why it exited or failed.

## Comment to DM (Instagram + Facebook)

Keyword-triggered DM automations on Instagram or Facebook posts. In v2 a comment automation is a `trigger` plus a small `graph` of steps (like, hide, public reply, delay, DM, follow gate...). The easiest way to write one: read an existing one with `GET /v2/automations/{automationId}` (it comes back in the shape `POST` and `PATCH` take), or read the `schema` in `GET /v2/automations/catalog`.

Minimal example (any comment containing "giveaway" gets a DM):

```bash
curl -X POST https://api.zernio.com/v2/automations \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Launch giveaway DM",
    "trigger": {
      "type": "comment.keyword",
      "profileId": "PROFILE_ID",
      "accountId": "IG_ACCOUNT_ID",
      "platformPostId": "17895695665740000",
      "filter": {
        "left": { "var": "comment.text" },
        "op": "matches_text",
        "right": { "keywords": ["giveaway"], "mode": "contains" }
      },
      "entry": ["dm"]
    },
    "graph": {
      "nodes": [
        { "id": "dm", "type": "messages.send", "config": { "via": "trigger", "text": "Thanks for entering! Here is your link: https://example.com/giveaway" } }
      ],
      "edges": []
    },
    "limits": { "repeat": { "mode": "once" } }
  }'
```

- `right.mode`: `contains`, `word` or `exact`; optional `exclude` keywords and `typoTolerance`.
- Other nodes: `like`, `hide`, `reply` (public reply, `publicReplyPolicy` `after_dm` or `always`), `delay`, and the follow gate (`gate`, `gate_wait`, `gate_check`, `nudge`, ...), linked with `edges`.
- `limits.repeat.mode`: `once` or `every_comment`.
- Only **one active automation per post** (`409` otherwise).

### Logs (runs)

```bash
curl "https://api.zernio.com/v2/automations/AUTOMATION_ID/runs?status=failed&limit=50" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Comment-to-DM runs carry a `comment` block: the comment, the DM outcome, the public reply and link clicks. `GET /v2/automations/{automationId}?include=keywordMisses` shows comments that matched no keyword.
