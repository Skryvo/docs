# Waiting for me

> Every post and reply waiting for your yes, with its picture, then the messages no one has answered.

| | |
|---|---|
| MCP tool | `waiting_for_me` |
| REST routes | `GET /api/v1/agent/waiting`, `GET /api/v1/agent/inbox`, `GET /api/v1/agent/inbox/{item_id}` |
| Earlier names | `inbox_today`, `read_inbox_item`, still answered with their old arguments. |
| Changes anything | No. It reads, or returns a draft for the person to see. |
| Cost | Free. |

## What it does

Posts and replies waiting for the person's own yes, oldest first, then messages still to answer: what each says, its brand, platform and time, who asked (a teammate or the person's assistant), the message a reply answers, and where to approve it in Skryvo. `item_id` returns one message with its thread.
Each item says what it is, its brand, platform and time, who asked (a teammate or the assistant) and where to approve it in Skryvo. `needs_person` marks replies about money, a legal matter or a complaint, which the person approves in Skryvo. Then [`approve`](https://skryvo.ai/docs/tools/approve/) or [`change`](https://skryvo.ai/docs/tools/change/).

In ChatGPT, Claude and other apps that show MCP Apps cards, the answer comes with Skryvo's approval card: each post's picture, words, account and time, one platform at a time, and each reply under the message it answers, with **Change** and **Approve**. The pictures are shown only in the card. In an app without cards, the first three pictures come as images in the answer and the rest as links. [What the person sees in the chat](https://skryvo.ai/docs/agents/overview/#what-the-person-sees-in-the-chat).

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `brand` | string | No | A brand by name or id; omitted, the person's default brand. |
| `detail` | boolean | No | true gives every field and the full lists. |
| `item_id` | string | No | One message, with everything written under the same post. |

## Example

An agent calls `waiting_for_me` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{}
```

A script makes the same call over REST with an API key:

```bash
curl "https://api.skryvo.ai/api/v1/agent/waiting" \
  -H "Authorization: Bearer $SKRYVO_API_KEY"
```

The reply:

```json
{
  "say": "One thing is waiting for your yes.",
  "count": 1,
  "for_yes": 1,
  "items": [
    {
      "kind": "post",
      "id": "c1a2b3c4d5",
      "brand_id": "bv_crumb",
      "brand": "Crumb Bakery",
      "platform": "linkedin",
      "text": "We just opened our new studio in Leeds.",
      "picture_url": null,
      "date": "2026-12-20",
      "time": "09:00",
      "asked_by": "Sam",
      "asked_as": "assistant",
      "needs_person": false,
      "message": null,
      "open_in_skryvo": "https://app.skryvo.ai/approvals/c1a2b3c4d5"
    }
  ],
  "thread": null
}
```

## What it costs

Free. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/waiting-for-me/
