---
id: TC-DA-0002
title: "API: Index structure"
priority: Medium
status: Active
type: smoke
created: 2026-04-05
updated: 2026-04-05
---

# TC-DA-0002 — API: Index structure

## Objective
Validate that the `index.json` file returned by the API Dictation application exposes the expected top-level schema and that each item in the `dics` array has the required shape.

## Preconditions
- The API Dictation application is accessible at the base URL: https://leva13007.github.io/dictations/dics/
- `index.json` is reachable and returns a JSON payload

## Test Data
Base URL: https://leva13007.github.io/dictations/dics/

## Steps and Expected Results

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Send a GET request to https://leva13007.github.io/dictations/dics/index.json | The request succeeds with HTTP status 200 |
| 2 | Parse the response into a JSON object | The response is valid JSON |
| 3 | Verify the top-level keys in the response | The JSON contains keys: `language`, `url`, `repository`, `created_at`, `updated_at`, `dics` |
| 4 | Verify the top-level value types | `language`, `url`, `repository`, `created_at`, `updated_at` are strings and `dics` is an array |
| 5 | Verify every item in the `dics` array | Each item includes keys: `id`, `title`, `level`, `sentences`, `duration_sec`, `tags`, `features`, `type`, `has_video` |
| 6 | Verify expected types for each `dics` item | `id`, `title`, `level`, `type` are strings; `sentences` is a number; `duration_sec` is a number; `tags` and `features` are arrays; `has_video` is boolean or null |

## Screenshots / Attachments (optional)

## Edge Cases
- `dics` is missing or not an array
- Any `dics` entry is missing required keys
- Incorrect data types for any required field
- `has_video` values outside of boolean/null

## Notes
This test covers schema validation for the index structure and enforces consistency in the expected dictionary metadata returned by the API.

## Related