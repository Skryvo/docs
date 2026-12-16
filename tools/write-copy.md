# Write copy

> Writes a marketing email, a product listing or ad copy in your brand's voice. Nothing is sent or run.

| | |
|---|---|
| MCP tool | `write_copy` |
| REST routes | `POST /api/v1/agent/emails`, `POST /api/v1/agent/listings`, `POST /api/v1/agent/ads` |
| Earlier names | `write_email`, `write_listing`, `write_ad`, still answered with their old arguments. |
| Changes anything | No. It reads, or returns a draft for the person to see. |
| Cost | One generation. |

## What it does

Writes a marketing email in the brand's voice about `about`: subject lines, preheader, markdown body and a call to action. When `email_type` was left out, the call writes nothing and returns `status: confirm` with every setting, where it came from, the cost and what is left. One generation. Nothing is sent.

## Inputs

| Parameter | Type | Required | What it is |
|---|---|---|---|
| `kind` | string | Yes | email, listing or ad. |
| `about` | string | Yes | What the email promotes, the product, or what is advertised. |
| `brand` | string | No | A brand by name or id; omitted, the person's default brand. |
| `tone` | string | No | Omitted, the brand's tone. |
| `language` | string | No | A language code; omitted, the brand's writing language. |
| `audience` | string | No | Who it is for. |
| `call_to_action` | string | No | An email: what the reader should do next. |
| `length` | integer | No | An email: target word count. |
| `email_type` | string | No | welcome, promotional, newsletter, follow_up, re_engagement, transactional or announcement. |
| `features` | string[] | No | A listing: 1 to 10 key features. |
| `marketplace` | string | No | amazon, shopify, etsy, ebay, walmart, tiktok_shop, google_shopping, woocommerce, saas or landing_page. |
| `overview` | string | No | A listing: the seller's own words. |
| `price` | number | No | A listing: the price. |
| `keywords` | string | No | A listing: search terms. |
| `platforms` | string[] | No | An ad: ad platforms, such as google_ads or meta_ads. |
| `what_it_is` | string | No | An ad: what the product is. |
| `benefits` | string[] | No | An ad: up to five. |
| `goal` | string | No | An ad: awareness, consideration or conversion; default conversion. |
| `link` | string | No | An ad: the landing page. |
| `variations` | integer | No | An ad: 1 to 6; default 3. |
| `confirmed` | boolean | No | true once the person approved the summary. |

## Example

An agent calls `write_copy` with these arguments. Its answer opens with `say`, one or two sentences in the account's language to read aloud, then the fields:

```json
{
  "kind": "email",
  "about": "Our winter menu, for regulars",
  "email_type": "announcement"
}
```

A script makes the same call over REST with an API key:

```bash
curl -X POST "https://api.skryvo.ai/api/v1/agent/emails" \
  -H "Authorization: Bearer $SKRYVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "about": "Our new studio opening this Saturday, for local regulars",
  "email_type": "announcement",
  "confirmed": true
}'
```

The reply:

```json
{
  "status": "written",
  "brand_id": "bv_3c9d0e",
  "generation_id": "gen_e3a1b2",
  "subject_lines": [
    "Our new studio opens Saturday"
  ],
  "preheader": "Free tasting from 9am.",
  "body": "Hi there,\n\nOur new studio opens this Saturday…",
  "call_to_action": "Get directions",
  "settings": [
    {
      "field": "campaign_type",
      "value": "announcement",
      "from": "you"
    }
  ]
}
```

## What it costs

One generation. What a plan includes each month is on [Plans and the trial](https://skryvo.ai/docs/start/plans-and-trial/), and [`briefing`](https://skryvo.ai/docs/tools/briefing/) says what is left.

---

Skryvo docs, checked against the product on 23 November 2026: https://skryvo.ai/docs/tools/write-copy/
