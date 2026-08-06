# Actor index: Google Lens API

The primary Actor for this skill, plus the Actors worth chaining for adjacent intents. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Google Lens API | image attribution | `johnvc/google-lens-api` | community | Pay per event: `visual_match_returned` about $0.00025 per visual match row; `product_match_returned` about $0.0008 per product match row (price and stock attached); `exact_match_returned` about $0.0003 per exact match row (pages using the same image). |

## Chain with adjacent Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Reverse image search on the Russian-market engine | `johnvc/yandex-reverse-image-search` | Second opinion on the same image; different index. |
| Keyword image search rather than image-in | `johnvc/google-images-api` | Text query in, ranked image results out. |

## How to extend

1. Fetch the input schema: `apify actors info "johnvc/google-lens-api" --input --json --user-agent apify-awesome-skills/apify-image-attribution-checker 2>/dev/null`
2. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
