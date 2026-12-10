# Library-Application-Test
Library Application Automation

# Library application Playwright tests

This directory contains the browser automation suite for the deployed Library
application. The tests cover authentication, role-based controls, catalog
search and pagination, book creation, rentals, and reviews.

## Project configuration

- The suite runs in Desktop Chrome through the Chromium Playwright project.
- Tests are sequential (`workers: 1`) and only files under `smoke/` and
  `nightly/` are discovered.
- The application is hosted at the Azure Static Web Apps URL configured in
  `playwright.config.ts`.
- API requests are used only for authentication and isolated test-data setup,
  cleanup, and rental cleanup.
- The HTML reporter writes results to `playwright-report/`.
- CI retries failed tests twice. Local runs do not retry by default.

## Prerequisites

Install Node.js with npm, then restore the project dependencies and browser:

```sh
npm ci
npx playwright install chromium
```

## Credentials

The test fixtures read credentials from `secrets/credentials.json` by default.
The file is ignored by Git and must contain a `librarian` account with an
`email` and `password`. A `general` account with the same fields is optional;
without it, checkout, check-in, and role-control cases are skipped.

Set `LIBRARY_CREDENTIALS_FILE` to use a credentials file at another path.
Do not commit credentials or other secrets.

## Running tests

Run the complete discovered suite:

```sh
npm run test:e2e
```

Run the commit smoke suite:

```sh
npm run test:smoke
```

Run the broader nightly suite:

```sh
npm run test:nightly
```

The smoke suite verifies librarian login/logout, general-user checkout and
check-in, and role-specific controls. The nightly suite verifies catalog fields,
partial-title search, sorting, pagination, book creation, and review submission.

## Test data and cleanup

The suite creates temporary books, rentals, and reviews on the configured
deployment. Run it only in an environment where test-data changes are permitted.
The test fixtures use unique titles and IDs, and teardown deletes the created
books. Checkout tests also check in the book before deleting it.

Some tests create data through the API, while browser actions verify the UI.
Authentication uses the application API token and stores it in browser local
storage for the test page.

## Known fixmes

Two deployed-UI expectations are currently marked `fixme`:

- `CAT-003` expects a no-match search to show an empty-state message, but the
  deployed UI removes all cards without rendering that message.
- `CAT-008` expects pagination controls to be absent when only eight books
  are present, but the deployed UI always renders the pagination navigation.

The runnable partial-title, clear-search, and nine-book pagination checks
remain enabled.

## CI

The GitHub Actions workflow installs dependencies and Chromium, runs
`npx playwright test`, and uploads `playwright-report/` as an artifact for
30 days. It runs on pushes and pull requests targeting `main` or `master`.
