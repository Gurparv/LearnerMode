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

