# claude-skill-image-attribution-checker

A [Claude and agent skill](https://agentskills.io/specification) for image attribution, powered by the [Google Lens API](https://apify.com/johnvc/google-lens-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Run exact-match sweeps per image and get every page using it: page URL, source site, title, and the shown date, ready to diff against a licensed-domain allowlist for attribution checks, stolen-photo detection, and takedown lists. Batch a portfolio and schedule monthly sweeps. Pay per match row.

## Install

```bash
npx skills add johnisanerd/claude-skill-image-attribution-checker
```

The skill lives in the `apify-image-attribution-checker/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Lens API](https://apify.com/johnvc/google-lens-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per event, MCP-ready)
- Companion skill: [claude-skill-google-lens-api](https://github.com/johnisanerd/claude-skill-google-lens-api)

## License

MIT
