# Brands and design

> Your brands; with one named, its logo, colours, fonts, own photos and the look every new post wears.

| | |
|---|---|
| MCP tool | `brand` |
| REST routes | `GET /api/v1/agent/brands`, `GET /api/v1/agent/design` |
| Earlier names | `list_brands`, `brand_design`, still answered with their old arguments. |
| Changes anything | No. It reads, or returns a draft for the person to see. |
| Cost | Free. |

## What it does

The person's brands: id, name and whether it is the default. In a team workspace an editor also sees whether a brand's posts wait for approval.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `name` | string | No | A brand by name or id, for its design. |

## Example

An agent calls `brand` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{}
```

A script makes the same call over REST with an API key:

```bash
curl "https://api.skryvo.ai/api/v1/agent/brands" \
  -H "Authorization: Bearer $SKRYVO_API_KEY"
```

The reply:

```json
{
  "brands": [
    {
      "id": "bv_3c9d0e",
      "name": "Northside Coffee",
      "is_default": true
    }
  ]
}
```

## What it costs

Free. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/brand/
