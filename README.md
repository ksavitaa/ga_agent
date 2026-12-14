
# Night Chart Agent

A cloud-based agent that monitors the GA6 assignment page for the
availability of an interactive revenue chart.

## Current features

- Opens the GA6 assignment page using Playwright.
- Checks for the chart link.
- Rechecks the page at a configurable interval.
- Saves the chart page HTML and a screenshot for inspection.

## Configuration

The following environment variables must be configured privately
in the Render dashboard:

- `GA6_URL`: The signed GA6 assignment URL.
- `GITHUB_TOKEN`: A GitHub token with permission to update the
  target repository.
- `GITHUB_REPOSITORY`: Repository in USERNAME/REPOSITORY format.
- `CHECK_INTERVAL`: Time between checks in seconds. Default: 30.

Never put signed URLs, tokens, or student email addresses in
this public repository.

## Current limitations

The chart extraction, report.json generation, GitHub publishing,
and assignment submission steps are not implemented yet.

The chart must be inspected before an exact extraction method
can be written and tested.
