---
id: TC-DA-0001
title: "API: Index availability"
priority: Medium
status: Active
type: smoke
created: 2026-04-05
updated: 2026-04-05
---

# TC-DA-0001 — API: Index availability

## Objective
Validate that the index.json file is reachable at the API Dictation application's base URL and has a valid JSON structure.

## Preconditions
- The API Dictation application is accessible at the base URL: https://leva13007.github.io/dictations/dics/
- Internet connection is available

## Test Data
Base URL: https://leva13007.github.io/dictations/dics/

## Steps and Expected Results

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1    | Send a GET request to https://leva13007.github.io/dictations/dics/index.json | The request succeeds with HTTP status 200 |
| 2    | Parse the response body as JSON | The response body is valid JSON and can be parsed without errors |

## Screenshots / Attachments (optional)

## Edge Cases
- Network timeout or connection failure
- Invalid JSON structure in the response
- HTTP status codes other than 200 (e.g., 404, 500)

## Notes
This test case ensures the basic availability and integrity of the index.json file for the API Dictation application.

## Related