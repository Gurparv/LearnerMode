**To verify** your browsers are actually installed, run:

```
npx playwright install --list
```

https://playwright.dev/docs/browsers#install-system-dependencies

---

defineConfig is a **typed helper function** in Playwright that wraps your configuration object to provide autocomplete and type-checking — it does not change runtime behavior. ⁠

- **Purpose**: It lets your editor validate option names (like `retries`, `use`, `projects`) and flag typos at compile time, catching errors like passing a string where a number is expected. ⁠
    
- **Usage**: You import it from `@playwright/test` and export your config through it: `export default defineConfig({...})`. ⁠
    
- **No effect on execution**: The function itself is essentially an identity function; its only value is developer experience through TypeScript type inference.

Here's a minimal example showing how defineConfig is used:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  timeout: 30000,
  use: {
    baseURL: 'http://localhost:3000',
  },
});
```

An **identity function** is the simplest possible function: it takes an argument and returns it unchanged. ⁠

```
function identity<T>(arg: T): T {
  return arg;  // just gives back what you passed in
}
```

So when you write:

```
export default defineConfig({ testDir: './tests', timeout: 30000 });
```

...at runtime it's effectively the same as:

```
export default { testDir: './tests', timeout: 30000 };
```

`defineConfig` receives the object and hands it back as-is. It doesn't transform, merge, or validate anything at runtime. Playwright reads the exported config object either way. ⁠

**here it _does_ matter** is at **compile time** (when your editor or `tsc` checks the code). Because `defineConfig` has a typed signature like:

```
function defineConfig(config: TestConfig): TestConfig;
```

TypeScript knows exactly what shape the argument must have. So if you typo a key or pass the wrong type, your editor flags it immediately:

```
export default defineConfig({
  testDir: './tests',
  timeOut: 30000,  // ❌ editor: "Property 'timeOut' does not exist on type 'TestConfig'"
});
```

Without `defineConfig`, that same typo would only surface as a runtime error when Playwright actually tries to run your tests.

==how does it cataches typos and wrong types==
It works via TypeScript's **excess property check** on object literals. ⁠ Here's the mechanism:

`defineConfig` has a typed parameter — something like `defineConfig(config: PlaywrightTestConfig)`. When you pass an **object literal directly** into it, TypeScript enforces two rules:

**1. Unknown properties are rejected (typo catching)**

```
defineConfig({
  testDir: './tests',
  timeOut: 30000  // ❌ 'timeOut' does not exist in type 'PlaywrightTestConfig'
});
```

Since `timeOut` isn't a key in `PlaywrightTestConfig`, TypeScript flags it as an "excess property." Without `defineConfig`, that key would just be a silent no-op at runtime.

**2. Known properties are type-checked (wrong type catching)**

```
defineConfig({
  timeout: "30000"  // ❌ Type 'string' is not assignable to type 'number'
});
```

The `timeout` field is typed as `number`, so passing a string is a compile error.

**Why it only works with object literals:**

If you extract the config to a variable first, the check is skipped:

```
const config = { testDir: './tests', timeOut: 30000 };
export default config;  // ✅ No error — TypeScript assumes the extra prop is intentional
```

That's why `defineConfig` expects the literal **inline** — it's the only way to trigger the excess property check. ⁠

https://playwright.dev/docs/api/class-testconfig
https://playwright.dev/docs/api/class-testoptions
https://playwright.dev/docs/api/class-testinfo
https://playwright.dev/docs/api/class-testinfoerror
https://playwright.dev/docs/api/class-testproject
https://playwright.dev/docs/api/class-teststepinfo
https://playwright.dev/docs/api/class-workerinfo

---

### if u have multiple playwright.config.ts files how to work with them

Without VS Code, you have three main approaches:

**1. `--config` flag (most direct)**

```
npx playwright test --config=playwright.staging.config.ts
npx playwright test -c playwright.prod.config.ts
```

Pair with npm scripts so you don't type it every time:

```
{
  "scripts": {
    "test:staging": "playwright test --config=playwright.staging.config.ts",
    "test:prod":    "playwright test --config=playwright.prod.config.ts"
  }
}
```

**2. `--project` (single config, multiple environments)**

If the differences are just `baseURL` / `retries`, you can keep **one** config and define environments as projects:

```
// playwright.config.ts
export default defineConfig({
  projects: [
    { name: 'dev',      use: { baseURL: 'http://localhost:3000' } },
    { name: 'staging',  use: { baseURL: 'https://staging.example.com' } },
    { name: 'production', use: { baseURL: 'https://example.com', retries: 0 } },
  ],
});
```

```
npx playwright test --project=staging
npx playwright test --project=production
```

**3. Environment variable (single config, env-driven)**

```
// playwright.config.ts
const env = process.env.TEST_ENV || 'local';
const urls = { local: 'http://localhost:3000', staging: 'https://staging.example.com', prod: 'https://example.com' };

export default defineConfig({
  use: { baseURL: urls[env] },
});
```

```
TEST_ENV=staging npx playwright test
```

**When to use which:**

|   |   |
|---|---|
|Approach|Best for|
|`--config`|Environments differ in structure (different `webServer`, `testDir`, reporters)|
|`--project`|Same tests, just different URLs/retries per env|
|`TEST_ENV`|One config, minimal branching, easy CI integration|

The Playwright docs actually recommend `--project` over separate config files for environment switching — separate config files are more useful when the **shape** of the config differs (e.g., API tests vs UI tests, or a monorepo with genuinely separate suites). ⁠

Without VS Code, you have three main approaches:

**1. `--config` flag (most direct)**

```
npx playwright test --config=playwright.staging.config.ts
npx playwright test -c playwright.prod.config.ts
```

Pair with npm scripts so you don't type it every time:

```
{
  "scripts": {
    "test:staging": "playwright test --config=playwright.staging.config.ts",
    "test:prod":    "playwright test --config=playwright.prod.config.ts"
  }
}
```

**2. `--project` (single config, multiple environments)**

If the differences are just `baseURL` / `retries`, you can keep **one** config and define environments as projects:

```
// playwright.config.ts
export default defineConfig({
  projects: [
    { name: 'dev',      use: { baseURL: 'http://localhost:3000' } },
    { name: 'staging',  use: { baseURL: 'https://staging.example.com' } },
    { name: 'production', use: { baseURL: 'https://example.com', retries: 0 } },
  ],
});
```

```
npx playwright test --project=staging
npx playwright test --project=production
```

**3. Environment variable (single config, env-driven)**

```
// playwright.config.ts
const env = process.env.TEST_ENV || 'local';
const urls = { local: 'http://localhost:3000', staging: 'https://staging.example.com', prod: 'https://example.com' };

export default defineConfig({
  use: { baseURL: urls[env] },
});
```

```
TEST_ENV=staging npx playwright test
```

**When to use which:**

|   |   |
|---|---|
|Approach|Best for|
|`--config`|Environments differ in structure (different `webServer`, `testDir`, reporters)|
|`--project`|Same tests, just different URLs/retries per env|
|`TEST_ENV`|One config, minimal branching, easy CI integration|

The Playwright docs actually recommend `--project` over separate config files for environment switching — separate config files are more useful when the **shape** of the config differs (e.g., API tests vs UI tests, or a monorepo with genuinely separate suites). ⁠

---

## Forcing on Actionability
https://playwright.dev/docs/actionability#forcing-actions

---

Playwright Guide - https://playwright.dev/docs/api/class-page#page-add-locator-handler

---

https://playwright.dev/docs/release-notes

---

Accessibility testing
https://playwright.dev/docs/accessibility-testing
https://playwright.dev/docs/aria-snapshots#aria-snapshots

---

https://playwright.dev/docs/test-sharding

## Realistic Hands-on Plan

### Phase 1: Local Rehearsal (10 min, no CI needed)

This lets you verify the full shard → blob → merge cycle before touching CI.

```Typescript
# 1. Write config with conditional reporter
# playwright.config.ts
import { defineConfig } from '@playwright/test';
export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  reporter: process.env.CI ? 'blob' : ['list'],
});
```

```
# 2. Run 4 shards sequentially (simulate 4 CI runners)
CI=1 npx playwright test --shard=1/4
CI=1 npx playwright test --shard=2/4
CI=1 npx playwright test --shard=3/4
CI=1 npx playwright test --shard=4/4
```

Issue -> Each shard **overwrites** `blob-report/` by default, so after shard 4 runs, only shard 4's zip remains. `merge-reports` then only sees one shard's data (or an empty/invalid folder).

**Fix — isolate each shard's output:**
```
CI=1 PLAYWRIGHT_BLOB_OUTPUT_DIR=blob-1 npx playwright test --shard=1/4
CI=1 PLAYWRIGHT_BLOB_OUTPUT_DIR=blob-2 npx playwright test --shard=2/4
CI=1 PLAYWRIGHT_BLOB_OUTPUT_DIR=blob-3 npx playwright test --shard=3/4
CI=1 PLAYWRIGHT_BLOB_OUTPUT_DIR=blob-4 npx playwright test --shard=4/4

# Collect all zips into one folder
mkdir -p all-blob-reports
cp blob-1/*.zip blob-2/*.zip blob-3/*.zip blob-4/*.zip all-blob-reports/

npx playwright merge-reports --reporter=html ./all-blob-reports
npx playwright show-report --host 0.0.0.0   
```


Each run writes a `.zip` into `blob-report/`. ⁠ Since blob filenames include the shard number, they don't clash — you can run all 4 and they coexist in the same folder. ⁠

```
# 3. Merge
npx playwright merge-reports --reporter=html ./blob-report
# 4. Open
npx playwright show-report
```

If you see all tests in one report, you're ready for CI.

### Phase 2: GitHub Actions (the real thing)

Create `.github/workflows/playwright.yml`:

```
name: Playwright Tests

on: [push]

jobs:
  playwright-tests:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false          # ← critical: let all shards finish even if one fails
      matrix:
        shardIndex: [1, 2, 3, 4]
        shardTotal: [4]

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}

      - name: Upload blob report
        if: ${{ !cancelled() }}   # ← upload even if tests failed
        uses: actions/upload-artifact@v4
        with:
          name: blob-report-${{ matrix.shardIndex }}
          path: blob-report
          retention-days: 1

  merge-reports:
    runs-on: ubuntu-latest
    if: ${{ !cancelled() }}       # ← run merge even when shards failed
    needs: [playwright-tests]     # ← waits for ALL 4 shards

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci

      - name: Download blob reports
        uses: actions/download-artifact@v4
        with:
          pattern: blob-report-*
          merge-multiple: true    # ← flatten all into one folder
          path: all-blob-reports

      - name: Merge into HTML report
        run: npx playwright merge-reports --reporter html ./all-blob-reports

      - name: Upload HTML report
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: playwright-report
          retention-days: 14
```

**Push to a branch, watch the Actions tab.** You'll see 4 parallel test jobs + 1 merge job. ⁠ Download the `playwright-report` artifact and open `index.html` — one unified report.

##### Explanation
## How it works

The workflow has **two jobs** that run sequentially:

### Job 1: `playwright-tests` (the shards)

```
shard 1/4 ──► runs 25% of tests ──► uploads blob-report-1
shard 2/4 ──► runs 25% of tests ──► uploads blob-report-2   (all 4 run in parallel)
shard 3/4 ──► runs 25% of tests ──► uploads blob-report-3
shard 4/4 ──► runs 25% of tests ──► uploads blob-report-4
```

Key details:

|   |   |
|---|---|
|Line|Why|
|`fail-fast: false`|Without this, GitHub **cancels the other 3 shards** the moment one fails. You'd never get a complete report.|
|`matrix.shardIndex: [1,2,3,4]`|Spawns 4 parallel jobs, each passing `--shard=1/4`, `--shard=2/4`, etc.|
|`--shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}`|Tells Playwright "you are shard N of M" — it deterministically picks your slice of tests.|
|`if: ${{ !cancelled() }}` on upload|By default, a step only runs if all prior steps passed. This ensures the blob is uploaded **even when tests fail** (which is when you need the report most).|
|`retention-days: 1`|Blob zips are intermediate; the merge job reads them within minutes. No need to keep them long.|

### Job 2: `merge-reports` (the combiner)

```
download blob-report-1 ─┐
download blob-report-2 ─┼──► all-blob-reports/ ──► merge-reports ──► playwright-report/ (HTML)
download blob-report-3 ─┤
download blob-report-4 ─┘
```

|   |   |
|---|---|
|Line|Why|
|`needs: [playwright-tests]`|Waits for **all 4 shards** to finish before starting.|
|`if: ${{ !cancelled() }}`|Runs the merge even if some shards failed. Without it, the merge job is skipped exactly when you need it.|
|`pattern: blob-report-*`|Matches all 4 artifacts by name prefix.|
|`merge-multiple: true`|**Flattens** all 4 artifacts into one flat directory. Without it, you'd get `all-blob-reports/blob-report-1/`, `all-blob-reports/blob-report-2/`, etc. — and `merge-reports` wouldn't find the zips.|
|`npx playwright merge-reports --reporter html ./all-blob-reports`|Reads all `.zip` files in that folder and produces one combined HTML report.|
|`retention-days: 14`|The final HTML report is what humans look at; keep it for two weeks.|

### The full data flow

```
push
 └─► 4 parallel jobs (shards)
       each: run tests → write blob-report/*.zip → upload as artifact
 └─► 1 merge job (after all shards)
       download all zips → flatten → merge → HTML report → upload as artifact
```

### Why not just run all tests in one job?

4 shards × 4 cores each = **~16x parallelism** across 4 GitHub runners. A 10-minute suite becomes ~2.5 minutes. The only cost is the merge step (~10 seconds).

### Phase 3: Things to break on purpose (learning by failure)

|                                              |                                                                           |
| -------------------------------------------- | ------------------------------------------------------------------------- |
| What to try                                  | What you'll learn                                                         |
| Remove `fail-fast: false`                    | One shard fails → others get cancelled → merge gets partial/missing blobs |
| Remove `if: ${{ !cancelled() }}` on upload   | Failed shard skips upload → merge report is missing that shard's tests    |
| Remove `merge-multiple: true` on download    | Blobs land in subfolders → `merge-reports` can't find them                |
| Set `shardTotal: [4]` but only write 2 tests | See how Playwright distributes (some shards get 0 tests)                  |
| Add a deliberately failing test              | Confirm the merged report shows the failure with screenshot + trace       |

---

### Why this is "realistic"

- You're using **GitHub's free tier** (2,000 min/month for private repos, unlimited for public). 4 shards × ~2 min each = ~8 min per push. You can iterate freely.
    
- The local rehearsal in Phase 1 catches config mistakes before you burn CI minutes.
    
- The "break on purpose" phase is where you actually _understand_ why each line exists — reading docs tells you _what_, breaking things tells you _why_.



---
https://playwright.dev/docs/trace-viewer

---
https://playwright.dev/docs/test-reporters#blob-reporter
https://playwright.dev/docs/trace-viewer
https://playwright.dev/docs/release-notes#-run-tests-with-bun
https://playwright.dev/docs/aria-snapshots#aria-snapshots
https://playwright.dev/docs/accessibility-testing
https://playwright.dev/agent-cli/commands/screenshots-pdf
https://playwright.dev/agent-cli/commands/test-debugging
https://playwright.dev/agent-cli/commands/tracing
https://playwright.dev/agent-cli/sessions
https://playwright.dev/mcp/configuration/browser-extension

https://playwright.dev/mcp/configuration/user-profile

https://playwright.dev/mcp/tools/console

https://playwright.dev/mcp/tools/pdf

https://playwright.dev/docs/release-notes#version-149

https://playwright.dev/mcp/configuration/options

https://playwright.dev/docs/test-components#migration-from-the-experimental-packages


```Typescript
import { defineConfig, devices } from 'playwright/test';

export default defineConfig ({
    use: {
        headless : true,
        locale: 'en-GB'
    },

    //workers: '50%',
    workers: 1,

    timeout : 30_000,

    expect : {
        timeout: 10_000,
    },

    testDir: 'tests/',

    projects: [
        {name: 'chromium' , use: devices['Desktop Chrome']},
        {name: 'firefox' , use: devices['Desktop Firefox']},
        {name: 'edge' , use: devices['Desktop Edge']},
    ],

    reporter : process.env.CI ? 'blob' : 'html',

});

```

```Typescript
import {test, expect} from 'playwright/test';

test.only('demo test', async({page,headless,browserName})=>{

    await page.goto('https://playwright.dev/docs/writing-tests');
    const EXPECTED_TITLE = 'Writing tests | Playwright';
    await expect(page).toHaveTitle(EXPECTED_TITLE);

    console.log(headless);
    console.log(browserName);
    if (headless) {
        console.log('Running in headless mode');
    }
    else {
        console.log('Running in headed mode');
    }
});

```

```Typescript
import {test,expect, chromium } from 'playwright/test';

let browser:any;
let context:any;
let page:any;

test.beforeAll('launch browser',async()=>{
    browser = await chromium.launch();
    context = await browser.newContext();

});

test.beforeEach('initialize page',async()=>{
    page = await context.newPage();
});

test.afterEach('kill page',async()=>{
    await page.close();
});


test.skip('without fixture', async()=>{
    await page.goto('https://playwright.dev/docs/writing-tests');
    const EXPECTED_TITLE = 'Writing tests | Playwright';
    await expect(page).toHaveTitle(EXPECTED_TITLE);
});

test.afterAll('close browser',async()=>{
    await context.close();
    await browser.close();
});

```