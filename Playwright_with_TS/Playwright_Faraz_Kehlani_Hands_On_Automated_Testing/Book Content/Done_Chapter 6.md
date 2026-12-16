# Test Parallelization and Performance Optimization

As your test suite grows, waiting a long time for it to run can really slow you down, especially when you’re trying to ship quickly and frequently. That’s where test parallelization and performance optimization come in.
we’ll explore how Playwright’s parallelism model works
under the hood and how you can take full advantage of it. You’ll learn how to
run tests in parallel across multiple workers, split test suites across
continuous integration (CI) machines, and even run individual tests in
parallel when it makes sense. We’ll also look at practical ways to optimize
performance, such as controlling resource usage, blocking unnecessary
network requests, and keeping your system from getting bogged down.
On top of that, we’ll show you how to monitor things such as CPU and
memory usage, and how to use Playwright’s built-in tracing tools to catch
performance issues early.

The chapter is structured into these parts: 
1. [[#Optimizing parallel testing in Playwright]] 
2. [[#Managing resources to avoid bottlenecks]]
3. [[#Measuring and monitoring resource usage]]

## Optimizing parallel testing in Playwright 

### Understanding Playwright’s parallelism model
Playwright’s test runner (Playwright Test)is built from the ground up to make running tests in parallel easy. When you run `npx playwright test`, the runner automatically starts up a pool of workers, each one running in its own Node.js process. Playwright figures out how many workers to use by looking at your machine’s CPU count. By default, it uses one less than the total number of logical cores, but it always uses at least one.
Each worker picks up one complete test file at a time and runs it in isolation. It launches its own browser contexts to make sure nothing gets shared so that things such as cookies or local storage stay completely separate.
At runtime, Playwright distributes entire test files across all available workers. So, if you’ve got 20 test files and 4 workers, each worker will process about 5 files. Inside any given test file, the test cases run one after another (serially), unless you tell Playwright to run them in parallel (which we’ll cover later).

#### 1. Controlling the number of workers
You have two primary ways to customize how many workers Playwright uses. From the command line, you can use the --workers flag.
```
npx playwright test --workers=4
```

You can also use a percentage string, such as --workers=50%, and Playwright will allocate that percentage of your machine’s logical cores, rounding down to the nearest whole number. This approach is often convenient in scripts or on CI machines where you want to tie concurrency to available resources without hardcoding a number.

If you prefer to bake the setting into your repository, you can set the `workers` field in your `playwright.config.ts` file. For example, setting `workers: 6` in the configuration file means Playwright will never run with more than six workers, regardless of how many cores are detected. If you omit the `workers` field or set it to `undefined`, Playwright reverts to its auto-detection logic.

It’s common to guard against running too many workers in CI by conditionally reducing concurrency based on environment variables. For instance, you might check whether `process.env.CI` is truthy and then set `workers` to a lower number, which lets Playwright auto-detect only when running locally:

```Typescript
import { PlaywrightTestConfig } from '@playwright/test';
const config: PlaywrightTestConfig = {
 workers: process.env.CI ? 2 : undefined,
 use: {
 // Other browser options
 },
};
export default config;
```


#### 2. Parallelizing tests within a file
By default, once a worker picks up a test file, Playwright executes the tests inside that file one after another, in series. If you have multiple small test cases that could safely run at the same time, you can opt in to intra-file parallelism.
Playwright offers `test.describe.parallel()`, which lets you do group tests and have the runner treat each test in that group like its own worker task, all while still running within the same OS process:
```Typescript title="example.test.ts"
import { test, expect } from '@playwright/test';

test.describe.parallel('Parallel test suite', () => {
  
  test('Test 1 - Google.com has correct title', async ({ page }) => {
    await page.goto('https://google.com');
    await expect(page).toHaveTitle('Google');
  });

  test('Test 2 - Playwright.dev has correct title', async ({ page }) => {
    await page.goto('https://playwright.dev');
    await expect(page).toHaveTitle(/Playwright/);
  });

  test('Test 3 - GitHub has correct title', async ({ page }) => {
    await page.goto('https://github.com');
    await expect(page).toHaveTitle(/GitHub/);
  });

});
```

In practice, when a worker hits a `test.describe.parallel` block, it spins up a separate browser context for each test and runs them at the same time (within the global worker limit). So, this feature helps you speed up test suites with lots of small, independent tests by launching multiple browser contexts at once.

Another option to achieve the same result is to use the `test.describe.configure()` method, as in this example:
```Typescript title=""
import { test, expect } from '@playwright/test';

test.describe.configure({mode: 'parallel'}); 
  
test('Test 1 - Google.com has correct title', async ({ page }) => {
  await page.goto('https://google.com');
  await expect(page).toHaveTitle('Google');
});

test('Test 2 - Playwright.dev has correct title', async ({ page }) => {
  await page.goto('https://playwright.dev');
  await expect(page).toHaveTitle(/Playwright/);
});

test('Test 3 - GitHub has correct title', async ({ page }) => {
  await page.goto('https://github.com');
  await expect(page).toHaveTitle(/GitHub/);
});
```

`test.describe.configure()` lets you configure how tests inside
`test.describe()` blocks are run. Even though our tests aren’t wrapped in a
`test.describe()` block in this example, this configuration still affects the
overall test file. It ensures that each test can run concurrently

#### 3. Running all your Playwright tests in full parallel mode
By default, Playwright runs test files in parallel, but the tests within each file run one after another in the same worker process. If you’d like to make all tests across all files run at the same time, you can turn on full parallel execution by setting `fullyParallel: true` in your Playwright config:

```Typescript
// playwright.config.ts
export default defineConfig({
 fullyParallel: true,
});
```

Once that’s set, Playwright will try to run every test (no matter which file it’s in) in parallel, as long as your system has enough resources.
If you have multiple projects defined in your config (for example, different browsers, environments, or configurations), you don’t have to make all of them fully parallel. You can enable it just for certain ones:

```Typescript title="playwright.config.ts"
projects: [
  {
    name: 'chromium',
    use: { browserName: 'chromium' },
    fullyParallel: true, // only this project runs all tests in parallel
  },
  {
    name: 'firefox',
    use: { browserName: 'firefox' },
  },
],
```

So basically, `fullyParallel: true` in the root affects all projects, while `fullyParallel: true` inside a project affects only that project.

#### 4. Sharding (splitting up your tests)
If your team runs tests across multiple CI machines, you can speed things up by splitting your test suite into smaller chunks. This is called sharding. Playwright makes this easy with the `--shard=X/Y` flag
Let’s say you have two CI runners (Runner A and Runner B). You can divide
the test suite like this:
```
npx playwright test --shard=1/2
```

```
npx playwright test --shard=2/2
```

Playwright will automatically split the total test files into two equal parts and assign each runner its portion. Inside each shard, it will still use the configured number of workers to run tests in parallel, as in this example:
- You have 40 test files
- Runner A (--shard=1/2) runs files 1–20
- Runner B (--shard=2/2) runs files 21–40
- Each runner can still use, say, four workers to process its assigned files even faster

You can also add a `shard` field under the projects array or directly in the config. The `shard` setting has two fields: `total` and `current`. The `total` field specifies how many shards you want to split the test suite into (in other words, how many parallel parts you will run):
```Typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  shard: {
    total: 3,      // Total number of shards (splits)
    current: 1,    // This shard instance 
  },
});
```

The `current` field specifies which shard this particular Playwright process should run. The value of `current` starts from 1, so a value of `current: 1` represents the first shard, `current: 2` the second shard, and so on. Each shard will receive a distinct subset of the test files, and together, all shards will cover the entire test suite

![[Pasted image 20261207181343.png]]

#### 5. Fine tuning parallelism
When deciding how many workers to run or how many tests to execute in parallel, it’s important to balance both CPU and memory usage. Spawning too many workers on a machine with limited RAM can cause thrashing or even out of memory (OOM) errors. A good starting point is to retrieve the number of CPU cores programmatically:

```Typescript title="playwright.config.ts"
// playwright.config.js
const { defineConfig } = require('@playwright/test');
const os = require('os');

const cpuCount = os.cpus().length;

module.exports = defineConfig({
  workers: Math.max(1, cpuCount - 1),
  // other config options...
});
```
If you have some especially slow end-to-end (E2E) tests, consider placing them in a separate folder or marking them with custom annotations (such as `@slow` or `@e2e`) so you can run them with fewer workers:
```
:: Fast unit tests (50 files, short)
npx playwright test tests/unit --workers=8

:: Slow E2E tests (5–10 files, longer)
npx playwright test tests/e2e --workers=2
```

If your tests are very CPU-heavy, adding more workers may not help much:
you’ll just end up fighting over CPU time. On the other hand, if your tests are
mostly waiting on network or server responses (I/O-bound), you can often
run more workers without overwhelming your CPU.

If you have a test that needs a bit more time to run (maybe it’s dealing with
network requests, database operations, or animations), you can use the
`test.slow()` method to help it out.

Calling test.slow() tells the test runner to give that test extra time by
tripling the usual timeout, so it won’t fail just because it’s taking longer than
normal.
You can use test.slow() in two ways: either for a single test or for an entire
test suite. For an individual test, just call test.slow() inside the test
function, like this:

```Typescript title="example.test.ts"
import { test, expect } from '@playwright/test';

// Fast test
test('quick test', async ({ page }) => {
  await page.goto('https://google.com');
  await expect(page).toHaveTitle('Google');
});

// Slow test 
test('very slow test', async ({ page }) => {
  test.slow(); // Marking this test as slow

  // Simulate long-running test (1 minute)
  await page.waitForTimeout(60000);
});
```

![[Pasted image 20261207182049.png]]

## Managing resources to avoid bottlenecks

### Identifying common sources of bottlenecks
The first step to avoiding performance issues is knowing where they usually start.
- Too many browser, contexts or pages instances. Each new context creates its own browser profile on disk and takes up memory to handle rendering and JavaScript execution
- Another source of resource contention is unbounded parallelism. If you’re running dozens of tests at once (especially heavy E2E tests), your machine can get overwhelmed. Running too many tests in parallel can max out CPU cores, run out of file descriptors, or clog up the network adapter with too many simultaneous resource requests.
- Another thing to watch out for is that Playwright will load everything on the page by default unless you tell it otherwise. That means every image, CSS file, font, JavaScript bundle, ad, and analytics beacon will get downloaded. But if you don’t actually need the full page to render (say you’re just checking for a heading or testing an API call), waiting on all those extra assets is a waste of CPU, memory, and network bandwidth
- Lastly, it’s a good idea to close pages or contexts when you’re done with them. Leaving them open can quietly use up system resources.

### Reusing browser instances and contexts
```Typescript title="example.test.ts"
// anti-pattern:
for (const url of urls) {
  const browser = await chromium.launch();
  const context = await browser.newContext();
  const page = await context.newPage();
  await page.goto(url);
  // ...
  await browser.close();
}

// recommended:
const browser = await chromium.launch();

for (const url of urls) {
  const context = await browser.newContext();
  const page = await context.newPage();
  await page.goto(url);
  // do your checks...
  await context.close();
}

await browser.close();
```

While each `browser.newContext()` method still uses some memory (since it creates a new profile and browser state), it’s much lighter than launching a full browser process every time.

## Blocking or stubbing unnecessary network requests
By default, each Playwright page will load all resources referenced by the web page, but you don’t always need everything for your tests. Playwright allows you to intercept and control network traffic through its page routing feature. This lets you block, modify, or simulate network requests as needed.

For example, if your test is only checking text content or validating a specific API call, you can skip loading image formats such as `.png, .jpeg, .svg`, and so on:

```Typescript title=example.test.ts
await page.route('**/*.{png,jpg,jpeg,svg,gif}', (route) => route.abort());
```
Or, if you want to be more targeted, you can block requests to specific domains, such as `ads` or `analytics`:
```Typescript title=example.test.ts
await page.route('**/ads.googleads.com/**', (route) => route.abort());
await page.route('**/analytics.googleads.net/**', (route) => route.abort());
```

Blocking unnecessary requests like this reduces CPU load because the browser does not need to decode large image files, saves memory by not allocating textures for images, and speeds up navigation by eliminating potentially slow third-party requests.

You can also take it a step further by simulating network responses. With Playwright’s route interception, you can “fake” responses for API calls, which is handy when you don’t want to rely on a live backend. For example, here’s how you can stub the `/api/user/profile` call:
```Typescript title=example.test.ts
await page.route('**/api/user/profile', (route) => {
  route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify({ name: 'Test User', id: 123 }),
  });
});
```

### Limiting heavy artifacts: screenshots, videos, and traces
Screenshots, videos, and performance traces are extremely useful for debugging test failures, but saving them for every single test can quickly eat up disk space and slow down your tests. You can configure Playwright to capture these artifacts only when you need them, such as when a test fails or is retried.

A great starting point is to set your configuration like this:
```Typescript title=example.test.ts
test.use({
  trace: 'on-first-retry',
  screenshot: 'only-on-failure',
  video: 'retain-on-failure',
});
```
or
```Typescript title=playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  use: {
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  // ...
});   
```

This applies globally to every test. ⁠ You _can_ override per-file or per-`describe` block with `test.use({ ... })` in a test file, but for recording settings like these, the config file is the standard and recommended place.

If you want to capture an artifact in a specific test (say, a one-off screenshot), you can still do so easily:
```Typescript title=example.test.ts
await page.screenshot({ path: `screenshots/test-A-${Date.now()}.png`, fullPage: false });
```

Of course, if you truly need video for every test (perhaps for compliance reasons or client demos), you can absolutely do that. Just be mindful of performance: lower the video resolution, run in a container with fast disk I/O, or adjust recording intervals to keep things running smoothly, even if lots of `.webm` files are generated.

---

# Measuring and monitoring resource usage

While Playwright doesn’t generate resource usage reports out of the box, it gives you everything you need to gather valuable metrics, just like you would in a real browser. You can tap into browser performance APIs, use the Chrome DevTools Protocol (CDP) for Chromium-based browsers, and leverage Playwright’s built-in tools such as `page.evaluate`, CDP sessions, network event listeners, and tracing.

Here’s how resource tracking can help you:
- If a new code change accidentally adds a memory leak or makes your scripts too CPU-heavy, tests that monitor performance will catch it before it impacts users. 
- Playwright allows you to simulate various scenarios, like a low-end mobile device or a slow network. By benchmarking your app in these environments, you can make sure it works well for everyone. 
- You can set thresholds such as keeping Largest Contentful Paint under 2 seconds (we’ll explain what that means soon) and write tests that fail if those limits are exceeded. This helps you maintain consistent performance as your app evolves

### Using built-in browser performance APIs
Modern browsers give us a set of useful performance APIs (such as Navigation Timing, Resource Timing, Paint Timing, Memory, and Web Vitals) that we can access right from JavaScript. With Playwright’s`page.evaluate` method, you can run these calls directly in the browser context and get back raw performance data to analyze.

### Navigation and resource timing
The Navigation Timing API gives you detailed timestamps for each stage of the page load process: everything from Domain Name System (DNS) lookup to Transmission Control Protocol (TCP) handshake to Document Object Model (DOM) processing.

You can pull this data like so:
```Typescript title=example.test.ts
import { test } from '@playwright/test';

test('Measure navigation timings', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Wait until the page is fully loaded
  await page.waitForLoadState('load');

  // Extract navigation timing metrics
  const timing = await page.evaluate(() => {
    const navEntry = performance.getEntriesByType('navigation')[0];
    return {
      startTime: navEntry.startTime,
      connectEnd: navEntry.connectEnd,
      domContentLoaded: navEntry.domContentLoadedEventEnd,
      loadTime: navEntry.loadEventEnd - navEntry.startTime,
    };
  });

  // Log the timings (you can also add assertions here if you want)
  console.log('Navigation timings:', timing);

  // Example assertion: ensure loadTime is less than 5 seconds
  // expect(timing.loadTime).toBeLessThan(5000);
});
```

These numbers give you a clear picture of how long each part of the page
load takes, which is helpful for identifying bottlenecks:
- `startTime`: When navigation started
- `connectEnd`: When the connection to the server finished (including DNS
 and TCP handshake)
- `domContentLoaded`: When the DOMContentLoaded event finished firing
(meaning the initial HTML has been completely loaded and parsed)
- `loadTime`: The total page load time

Likewise, the Resource Timing API lets you see when each individual resource (images, scripts, stylesheets, etc.) starts and finishes downloading, and how big it is:
```Typescript title=example.test.ts
const resources = await page.evaluate(() => {
  return performance.getEntriesByType('resource').map(r => ({
    name: r.name,
    startTime: r.startTime,
    duration: r.duration,
    decodedBodySize: r.decodedBodySize,
    transferSize: r.transferSize, 
  }));
});
console.log('Resource timings:', resources);
```

This code builds and returns an object containing five key metrics:
- `name`: The resource URL
- `startTime`: When the resource started loading
- `duration`: How long it took to load
- `decodedBodySize`: The uncompressed size of the resource
- `transferSize`: The actual size transferred over the network

This helps you quickly spot large or slow-loading assets that may be dragging down your load times.

### Paint timing and web vitals

Paint timing gives you great insight into how fast and smoothly your web page is loading for users. Two key metrics to start with are First Paint and First Contentful Paint (FCP).

You can capture them using the Paint Timing API:
```Typescript title=example.test.ts
import { test } from '@playwright/test';

test('Measure paint timings', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  const paintMetrics = await page.evaluate(() => {
    const paintEntries = performance.getEntriesByType('paint');
    return paintEntries.map(e => ({
      name: e.name,
      startTime: e.startTime,
    }));
  });

  console.log('Paint timings:', paintMetrics);

});
```

This helps you understand how quickly your page starts showing something useful to the user.

For deeper insights, metrics such as Largest Contentful Paint (LCP) and Cumulative Layout Shift (CLS) are helpful. These go beyond the initial paint and tell you when the largest piece of content finishes loading, and whether any annoying layout shifts happen during the load.

Tracking LCP requires a bit more work: you can use the `PerformanceObserver` API inside the page to watch for `largest-contentful- paint` events. The observer keeps track of the latest LCP value and stores it in a simple global function (`window.__lcp`) that you can call later to retrieve the result after navigation is done.

Here’s an example of tracking LCP
```Typescript title="example.test.ts"
import { test, expect } from '@playwright/test';

test('measure LCP on google.com', async ({ page }) => {
  // Inject the LCP observer *before* navigation
  await page.addInitScript(() => {
    let lcp;
    new PerformanceObserver((entries) => {
      entries.getEntries().forEach((e) => {
        lcp = e.startTime;
      });
    }).observe({ type: 'largest-contentful-paint', buffered: true });
    window.__lcp = () => lcp;
  });

  await page.goto('https://www.google.com', { waitUntil: 'load' });

  // Wait a bit to let paints complete
  await page.waitForTimeout(3000);

  // Read the LCP value
  const lcpValue = await page.evaluate(() => window.__lcp());
  console.log('Largest Contentful Paint:', lcpValue, 'ms');

  // Good LCP is <= 2s
  expect(lcpValue).toBeLessThanOrEqual(2000); 
});
```

The core of this script is the use of `page.addInitScript`. This command
injects a JavaScript snippet into the page’s environment before the page itself
starts to load. This injected script sets up `PerformanceObserver`, a standard
browser API designed to listen for performance events. By setting it up early,
the script guarantees it can capture the `largest-contentful-paint` event
whenever it occurs during the page load process. The observer stores the LCP
time in a global window variable, `window.__lcp`, making it accessible later.

Note - If the page you’re testing performs redirects (for example, `amazon.com` redirecting to a regional domain), specify the final destination URL or disable redirects to ensure accurate LCP measurements.

### Memory usage
In Chrome or a Chromium-based browser, you can check out JavaScript heap
memory statistics with the `window.performance.memory` object. This handy
object gives you detailed info about how much memory the JavaScript
engine is using. For example, `usedJSHeapSize` tells you how much of the
JavaScript heap is currently being used, while `totalJSHeapSize` shows the
total size that’s been allocated.

If you’d like to grab this info programmatically, here’s a simple script you can use:
```Typescript title=example.test.ts
const memoryUsage = await page.evaluate(() => {
  return performance.memory
    ? {
        usedJSHeap: performance.memory.usedJSHeapSize,
        totalJSHeap: performance.memory.totalJSHeapSize,
      }
    : null;
});
console.log('Memory usage:', memoryUsage);
```

This code checks whether `performance.memory` is available. If it is, the code returns an object with the current and total JavaScript heap sizes; if not, it simply returns `null`.

Note - It’s good to keep in mind that `performance.memory` is a nonstandard API. This means it isn’t part of any official web specification and generally only works in Chromium-based browsers (such as Chrome and Edge). Because of this, it’s not a reliable option for memory profiling across different browsers.

### Capturing metrics via Chrome DevTools Protocol (CDP)

In browsers based on Chromium (such as Chrome or Edge), Playwright’s `newCDPSession` object makes it easy to open a direct line of communication with the browser’s inner workings.

This lets you tap into detailed performance and network data, such as the effects of CPU throttling, the number of bytes transferred, DOM complexity, and key timing details.

Getting started is straightforward: first, launch a Chromium instance and
create a browser context and a page. Then, use `newCDPSession` to create a
session tied specifically to that page. Once you’re connected, you can enable
the `Performance` and `Network` domains with `Performance.enable` and
`Network.enable`:
```Typescript title=example.test.ts
import { test } from '@playwright/test';

test('Collect performance metrics with throttling', async ({ browser }) => {
  const context = await browser.newContext();
  const page = await context.newPage();

  // Create a CDP session for this page:
  const session = await context.newCDPSession(page);
  await session.send('Performance.enable');
  await session.send('Network.enable');

  // Optionally throttle network & CPU:
  await session.send('Network.emulateNetworkConditions', {
    offline: false,
    latency: 100,               // ms
    downloadThroughput: 75000,  // bytes/sec
    uploadThroughput: 25000,
  });
  await session.send('Emulation.setCPUThrottlingRate', { rate: 4 }); // Simulate 4× slower CPU

  // Navigate and wait for load:
  await page.goto('https://playwright.dev');

  // Retrieve performance metrics:
  const metricsResponse = await session.send('Performance.getMetrics');
  console.log('CDP Performance metrics:', metricsResponse.metrics);

  await context.close();
});
```

![[Pasted image 20261208121105.png]]

![[Pasted image 20261208121123.png]]

![[Pasted image 20261208121137.png]]

### Listening to network events for resource-level data

Listening to network events while automating a browser is a great way to capture detailed data about every network request a page makes. If you want to know exactly how long each request takes and how large the responses are, you can use the `requestfinished` event provided by the `page` object. This event fires whenever a network request has fully completed (meaning the entire response has been received).
To set this up, you can start with a simple array called `networkRequests` to store information about each request. Then, add an event listener to `page.on('requestfinished')`. Inside the event handler, you can retrieve the `response` object for the completed request by calling `await request.response()`. This object provides useful details such as timing information and response headers:

```Typescript title=example.test.ts
import { test, expect } from '@playwright/test';

test('Capture network request details', async ({ page }) => {
  // Store network request data
  const networkRequests = [];

  // Listen for requestfinished event
  page.on('requestfinished', async (request) => {
    const response = await request.response();
    const timing = request.timing();
    
    networkRequests.push({
      url: request.url(),
      method: request.method(),
      resourceType: request.resourceType(),
      status: response?.status(),
      responseSize: (await response?.body())?.length || 0,
      duration: timing.responseEnd - timing.requestStart,
      startTime: timing.startTime
    });
  });

  // Navigate to the test page
  await page.goto('https://playwright.dev/');

  // Wait for page to load completely
  await page.waitForLoadState('networkidle');

  // Log collected network requests
  console.log('Network Requests:', networkRequests);

  // Basic assertion to verify page loaded
  await expect(page).toHaveTitle(/Playwright/);

  // Example assertions for network requests
  expect(networkRequests.length).toBeGreaterThan(0);
  expect(networkRequests.some(req => req.status === 200)).toBe(true);
});
```

Once the page has fully loaded (usually after you call `page.goto()`), you can check the requests array to see all the data you’ve collected `networkRequests.push({...})` helps you create a detailed log of everything happening on the network while your test runs. Every time a network request completes, its key details are captured and added as a neatly structured object to the `networkRequests` array.
Let’s look at the properties being added to each object:
![[Pasted image 20261208122046.png]]

![[Pasted image 20261208122104.png]]

Later in the script, we use this `networkRequests` array to ensure that some requests occurred and that at least one request returned a `200` status code:
```Typescript title=example.test.ts
expect(networkRequests.length).toBeGreaterThan(0);
expect(networkRequests.some(req => req.status === 200)).toBe(true);
```

This approach is helpful for performance tuning and debugging because it gives you a clear view of how each resource affects your page’s load time and bandwidth usage.

Note -> Ensure that all resources have loaded before grabbing metrics. Relying solely on `page.goto` might miss late‐loading assets (web fonts and analytics scripts).

### Leveraging Playwright tracing for deeper profiling
Tracing in Playwright is more than just capturing test logs or screenshots: it gives you an interactive trace file that helps you really understand what’s happening in your application during automated tests

You usually start tracing at the beginning of a test or around a section you want to inspect, and then stop it once the key interactions are done.
This generates a .`zip` trace file that you can open in Playwright’s Trace Viewer.
The viewer gives you an easy-to-navigate timeline and a visual playback of each step, so you can rewind and explore exactly how the browser state changed over time.

It’s simple to configure tracing in your `playwright.config.ts` file:
```Typescript title=example.test.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    trace: 'on-first-retry', // Options: 'on', 'off', 'retain-on-failure', 'on-first-retry'
  },
});
```
Alternatively, enable trace recording in your test file like this:
```Typescript title=example.test.ts
import { test } from '@playwright/test';

test.use({ trace: 'on' }); // or 'retain-on-failure' etc.

test('test', async ({ page }) => {
  // your test steps here
});
```

After running tests, Playwright will generate trace files, usually stored in the following:
```
./test-results//trace.zip
```

You can open Trace Viewer by running this command:
```
npx playwright show-trace test-results/test-name/trace.zip
```

==Tracing is particularly helpful in CI environments==. Debugging failed tests in CI can be tricky, but saving a trace artifact lets you reproduce the issue locally with all the context they need. The trace viewer makes it easy to answer questions such as Which API request failed? Was the button actually clickable? Did something weird happen during rendering?

![[Pasted image 20261208124403.png]]

![[Pasted image 20261208124417.png]]

Summary 
In this chapter, we explored how Playwright’s built-in parallelization features and smart performance optimizations can help you run your tests faster and more efficiently. We looked at how to manage workers, parallelize tests inside and across files, and shard your test suite to take full advantage of CI machines. 

We also talked about practical ways to avoid common performance pitfalls, such as reusing browsers and contexts, blocking unnecessary network requests, and controlling how many artifacts (screenshots, videos, and traces) you generate. And finally, we saw how to track and measure resource usage so you can catch performance issues early and keep your app running smoothly.

With these techniques, you’ll speed up your test runs and make them easier to maintain. Playwright gives you all the tools you need to keep your tests fast and your feedback loop tight. In the next chapter, we’ll discuss incorporating Playwright tests into CI/CD workflows using GitHub Actions.