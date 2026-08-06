# Gotchas: Google Lens API (`johnvc/google-lens-api`)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event, plus a platform fee of about $0.00001 per dataset row. Charge events:

- `visual_match_returned`: about $0.00025 per visual match row (BRONZE tier at the time of writing).
- `product_match_returned`: about $0.0008 per product match row (price and stock attached) (BRONZE tier at the time of writing).
- `exact_match_returned`: about $0.0003 per exact match row (pages using the same image) (BRONZE tier at the time of writing).

Confirm the live price before a large batch:

```bash
apify actors info "johnvc/google-lens-api" --json \
  --user-agent apify-awesome-skills/apify-image-attribution-checker \
  2>/dev/null
```

Worked estimates for this skill:

- About $0.0003 per exact-match row. A 100-row sweep is about $0.03 per image.
- A 200-image portfolio swept monthly at 100 rows each is about $6 per month.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

## Actor-specific notes

- `image_url` must be a direct image link the crawler can fetch anonymously. Login-gated, signed, or expiring URLs return zero matches; host the file somewhere public first.
- `search_type` picks the result family and the per-row price. `products` rows carry `price`, `currency`, `inStock`; `exact_matches` rows carry the page `url` and a `date` when the source page shows one.
- Match counts vary wildly by image. A distinctive product photo can fill `max_results`; an abstract texture may return a handful of rows.
- Rows are ranked by `position` as the engine returned them; there is no relevance score field.
- An unreachable image or a no-match lookup finishes cleanly with one `errorMessage` row, and you are not charged for match rows that never arrived.

## Error recovery

- A failed run emits a single row whose `errorMessage` explains the failure in plain terms; rows that never arrived are not charged.
- Transient upstream failures: retry once before changing inputs.
- Input rejections happen before any charge; fix the named field and re-run.
- If a run stops early at your budget limit, rows already delivered are kept and billed; raise the limit or narrow the input.
