# Playwright TypeScript Automation

A UI and API automation framework using Playwright and TypeScript. It demonstrates Page Object Model (POM), reusable fixtures, test data separation, cross-browser testing, API assertions, and GitHub Actions CI.

## Coverage
- UI tests against SauceDemo: login validation, inventory, sorting, and cart.
- API tests against JSONPlaceholder: GET and POST users, GET posts.
- Chromium, Firefox, and WebKit projects.
- HTML report, traces, screenshots, and video on failure.
- GitHub Actions workflow for pushes and pull requests to main.

## Setup
Requires Node.js 20+ and npm.

    git clone https://github.com/KondetiLokesh/playwright-typescript-automation.git
    cd playwright-typescript-automation
    npm install
    npx playwright install

## Commands
- npm test — run all tests
- npm run test:ui — run UI tests
- npm run test:api — run API tests
- npm run test:headed — run with visible browser
- npm run test:debug — open Playwright Inspector
- npm run report — open HTML report

Set BASE_URL or API_BASE_URL environment variables to target another application or API. Defaults use public demo services. SauceDemo sample credentials are public demo credentials; do not reuse them for real accounts.

## Structure
- src/pages — page objects
- src/fixtures — reusable Playwright fixtures
- src/test-data — test data
- tests/ui — browser tests
- tests/api — API tests
- .github/workflows — CI workflow
