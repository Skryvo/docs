# Week view

> A brand's posts for seven days, day by day, with what waits for your yes, what is scheduled and what went out.

| | |
|---|---|
| MCP tool | `week` |
| REST route | `GET /api/v1/agent/week` |
| Earlier names | None. |
| Changes anything | No. It reads, or returns a draft for the person to see. |
| Cost | Free. |

## What it does

The posts of the seven days from `start` (omitted, today) for the brand `brand` names, or every brand the person reaches: each day as the person reads it, then each post's time, platform, words, picture and state (waiting for the person's yes, scheduled, going out, posted, didn't post, needs an account, draft).
Each post's state is one of waiting (for the person's yes), scheduled, going out, posted, didn't post, needs an account, or draft. In apps that show MCP Apps cards, the answer comes with a week view: the seven days with each post's time, platform, words and picture, and a link to the calendar in Skryvo.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `brand` | string | No | A brand by name or id; omitted, the person's default brand. |
| `start` | string | No | YYYY-MM-DD; omitted, today. |

## Example

An agent calls `week` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{}
```

A script makes the same call over REST with an API key:

```bash
curl "https://api.skryvo.ai/api/v1/agent/week" \
  -H "Authorization: Bearer $SKRYVO_API_KEY"
```

The reply:

```json
{
  "say": "2 posts are planned for the week from 16 December 2026. One thing is waiting for your yes.",
  "start": "2026-12-16",
  "end": "2026-12-22",
  "brands": [
    "Crumb Bakery"
  ],
  "days": [
    {
      "date": "2026-12-16",
      "label": "Wed, Dec 16",
      "posts": [
        {
          "id": "c1a2b3c4d5",
          "time": "09:00",
          "platform": "linkedin",
          "platform_name": "LinkedIn",
          "brand": "Crumb Bakery",
          "text": "We just opened our new studio in Leeds.",
          "picture_url": null,
          "state": "waiting"
        }
      ]
    }
  ],
  "count": 2,
  "waiting": 1,
  "open_in_skryvo": "https://app.skryvo.ai/calendar?date=2026-12-16"
}
```

## What it costs

Free. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/week/
