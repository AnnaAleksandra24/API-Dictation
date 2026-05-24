---
id: TC-DA-0002
title: "API: Validate index.json structure"
priority: High
status: Active
type: fubctional
created: 2026-04-05
updated: 2026-04-05
---

# TC-DA-0002 — API: Validate index.json structure

## Objective
Verify that `index.json` file returned by the API entry point conforms to the expected top-level schema and that each item in the `dics` array has the required shape.

## Preconditions
- TC-DA-0001 passes (enrty point is reachable and returns valid JSON)

## Test Data
Base URL: `https://leva13007.github.io/dictations/dics/index.json`

## Steps and Expected Results

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1    | Send a GET request to `https://leva13007.github.io/dictations/dics/index.json` and parse the response as JSON | response is a valid JSON object |
| 2    | Check top-level field `language`                | Value is a string |
| 3    | Check top-level field `repository`              | Value is a string, field is not required |
| 4    | Check top-level field `created_at`              | Value is a date string |
| 5    | Check top-level field `updated_at`              | Value is a date string |
| 6    | Check top-level field `dics`                    | Value is a non-empty array |
| 7    | For every item in `dics`, verify `id`           | Value is a string |
| 8    | For every item in `dics`, verify `path`         | Value is a string |
| 9    | For every item in `dics`, verify `title`        | Value is a string |
| 10   | For every item in `dics`, verify `level`        | Value is a string |
| 11   | For every item in `dics`, verify `sentences`    | Value is a number |
| 12   | For every item in `dics`, verify `duration_sec` | Value is a float (number) |
| 13   | For every item in `dics`, verify `tags`         | Field exists, field is not required |
| 14   | For every item in `dics`, verify `features`     | Field exists, field is not required |
| 15   | For every item in `dics`, verify `type`         | Field exists, field is not required |

## Screenshots / Attachments (optional)

## Edge Cases

## Notes
- `duration_sec` is validated s a JavaScript `number` (which covers both integer and float)

## Related
- TC-DA-0001 — API: Open entry point and fetch index.json