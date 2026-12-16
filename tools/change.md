# Change

> Moves a post, changes its words or sends it back with a note; writes or changes a reply. Nothing is sent.

| | |
|---|---|
| MCP tool | `change` |
| REST routes | `PATCH /api/v1/agent/posts/{id}`, `POST /api/v1/agent/posts/{post_id}/review`, `POST /api/v1/agent/inbox/{item_id}/draft` |
| Earlier names | `change_post`, `draft_inbox_reply`, still answered with their old arguments. |
| Changes anything | Yes. A post, article or reply it places waits for the person's yes. |
| Cost | Free; a reply Skryvo writes uses one of the month's inbox replies. |

## What it does

Moves a post that has not gone out, changes its words, or both. `at` moves to the next quarter hour; `text` replaces the post's words on its platform.
Anything changed waits for a new yes; nothing is sent.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `item_id` | string | Yes | A post or reply id. |
| `at` | string | No | ISO 8601 time, moved to the next quarter hour. |
| `text` | string | No | The new words; for a reply, omitted, Skryvo writes one. |
| `note` | string | No | Alone, sends a post waiting for approval back with what should change. |
| `brand` | string | No | A brand by name or id; omitted, the person's default brand. |

## Example

An agent calls `change` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{
  "item_id": "<item_id>",
  "at": "2026-12-22T09:00:00+05:00",
  "text": "The week view is live."
}
```

A script makes the same call over REST with an API key:

```bash
curl -X PATCH "https://api.skryvo.ai/api/v1/agent/posts/$POST_ID" \
  -H "Authorization: Bearer $SKRYVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "at": "2026-11-24T10:15:00+00:00"
}'
```

The reply:

```json
{
  "id": "c1a2b3c4d5",
  "platform": "linkedin",
  "channel_id": "conn_8f2e1a",
  "date": "2026-11-24",
  "time": "10:15",
  "status": "scheduled",
  "reason": null,
  "awaiting_approval": false,
  "approval": null,
  "auto_publish": true,
  "text": "We just opened our new studio in Leeds. Come say hello this Saturday.",
  "topic": "New studio opening",
  "written": true,
  "publish_error": null,
  "posted_url": null,
  "open_in_skryvo": "https://app.skryvo.ai/calendar?date=2026-11-24&post=c1a2b3c4d5"
}
```

## What it costs

Free; a reply Skryvo writes uses one of the month's inbox replies. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/change/
