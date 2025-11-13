# Conduit Playwright E2E Tests

This project contains Playwright TypeScript tests for https://conduit.bondaracademy.com

Setup

1. Install dependencies:

```bash
npm install
npx playwright install
```

2. Set env vars for a test user (optional):

```bash
export TEST_USER_EMAIL=you@example.com
export TEST_USER_PASSWORD=YourPassword
```

Run tests:

```bash
npm test
```

View HTML report:

```bash
npm run test:report
```
