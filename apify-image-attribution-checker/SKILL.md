---
name: apify-image-attribution-checker
description: Check image attribution and find every page using your exact image with the Apify Google Lens API Actor (johnvc/google-lens-api). exact_matches mode returns each page carrying the same image with its url, source site, title and the date the page shows, so you can verify credits, catch stolen photos, build a takedown list, or prove first use. Batch a whole portfolio by looping image URLs, and schedule a monthly sweep to catch new uses. Use when the user wants image attribution checks, to find stolen images, to see where an image is used online, a copyright usage sweep, or photo theft detection in bulk. Pay per match row, MCP-ready for Claude and other AI agents.
author: John Cole
author_url: https://github.com/johnisanerd
license: MIT
metadata:
  version: "1.0"
---

# Image Attribution Checker. Find Where Your Images Are Used

An attribution sweep per image: every page using the exact image, as rows with the page URL, site, and shown date, ready to diff against your license list.

## When to use this skill

- The user asks "where is this image used" or wants an "image attribution" check.
- A photographer or brand wants stolen-photo detection over a portfolio, in bulk.
- Legal or licensing wants a usage list with dates to compare against granted licenses.
- They want a monthly scheduled sweep that surfaces new, unauthorized uses.

Not for: visual similarity or product shopping lookups (use the companion apify-google-lens-api skill), or proving legal ownership by itself; treat results as leads for review, not court evidence.

## What you get

One row per page found using the image (`search_type` `exact_matches`):

- `url` is the page using the image; `source` is the site name; `title` is the page title
- `date` fills when the source page displays one; use it to order first-seen candidates
- `position`, `thumbnail`, and the `queryImage` echo for audit trails
- `errorMessage` on the single row a failed lookup emits

## Prerequisites

- Apify account (sign up at https://apify.com?fpr=9n7kx3&fp_sid=skillrepo).
- Authentication via `apify login`, or an `APIFY_TOKEN` environment variable (Apify Console, Settings, Integrations).

## The Actor

- Store page: https://apify.com/johnvc/google-lens-api?fpr=9n7kx3&fp_sid=skillrepo
- Actor ID: `johnvc/google-lens-api`
- Pricing: pay per event; see the cost section below and `references/gotchas.md` for live-price commands.

## Run it with the Apify CLI

Sweep one image for exact uses (up to 100 pages):

```bash
apify actors call "johnvc/google-lens-api" -i '{"image_url":"https://i.imgur.com/HBrB8p0.png","search_type":"exact_matches","max_results":100}' \
  --json \
  --user-agent apify-awesome-skills/apify-image-attribution-checker \
  2>/dev/null
```

Narrow a sweep to a market:

```bash
apify actors call "johnvc/google-lens-api" -i '{"image_url":"https://i.imgur.com/HBrB8p0.png","search_type":"exact_matches","max_results":100,"country":"de","language":"de"}' \
  --json \
  --user-agent apify-awesome-skills/apify-image-attribution-checker \
  2>/dev/null
```

Confirm live pricing and the input schema before a large batch:

```bash
apify actors info "johnvc/google-lens-api" --json \
  --user-agent apify-awesome-skills/apify-image-attribution-checker \
  2>/dev/null
```

Every call carries the three flags this repo expects: `--json`, `--user-agent apify-awesome-skills/apify-image-attribution-checker`, and `2>/dev/null`.

## Run it from Claude or another AI agent (MCP)

The Actor is MCP-ready. Add the hosted server URL:

`https://mcp.apify.com/?tools=actors,docs,johnvc/google-lens-api`

Then ask, for example: "Run an exact-match sweep on this image URL and flag any domains that are not in this allowlist: example.com, mysite.com." MCP setup docs: https://docs.apify.com/platform/integrations/mcp

## Workflow

1. Collect direct URLs for the images to audit; every image is one lookup.
2. Run `search_type` `exact_matches` per image with `max_results` high enough to exhaust real uses (100 is a sane sweep).
3. Normalize `url` to a domain and diff against the allowlist of licensed or owned domains.
4. Keep `date` per hit; the earliest shown date is your first-seen candidate for disputes.
5. Schedule the sweep monthly and diff against the last run; new domains are the alerts.

## Inputs

- `image_url` (string, required): direct, publicly reachable image URL
- `search_type` (enum `visual_matches`, `products`, `exact_matches`, default `visual_matches`)
- `query` (string): optional text refinement, for example "red sneakers"
- `max_results` (integer, default 50): the cost driver
- `country` (string): two-letter region bias, for example `us` or `de`
- `language` (string): interface language, for example `en`

## Cost

Billing is pay per event, plus a negligible platform fee per dataset row. Prices below are the BRONZE tier at the time of writing; confirm live prices with the info command above.

- About $0.0003 per exact-match row. A 100-row sweep is about $0.03 per image.
- A 200-image portfolio swept monthly at 100 rows each is about $6 per month.

Suggested confirmation thresholds: warn the user over about $5; get explicit confirmation over about $20. Present cost as "around $X", never a guarantee.

## Honest limits

- Exact matching finds the same image as indexed; heavy crops, flips, or overlays can escape it. Re-run with `visual_matches` for edited-copy leads.
- `date` is what the page displays, not server metadata; missing dates are common.
- Coverage follows the search index; private or freshly published pages may not appear yet.

## Troubleshooting

- Zero rows on an image you know is used: confirm the URL is the same file (not a resized variant) and reachable without login.
- Same site repeated across rows: pages, not domains, are the unit; collapse client-side.
- One `errorMessage` row: the lookup failed cleanly; retry once, then rehost the image.

See `references/gotchas.md` for cost guardrails and error recovery, and `references/actor-index.md` for the Actor routing table.

## Related Actors

- Yandex Reverse Image Search: https://apify.com/johnvc/yandex-reverse-image-search?fpr=9n7kx3&fp_sid=skillrepo
- Google Images API: https://apify.com/johnvc/google-images-api?fpr=9n7kx3&fp_sid=skillrepo
