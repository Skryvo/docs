# Approve

> The assistant's yes where the brand allows it; otherwise the person's own, on Skryvo's card, to the assistant's question or by the emailed link. Opens with say.

| | |
|---|---|
| MCP tool | `approve` |
| REST routes | `POST /api/v1/agent/items/{item_id}/approve`, `POST /api/v1/agent/inbox/{item_id}/approve`, `POST /api/v1/agent/posts/{post_id}/review` |
| Earlier names | `review_post`, `approve_inbox_reply`, still answered with their old arguments. |
| Changes anything | Yes. A post, article or reply it places waits for the person's yes. |
| Cost | Free. |

## What it does

The yes for one post or reply waiting for approval. Where the person turned on 'my assistant may publish without asking' for the brand in Skryvo, it is approved: a post goes out at its time and a reply is sent. Otherwise it keeps waiting and the person gets a one-tap link by email to approve it themselves. Replies about money, a legal matter or a complaint are always the person's (403), and a TikTok post is always approved by the person in Skryvo, where they see its audience and settings.
Where the person turned on **My assistant may publish without asking** for the brand in Skryvo and may decide on it, the yes is recorded as the assistant's, under that switch: a post goes out at its time and a reply is sent now. Otherwise the yes has to be the person's own:

- **On the card.** Pressing **Approve** on Skryvo's approval card in the chat calls `approve` with `card` and `seen`, which only the card holds; it records the person's yes on the version the card showed. An agent never sets them.
- **To a question.** Where the assistant's app can ask the person a question (MCP protocol 2026-07-28 with form elicitation), `approve` shows them the exact post and asks. Only their yes counts; a no or no answer leaves it waiting.
- **By email.** Otherwise the item keeps waiting, and Skryvo emails the person a one-tap link that opens it as it will go out, works for 7 days or until the post's time, and approves only that version.
 Replies about money, a legal matter or a complaint are always the person's, and a TikTok post is always approved by the person in Skryvo, where they see its audience and settings. How it works: [Nothing goes out without a yes](https://skryvo.ai/docs/agents/overview/#nothing-goes-out-without-a-yes).

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `item_id` | string | Yes | A post or reply id, as waiting_for_me lists them. |
| `brand` | string | No | A brand by name or id; omitted, the person's default brand. |
| `card` | string | No | Sent only by Skryvo's approval card when the person presses Approve; never set by an agent. |
| `seen` | string | No | Sent with card: the version of the post the card showed. |

## Example

An agent calls `approve` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{
  "item_id": "<item_id>",
  "brand": "Crumb Bakery"
}
```

A script makes the same call over REST with an API key:

```bash
curl -X POST "https://api.skryvo.ai/api/v1/agent/items/$ITEM_ID/approve" \
  -H "Authorization: Bearer $SKRYVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "brand": "Crumb Bakery"
}'
```

The reply:

```json
{
  "say": "Approved. It goes out 20 December 2026 at 09:00.",
  "kind": "post",
  "post": {
    "id": "c1a2b3c4d5",
    "platform": "linkedin",
    "channel_id": "conn_8f2e1a",
    "date": "2026-11-24",
    "time": "09:00",
    "status": "scheduled",
    "reason": null,
    "awaiting_approval": false,
    "approval": {
      "state": "approved",
      "asked_as": "assistant",
      "decided_as": "assistant",
      "where": "standing",
      "decided_by": "Sam",
      "note": null
    },
    "auto_publish": true,
    "text": "We just opened our new studio in Leeds. Come say hello this Saturday.",
    "topic": "New studio opening",
    "written": true,
    "publish_error": null,
    "posted_url": null,
    "open_in_skryvo": "https://app.skryvo.ai/calendar?date=2026-11-24&post=c1a2b3c4d5"
  },
  "reply": null
}
```

## What it costs

Free. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/approve/
