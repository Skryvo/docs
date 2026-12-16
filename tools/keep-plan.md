# Keep plan rows

> Adds the plan rows you keep to your calendar as planned topics. Nothing is published.

| | |
|---|---|
| MCP tool | `keep_plan` |
| REST route | `POST /api/v1/agent/calendar/accept` |
| Earlier names | `accept_plan`, still answered with their old arguments. |
| Changes anything | Yes. A post, article or reply it places waits for the person's yes. |
| Cost | Free. |

## What it does

Adds the rows of a plan the person keeps to the calendar as planned topics, each with its date, time, content_type, topic and platform. Nothing is written or published by this. Free.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `rows` | object[] | Yes | The plan rows the person keeps. |

## Example

An agent calls `keep_plan` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{
  "rows": [
    {
      "date": "2026-12-22",
      "time": "09:00",
      "content_type": "social",
      "topic": "The week view",
      "platform": "linkedin"
    }
  ]
}
```

A script makes the same call over REST with an API key:

```bash
curl -X POST "https://api.skryvo.ai/api/v1/agent/calendar/accept" \
  -H "Authorization: Bearer $SKRYVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "items": [
    {
      "date": "2026-11-30",
      "time": "09:00",
      "content_type": "social_media",
      "platform": "linkedin",
      "topic": "Behind the counter: our roasting day"
    }
  ]
}'
```

The reply, HTTP 201:

```json
{
  "added": 3
}
```

## What it costs

Free. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/keep-plan/
