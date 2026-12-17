# Cancel a post

> Takes one post on one channel off your calendar before it goes out, once you confirm that exact post.

| | |
|---|---|
| MCP tool | `cancel` |
| REST route | `DELETE /api/v1/agent/posts/{id}` |
| Earlier names | `cancel_post`, still answered with their old arguments. |
| Changes anything | Yes. A post, article or reply it places waits for the person's yes. |
| Cost | Free. |

## What it does

Removes a scheduled post before it goes out. Returns no body.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `item_id` | string | Yes | A post id, as find with kind scheduled lists them. |
| `confirm` | string | No | The code the first call answered with, sent only after the person said yes. |

## Example

An agent calls `cancel` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{
  "item_id": "<item_id>"
}
```

A script makes the same call over REST with an API key:

```bash
curl -X DELETE "https://api.skryvo.ai/api/v1/agent/posts/$POST_ID" \
  -H "Authorization: Bearer $SKRYVO_API_KEY"
```

## What it costs

Free. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/cancel/
