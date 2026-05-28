---
id: TC-DA-0001
title: "API: Open entry point and fetch index.json"
priority: Medium
status: Active
type: smoke
created: 2026-04-05
updated: 2026-04-05
---

# TC-DA-0001 — API: Open entry point and fetch index.json

## Objective
Varify that `index.json` file is reachable at the API Dictation application's base URL, responds with HTTP 200 and returns a valid `index.json`.

## Preconditions
The dictations are published and GitHub actions have successfully completed (deployed the `index.json` to the GitHub Pages URL).

## Test Data
**Index URL**: `https://leva13007.github.io/dictations/dics/index.json`

## Steps and Expected Results

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1    | Send a GET request to `https://leva13007.github.io/dictations/dics/index.json` | Response status code is `200` |
| 2    | Parse the response body as JSON | Response body is a valid JSON object and can be parsed without errors |

## Screenshots / Attachments (optional)

## Edge Cases
- Server is unreachable - request should fail with a network error
- Server returns non-200 status - test should fail
- Invalid JSON structure in the response

## Notes
This is the first smoke-test validating. This test case ensures the basic availability and integrity of the index.json file for the API Dictation application.

## Related