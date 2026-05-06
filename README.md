# Ad Preview Checker

Simple Meta Ads creative QA for Advantage+ risk:

1. Fetch active ads from Meta Marketing API.
2. Generate HTML ad previews for risky placements.
3. Render the preview with Playwright.
4. Screenshot the result.
5. Flag blank renders and likely safe-zone/crop risks.
6. Print a report and optionally send Slack alerts.

This is intentionally small. It does not try to prove every possible Advantage+ variation is safe. It catches the obvious high-risk cases early.

## Setup

```bash
npm install
cp .env.example .env
```

Fill in:

```bash
META_ACCESS_TOKEN=...
META_AD_ACCOUNT_ID=act_...
```

For multiple ad accounts, use one of these:

```bash
META_AD_ACCOUNT_IDS=act_1,act_2,act_3
```

or a published client-status sheet that will select only rows with `Status = Active` and match those names against accessible ad accounts:

```bash
ACTIVE_CLIENTS_CSV_URL=https://docs.google.com/.../output=csv
AD_ACCOUNT_LIMIT=10
```

When using the sheet filter, accounts are processed sequentially and limited to `10` by default to keep request volume reasonable.

For larger runs, the biggest wall-time drivers are the per-placement renderer wait and Gemini validation. Start with low concurrency and tune the guardrails:

```bash
META_TIMEOUT_MS=30000
RENDER_TIMEOUT_MS=90000
GEMINI_TIMEOUT_MS=60000
PREVIEW_DELAY_MS=0
ACCOUNT_DELAY_MS=1000
PLACEMENT_CONCURRENCY=2
AD_CONCURRENCY=1
PREVIEW_WAIT_MS=2000
```

`PLACEMENT_CONCURRENCY=2` runs two placements from the same ad in parallel. `AD_CONCURRENCY=1` keeps ads sequential by default; raise it to `2` only when you want a controlled speed-up at the account level. `PREVIEW_DELAY_MS=0` removes idle wait after results are already finished. If you start seeing more fetch errors or unstable renders, raise `PREVIEW_WAIT_MS` first before increasing concurrency.

The CLI also writes `output/run.lock` while a run is active. This prevents accidental overlapping runs from writing to the same report and screenshots. If you are sure a previous run is stale, kill that process first or use `DISABLE_RUN_LOCK=1`.

To enable Gemini-based screenshot validation:

```bash
GEMINI_API_KEY=...
GEMINI_MODEL=gemini-3-flash-preview
```

Then run:

```bash
npm run check
```

The default test limit is 5 active ads. Adjust it with:

```bash
AD_LIMIT=5 npm run check
```

To inspect every active ad found in each selected account:

```bash
AD_LIMIT=all npm run check
```

For a local smoke test without Meta credentials:

```bash
npm run demo
```

## Default Formats

The default check now covers these placements:

```text
MOBILE_FEED_STANDARD
INSTAGRAM_STANDARD
INSTAGRAM_STORY
MARKETPLACE_MOBILE
INSTAGRAM_REELS
INSTAGRAM_PROFILE_FEED
INSTAGRAM_EXPLORE_GRID_HOME
INSTAGRAM_SEARCH_CHAIN
INSTAGRAM_SEARCH_GRID
MOBILE_BANNER
FACEBOOK_REELS_MOBILE
FACEBOOK_STORY_MOBILE
```

You can override them with:

```bash
AD_FORMATS=INSTAGRAM_STORY,INSTAGRAM_REELS,FACEBOOK_REELS_MOBILE npm run check
```

## Alert Behavior

The CLI only sends Slack alerts for `high` or `medium` risk previews. Low-risk previews are saved in the JSON report but not pushed by default.

You can use either:

```bash
SLACK_BOT_TOKEN=xoxb-...
```

or:

```bash
SLACK_WEBHOOK_URL=https://hooks.slack.com/...
```

If `SLACK_BOT_TOKEN` is set and the selected account came from `ACTIVE_CLIENTS_CSV_URL`, the tool routes alerts only to `Slack Public Channel ID`.

For testing, force all Slack alerts to one channel:

```bash
SLACK_OVERRIDE_CHANNEL_ID=C08EA0XE2UU npm run check
```

To test local images from a folder and send them directly to a Slack channel with the bot token:

```bash
npm run test:incorrect:slack -- "./Incorrect" C08EA0XE2UU
```

If `SUPABASE_URL` and `SUPABASE_SERVICE_KEY` are set, screenshots are uploaded to Supabase Storage and Slack uses those public URLs instead of Slack file upload.

If screenshots are hosted somewhere public or internally accessible, set:

```bash
SCREENSHOT_BASE_URL=https://cdn.example.com/ad-preview-checker/
```

Slack alerts will include the rendered preview image. Without this, the alert still includes the local screenshot path in the JSON report.

## Output

Reports and screenshots are saved to:

```text
output/
```

The current behavior is intentionally minimal:

```text
output/report-latest.json
output/screenshots/*.png
```

- `report-latest.json` is overwritten on each run.
- Screenshots are saved for `high` or `medium` risk results so they are available for Slack workflows.
- If `SCREENSHOT_BASE_URL` is set, those saved screenshots can be included as images in Slack alerts.
- Raw preview HTML and debug screenshots are not saved.

## Notes

- Meta preview responses are HTML, so this tool renders them with Playwright and screenshots the page.
- If `GEMINI_API_KEY` is set, Gemini validates the rendered screenshot first and the local heuristic stays in the report as fallback/debug context.
- The analyzer uses lightweight image heuristics: blank/error detection and edge-density checks near safe-zone margins.
- OCR and logo detection are useful next steps, but they are deliberately not required for v1.
# ads-checker
