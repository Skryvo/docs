# Briefing

> What went live, what is taking off, what waits for you, which channels to fix and what your plan still allows.

| | |
|---|---|
| MCP tool | `briefing` |
| REST routes | `GET /api/v1/agent/briefing`, `GET /api/v1/agent/balance` |
| Earlier names | `balance`, still answered with their old arguments. |
| Changes anything | No. It reads, or returns a draft for the person to see. |
| Cost | Free. |

## What it does

Across every brand the person reaches, or the one `brand` names (by name or id): posts that went live since `since` (ISO 8601; omitted, the last day), posts taking off against the account's usual engagement, what needs the person (posts and replies waiting for their yes, messages to answer, overdue ones, posts that didn't go out), channels to reconnect with the reason and a `fix_url`, and this month's balance. `say` is a sentence to read aloud; `detail=true` lists more of each.
Each brand lists posts that went live since `since`, posts doing at least twice their account's usual, posts and replies waiting for the person's yes, inbox items and overdue ones, posts that did not go out in the last week, channels to reconnect with the reason and a `fix_url`, and the month's balance.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `brand` | string | No | A brand by name or id; omitted, the person's default brand. |
| `since` | string | No | ISO 8601; omitted, the last day. |
| `detail` | boolean | No | true gives every field and the full lists. |

## Example

An agent calls `briefing` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{}
```

A script makes the same call over REST with an API key:

```bash
curl "https://api.skryvo.ai/api/v1/agent/briefing" \
  -H "Authorization: Bearer $SKRYVO_API_KEY"
```

The reply:

```json
{
  "say": "One post went live since 15 December 2026 at 09:00. Two things need you.",
  "since": "2026-12-15T09:00:00+00:00",
  "brands": [
    {
      "id": "bv_crumb",
      "name": "Crumb Bakery",
      "went_live": 1,
      "live": [
        {
          "id": "c1a2b3c4d5",
          "platform": "linkedin",
          "text": "We just opened our new studio in Leeds.",
          "url": "https://www.linkedin.com/feed/update/urn:li:share:1",
          "at": "2026-12-15T09:00:00+00:00"
        }
      ],
      "taking_off": [],
      "needs_you": {
        "approvals": 1,
        "inbox": 1,
        "inbox_overdue": 0,
        "failed": 0
      },
      "failed": [],
      "channels_to_fix": []
    }
  ],
  "left": {
    "generations": 41,
    "image_credits": 180,
    "resets_at": "2026-12-01T00:00:00+00:00"
  }
}
```

## What it costs

Free. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/briefing/
