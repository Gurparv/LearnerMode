### Common Built-In Fixtures
One specificity of Playwright Test is that it is based on fixtures. You can see them as a kind of dependency injection that also takes care of the test lifecycle. We’ll develop more on that later in a later chapter, which details how to use fixtures and also write your own.

We perform tests or automation on a page, that comes from an isolated context from a browser.

Another way to put it:
- Browser is Chromium, Firefox, WebKit…
- Context is an incognito session
- Page is a tab in this session

Without fixtures, you’ll have to create a page (with its isolated context) on each test. We can keep the browser for the whole test suite.

```Typescript title=example-no-fixture.spec.ts
import { test, expect, chromium } from "@playwright/test";
test.describe("example", () => {
  // Test setup
  let browser, context, page;
  test.beforeAll(async () => {
    browser = await chromium.launch();
  });
  test.afterAll(async () => {
    await browser.close();
  });
  test.beforeEach(async () => {
    context = await browser.newContext();
    page = await context.newPage();
  });
  test.afterEach(async () => {
    await context.close();
  });
  test("has title", async () => {
    await page.goto("https://playwright.dev/");
    // Expect a title "to contain" a substring.
    await expect(page).toHaveTitle(/Playwright/);
  });
  test("get started link", async () => {
    await page.goto("https://playwright.dev/");
    // Click the get started link.
    await page.getByRole("link", { name: "Get started" }).click();
    // Expects page to have a heading with the name of Installation.
    await expect(
      page.getByRole("heading", { name: "Installation" })
    ).toBeVisible();
  });
});
```

```typescript title=example-fixtures.spec.ts
import { test, expect } from '@playwright/test';
test.describe('example', () => {
  test('has title', async ({ page }) => {
    await page.goto('https://playwright.dev/');
    // Expect a title "to contain" a substring.
    await expect(page).toHaveTitle(/Playwright/);
  });
  test('get started link', async ({ page }) => {
    await page.goto('https://playwright.dev/');
    // Click the get started link.
    await page.getByRole('link', { name: 'Get started' }).click();
    // Expects page to have a heading with the name of Installation.
    await expect(
      page.getByRole('heading', { name: 'Installation' }),
    ).toBeVisible();
  });
});
```

Without Playwright Test’s fixtures, you have to manage this lifecycle by yourself. Cumbersome. With fixtures, the highlighted test setup code in Listing 2-1 is not needed! It is replaced by the page fixture that has been passed by Playwright Test. That’s much clearer.

If you need to manage context yourself in a test, you still can. Simply use { page, context } in your test function parameter. You can also use page.context(), very handy when your app opens a new page as it will in the same context.

### Organizing Your Tests
From describe block to projects, here are different solutions to organize even the biggest test suites.

#### Inside a Test File

The first way to have a clean and flexible organization of tests is to have simple and readable test files. I personally use the Arrange Act Assert pattern to keep test cases easy to read.

As the name suggests, it means separating your code into three steps:

- **Arrange:** You may need some environment setup; go to the page to test, login. This is only preparation work for the test case.
- **Act:** You perform an action that will create a change.
- **Assert:** You can then assert that the state of the web app is as expected.

You can either add comments to make the usage of the pattern explicit or simply add newlines to separate the steps.

Arrange Act Assert
```Typescript
test('get started link', async ({ page }) => {
  await page.goto('https://playwright.dev/');
  await page.getByRole('link', { name: 'Get started' }).click();
  await expect(page.getByRole('heading', { name: 'Installation' })).toBeVisible();
});
```

End-to-end tests can become verbose as they usually have a lot of actions, compared to unit tests that have a much smaller perimeter. Playwright Test offers step to organize the insides of your tests. It is not only useful in the test code, but the reports will also display the steps name.

```
test("test", async ({ page }) => {
  await test.step("Log in", async () => {
    // ...
  });
  // ...
});
```

Like other popular test frameworks, describe helps you to group related tests together. We also have `beforeAll, afterAll, beforeEach, afterEach` hooks for set up and teardown respectively for all, and for each test of a describe.2

describe and hooks
```Typescript
test.describe("a well organized test suite", () => {
  test.describe("logged in", () => {
    test.beforeEach(async () => {
      await test.step("login", async () => {
        // ...
      });
    })
    test("test 1", async () => {
      // ...
    });
    test("test 2", async () => {
      // ...
    });
  });
  test("logged out", async () => {
    // ...
  });
});
```

#### Files and Folders
An obvious way to organize tests is to do so by file names and folders.

By default, Playwright Test will run files with the name of the form *.spec.ts in the testDir. This can be configured in playwright.config.ts as in Listing [2-5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#PC7).

```Typescript title=playwright.config.ts
import { defineConfig } from '@playwright/test';
export default defineConfig({
  testDir: './e2e',
  testMatch: '*todo-tests/*.spec.ts',
  testIgnore: '*test-assets',
});
```

This can also be done with the Command Line Interface
```cmdline
# run a file
npx playwright test my.spec.ts
# a folder
npx playwright test folder/
# pattern that does a partial match
npx playwright test mobile
# regex
npx playwright test "example.*spec"
```

Tip

To verify your pattern and rules without running the tests, you can simply use the --list option.

```
npx playwright test --list
```

#### Fine-Grained Rules with Tags

Sometimes, the different case combinations are more complex, and organizing tests by folder is just not enough. I develop applications that will run on different sets of devices: TV, desktop, and mobile. Some of my tests must run only on TV, some never on TV, and the other tests on every platform.

For that, we’ll use a combination of tags and grep. First, we need to add tags to our tests. Tags must start with @. It can be done at the test level, but I found doing it on describe is clearer.

Then you can use the --grep option to do the filtering.
```
# one tag
npx playwright test --grep @a
# OR
npx playwright test --grep "@a|@b"
# AND
npx playwright test --grep "(?=.*@a)(?=.*@b)"
--grep-invert is to exclude a tag
# exclude a tag
npx playwright test --grep-invert @a
# OR
npx playwright test --grep-invert "@a|@b"
```

You can use them together
```
# can use both
npx playwright test --grep @a --grep-invert @b
```

#### Projects
You can use test folder, pattern, and tags in Playwright configuration file, but there is more: you can group together browser configuration with complex test matching in a coherent project. A project is a group of tests with the same configuration. All the tag and folder filters we just saw are available in projects, making them the ultimate way to organize your tests.

Consider Listing [2-6](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#PC11).

- Checkout project will override the test directory.
- TV excludes tests that can’t run on TV, with a custom device setup.
- Mobile uses the Pixel 5 device definition.

Then you can either run all or select a specific project. For example, checkout tests with npx playwright test --project=checkout

```Typescript title=playwright.config.ts
import { defineConfig, devices } from "@playwright/test";
export default defineConfig({
  testDir: "./e2e",
  projects: [
    {
      name: "checkout",
      testDir: "./e2e/checkout",
      use: { ...devices["Desktop Chrome"] },
    },
    {
      name: "TV",
      use: {
        userAgent:
          "Mozilla/5.0 (SMART-TV; LINUX; Tizen 8.0) AppleWebKit/537.36 (KHTML, like Gecko) 108.0.5359.1/8.0 TV Safari/537.36",
        viewport: {
          width: 1920,
          height: 1080,
        },
        defaultBrowserType: "chromium",
      },
      grepInvert: /@noTV/,
    },
    {
      name: "mobile",
      use: { ...devices["Pixel 5"] },
      grep: /@mobile/,
    },
  ],
});
```

There is one last practice to help you organize your tests. If you have many tests with different goals and setup, you might want to consider having ==multiple playwright.config.ts files.==

#### blur, focus, and Low-Level Actions
All the methods we’ve seen perform actionability check and focus the input. Here are some ways to have more control:

- Actionability check can be bypassed with the `force` option.
- `blur` and `focus` can be called manually.
- `page.mouse` can move the mouse, click, perform mouse down and up, trigger scroll wheel.
- `page.keyboard` gives you access to the keyboard. You can press a key, repeat, key down and up.
- `dispatchEvent` is available to send a standard or custom event.

These are low-level and are usually not necessarily, so I advise using them sparingly.

### Get Rid of Overlays
“We value your privacy”, “Subscribe to our newsletter!”, “We like cookies ![An oval symbol containing seven teardrop shapes arranged in a circular pattern.](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9798868821608/files/images/663122_1_En_2_Chapter/663122_1_En_2_Figa_HTML.jpg) ”, “Check our new 72-pages terms of use”, “This is probably illegal in the European Union” – these annoying messages are now everywhere. They are not only annoying, but they hurt accessibility and testability.

If you are developing a website or an application, my first advice is to do less of those dialogs and popups. For example, you do not need a cookie banner if you don’t collect cookies. You can have usage statistics without collecting personal information.

The next best thing is to block these annoyances if they perturb your test.

1. 1.
    If its behavior is consistent, like a one-time cookie banner at the start of a new session, you should dismiss it as part of your test. Click on the “OK” button from the overlay, and carry on with the rest of the test.
2. 2.
    You may not have to do anything: maybe it is not blocking for the test. Or performing an action on another element will make it disappear.
3. 3.
    If it’s random or appears on several occasions during the test, you should consider addLocatorHandler.

As the name suggests, this is to add a function that will handle the overlay if the designated Locator appears. We accept cookies in the following example.

Playwright Guide - https://playwright.dev/docs/api/class-page#page-add-locator-handler

```Typescript
const overlay = page.getByTitle("Consent window");
await page.addLocatorHandler(overlay, async () => {
  await overlay
    .contentFrame()
    .getByRole("button", { name: "Accept all" })
    .click();
});
// test starts
// ...
```

A more radical way is to remove the Element from the DOM by executing JavaScript from within the tested page.

```Typescript
const overlay = page.getByTitle("Consent window");
await page.addLocatorHandler(overlay, async () => {
  await overlay.evaluate((el) => el.remove());
});
// test starts
// ...
```

As for `window.alert(), confirm(), or prompt()` dialogs, they are automatically dismissed by Playwright. If you want to manage them, you’ll have to do it through `page.on('dialog')` event.

Web-first assertions are also called auto-retrying assertions. I prefer the first one, as it conveys the meaning that it is based on the DOM. One interesting thing to note is that these assertions are asynchronous for two reasons:

- Playwright drives browsers via their debug protocol in a client–server manner; between the test runner and the browser. This client–server architecture is asynchronous by nature. If you forget to await your actions and assertions, you are just doing “fire and forget” and your tests will be unstable.
- Playwright will retry automatically web-first assertions until they are satisfied as part of its auto-waiting mechanism. This tackles flakiness by introducing waiting if necessary.
    For example, if you expect an element to be visible at a given time you might have issues. It might work most of the time on your machine. But you may have overlooked that the component needs hydration from network, or make calculation, or reads the local storage. These time-consuming actions may be extremely fast on your machine, but might be a tad slower on the Continuous Integration, or on a computer with less horsepower than yours, or on a low-end mobile with a 3G network…
    

Warning

Don't forget to await your web-first assertions! If you think Playwright auto-waiting is too long, you can adjust the retry timeout per expect or in the configuration file.

### Snapshots

Snapshot testing is a common practice that consists of taking a snapshot of something, an Object, DOM, an image, and comparing it to a reference file previously saved. The assertion fails if the two snapshots do not match.

In the case of Playwright, it can be useful to assert API response. We will see later that it can also be handy for approval testing.

```Typescript
expect(JSON.stringify(json.data)).toMatchSnapshot();
```

Note that because toMatchSnapshot() does not depend on the DOM or browser, it is not asynchronous and does not need to be awaited.

The first time you run this method, the test will fail because there is no snapshot file yet. Playwright will create it automatically for you, and consequent runs will pass. To update the snapshot, you should use the option --update-snapshots, shortcut -u.

Snapshot files are code, or at least you should treat them as such. It means that they should be checked-in into your version control system (e.g., git), you should do peer-review on the snapshots when there is a change, and you might have to manage merge conflicts.

Warning

Be careful to not over-rely on snapshot tests. They are convenient and fast, but don't overlook changes and update snapshots files without review. By doing so, your tests lose value as you may easily let bugs slip.

`toMatchSnapshot()` makes comparison on strings. It can also compare images, but this is not encouraged anymore. Instead, you should use the dedicated `toHaveScreenshot()` for visual regression tests.

### Aria Snapshots
This is the latest addition to Playwright snapshots, and probably the most useful of the three. Let’s explore this assertion in detail.

You already know the DOM, the Document Object Model, maybe the CSSOM, its CSS counterpart. But do you know the AOM? The Accessibility Object Model is an API to access the accessibility tree, which describes a web page for assistive technologies. The accessibility tree will concentrate on the content and structure of the document, making it readable and easy to navigate. The AOM is part of WAI-ARIA. The Web Accessibility Initiative – Accessible Rich Internet Applications (WAI-ARIA) specifies how to increase the accessibility of web pages and web applications. The great thing about accessibility is that it is both friendly to humans and machines. This is not surprising: If you think about it, there are some commons between assistive technology like a screen reader and an automation framework like Playwright.

Listing [2-12](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#PC34) is an Aria snapshot that represents the accessibility tree of an Element. Can you make sense of it?

```
- banner:
  - heading "Playwright enables reliable end-to-end testing for modern web apps." [level=1]
  - link "Get started":
    - /url: /docs/intro
  - link "Star microsoft/playwright on GitHub":
    - /url: https://github.com/microsoft/playwright
  - link "72k+ stargazers on GitHub":
    - /url: https://github.com/microsoft/playwright/stargazers
```

The Element is a banner that contains a heading (a `<h1>`), and three links. I find this snapshot very descriptive and easy to read. The nice thing about ARIA snapshot is that they will only take into account meaningful information from your HTML, and will ignore the implementation details.

These different HTML snippets (Listing [2-13](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#PC35)) will yield the same accessibility ARIA snapshot.

```
<a
  class="gh-count"
  href="https://github.com/microsoft/playwright/stargazers"
  rel="noopener noreferrer"
  target="_blank"
  aria-label="72k+ stargazers on GitHub"
  style="display: block"
>
  72k+
</a>
<a href="https://github.com/microsoft/playwright/stargazers">
  72k+ stargazers on GitHub
</a>
```

class, rel, and style are all implementation details that will not affect the basic functionalities of this link.

You can pass the expected snapshot as an argument. Otherwise, the snapshot file will be written to the disk.

```
// Should match expected
await expect(locator).toMatchAriaSnapshot(`
- link "72k+ stargazers on GitHub":
  - /url: https://github.com/microsoft/playwright/stargazers`);
// Should match *.aria.yml file
await expect(locator).toMatchAriaSnapshot();
```

Similarly to other snapshot assertions, you’ll have to run the test once to generate the reference files. Use --update-snapshots (shortcut -u) to update the snapshot.

ARIA snapshots are very flexible: you can match the accessibility exactly, or just partially; ignore some Elements, use regular expressions.

```
# You can match all attributes
- heading "Title" [level=1]
# Or omit some
- heading "Title"
- heading [level=1]
- heading
# Use Regex
- heading /Issues \d+/
# But you can't match string partially without Regex
- heading "Playwright enables reliable end-to-end testing for modern web apps."
# This will not work
- heading "Playwright enables"
```

The same goes for Elements, you don’t have to list all of them.

```
- banner:
  - heading "Playwright enables reliable end-to-end testing for modern web apps." [level=1]
  - link "Get started":
    - /url: /docs/intro
# Still work if this link is commented out
#  - link "Star microsoft/playwright on GitHub":
#    - /url: https://github.com/microsoft/playwright
  - link "72k+ stargazers on GitHub":
    - /url: https://github.com/microsoft/playwright/stargazers
```

Or on the contrary, you can be strict:
```
- banner:
  - /children: equal
  - heading "Playwright enables reliable end-to-end testing for modern web apps." [level=1]
  - link "Get started":
    - /url: /docs/intro
# Snapshot will not match because of this part
#  - link "Star microsoft/playwright on GitHub":
#    - /url: https://github.com/microsoft/playwright
  - link "72k+ stargazers on GitHub":
    - /url: https://github.com/microsoft/playwright/stargazers
```

The /children can be set to

- contain (default): Matches if all specified children are present in order
    
- equal: Matches if the children exactly match the specified list in order
    
- deep-equal: Matches if the children exactly match the specified list in order, including nested children
    

I personally love ARIA snapshot because it focuses on what is important. First, they break when they should: meaningful content changed, or content structure was affected. Second, they don’t break on unimportant changes: a CSS class changed, a developer did some refactoring, and a `<span>` was introduced. ARIA snapshots are ideal to quickly look for regression by having some check that nothing broke.

## async/await and Promise

JavaScript in a browser or Node.js is single-threaded: it means that the code is executed line after line, in a serial way. However, it can defer things outside the event loop such as disk read and write, network request, database access, … One way to manage the asynchronous nature of those is to use callback functions. Once we have progress, or completion, a function will be called back.

Callbacks can be confusing, and cause what is called “callback hell” when you need to have a callback into a callback into callback. That’s why we have the Promise object. Promise is used to give the status of an asynchronous call, and its result.

A Promise has three states: pending, fulfilled, and rejected.

- Pending is the default state.
    
- Fulfilled means it is done; it can also hold the result value.
    
- Rejected is the error state; it can hold the error reason.
    

You can use .then() to execute a function when a Promise resolves, but then we’ll be back to callback hell as we nest calls within each other. A great syntax to improve that is await:

```
await page.goto("https://www.example.com");
```

On the other side, to notify that a function is asynchronous and returns a Promise, we can use the keyword async:
```
test('get started link', async ({ page }) => {

});
```

### Common Pitfalls

The most common mistake I see is to don’t wait for asynchronous code when needed.

Mainly two things are asynchronous in Playwright Tests: actions and assertions. Actions like goto() or click() will happen in the browser land. It means that Playwright will send a request to the browser through CDP, Juggler, or WebKit protocol. So, just like a network request, it is asynchronous. Some assertions expect().to...() will be asynchronous too. The web-first assertions are asynchronous because they depend on the browser, and they benefit from the auto-retry mechanism.

The functions I mentioned all return a Promise. First, you can check the Playwright documentation; you also probably have a hint of the returned type in your IDE. Second, because the type is set in TypeScript, we can use ESLint to ensure there are no dangling Promises.

You can use the typescript-eslint rule no-floating-promises. I usually add eslint-plugin-playwright as well because it will catch many more things.

Another common mistake is to wait for synchronous code when it is not needed.

```
const banner = await page.locator('#promotional-banner')
```

This function doesn’t return a Promise, and your IDE will probably emit a warning. Note that adding extra await will not have impact, but it is still a bad practice since it clutters your code unnecessarily.

### Advanced Patterns with Promises

Sometimes we need to do some fancy things with Promise: wait for any of them to finish, wait for all of them to finish; with or without error. I advise you to take a look at the MDN page on Promise.[4](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#Fn4)

> _- knock knock_

> _- An async function_

> _- Who's there?_

Playwright documentation has a great example of such advanced usage: you click on a button that will open a page in a new tab.

The problem is, you are locked if you wait for the new tab before clicking. If you do it at the same time without waiting, you have a race condition. The solution is to wait for both and continue when both Promise are fulfilled.

```
// wait for popup AND click
const [newPage] = await Promise.all([
  page.waitForEvent('popup'),
  page.getByText('open the popup').click();,
]);
// Interact with the new popup normally.
await newPage.getByRole('button').click();
console.log(await newPage.title());
```

Here is another way to write it.[5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#Fn5) It is actually what Codegen will create when dealing with multiple tabs.

Delayed await
```Typescript
// Start waiting for popup before clicking. Note no await.
const popupPromise = page.waitForEvent('popup');
await page.getByText('open the popup').click();
const newPage = await popupPromise;
// Interact with the new popup normally.
await newPage.getByRole('button').click();
console.log(await newPage.title());
```

In Listing [2-14](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#PC46), we can notice

- line 2: How we call page.waitForEvent() before the click() that will trigger the event
    
- line 4: We await the popupPromise after the click, but before using the new page

## Configure Playwright Test
Playwright Test can be configured at many different levels; let’s untangle this.

### Configuration File

playwright.config.ts centralizes Playwright Test settings and project configuration. We’ll list some interesting configuration points in this part, but there are many more. I advise you to play with it while reading this part; you can’t go wrong as TypeScript will help us find typos and provides auto-completion.

Keep in mind that playwright.config.ts will affect Playwright Test, and tooling such as the UI mode or Playwright Test for VS Code as well.

#### Top-Level Options

These options are global configuration, for example, for the test runner.

There are a bunch of settings linked with parallelism and the test runner: fullyParallel, retries, workers. We will see them in detail later on; let’s say for now that the default settings are reasonable. You will need to adjust them for Continuous Integration.

reporter allows selecting one or more test reports to generate. I find the syntax for reporter really odd. You can set one reporter as a string, or reporters as an Array of … Arrays.

```
// Single reporter
reporter: 'html',
reporter: [['html']],
// Single reporter with options
reporter: [['html', { open: 'always' }]],
// Multiple reporters
reporter: [['list'], ['json', { outputFile: 'test-results.json' }]],
```

webServer is a great configuration point. It will start for you a local test server via a shell command. I recommend adding the URL of the server; it should be the same value as use.baseURL as seen in Listing [2-15](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#PC48).

```
webServer: {
  command: "npm run start",
  url: "http://127.0.0.1:3000",
  reuseExistingServer: !process.env.CI,
  timeout: 10_000,
},
use {
  baseURL: "http://127.0.0.1:3000",
}
```

If url is specified, Playwright Test will wait for it to be ready (i.e., return an HTTP code 2xx, 3xx, 400-403). This ensures two things:

- Tests will start after the script is run, without using clunky scripting that may not be cross-platform, or a third-party solution.
    
- The server is up and running. If it’s not, Playwright will stop here even before trying to run tests. I find the default timeout of 60 seconds to be excessive, so adjusting it seems fitting. reuseExistingServer allows running your dev server locally when you are developing an application, and reuse it with Playwright. It has no benefit in Continuous Integration, hence the reuseExistingServer: !process.env.CI

#### Test Use

The options under use are linked to the test environment: browser, user agent, emulation, recording…

baseURL is an important option that tells Playwright what is under test. Once it is set up, you can then use paths in your tests.
```
// Goes to baseURL
await page.goto('/');
// or to a sub path
await page.goto('/products/1664?preview=true');
```

It means that the test URL is not hard-coded in your test anymore, but programmatically configured. You can easily run your test suite against different environments’ URLs without code changes. You can also set the baseURL per project.

You can record screenshot, video, or traces for each test. I usually only need trace.

```
use: {
  trace: 'on-first-retry',
},
```

Tracing slows down execution, so Playwright’s team recommends the setting on-first-retry. With this setting, failed tests will run again, this time with tracing on. You can then retrieve the trace file and consult it with the Trace Viewer.

The use Object holds the configuration for emulation, network, locale… I personally advise adding them to projects as you usually need to emulate several different environments…

#### Projects

A project is a group of tests with the same configuration.

Projects can either be used to run all tests with different configurations, or a set of tests per project. Projects can have the settings of use and some of the top-levels. Again, don’t hesitate to experiment

```
import { defineConfig, devices } from '@playwright/test';
export default defineConfig({
  testDir: './e2e',
  projects: [
    {
      name: 'checkout',
      testDir: './e2e/chekout',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
      testIgnore: /snapshot/,
    },
    // ...
  ],
});
```

In Listing [2-16](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#PC51), the checkout tests will only run tests in the ./e2e/checkout folder, and all test files will be run with the other projects.

The most common usages for projects are

- A specific set of tests with one configuration. Like the checkout tests that we can run with npx playwright test --project=checkout
    
- Different device configurations to run tests against.
    

A device is defined as follows; you may set one or more of these settings:

- viewport: The pages’ width and height
    
- userAgent: Many systems rely on user agent to identify a device
    
- deviceScaleFactor: Linked to the Device Pixel Ratio, we’ll see more on that in the emulation chapter
    
- isMobile: Indication for the tests; it will be available as a fixture
    
- hasTouch
    
- defaultBrowserType: Can be either chromium, firefox, or webkit
    

You’ve probably noticed the usage of devices, imported from Playwright Test. They are device definition for your convenience. You can use JavaScript’s spread syntax on a device definition to use it.

```
...devices['Desktop Firefox']
```

Available devices go from desktop browser, recent iPhone to Blackberry devices (!). You can create your own set of devices to reuse.

### Using Environment Variables for More Flexibility

Maybe you’ve noticed the usage of the env variable process.env.CI in the configuration file created by Playwright. Most Continuous Integration providers will set a CI env variable to true. By using this, you can have different settings on your local machine or on your pipeline.

Because playwright.conf.ts and test files are, well, TypeScript, they are particularly flexible. To go further, you can use dotenv. It’s a Node.js module that loads environment variables from a .env file.

```
import { defineConfig, devices } from '@playwright/test';
import dotenv from 'dotenv';
dotenv.config({ path: '.env' });
export default defineConfig({
  use: {
    baseURL: process.env.FRONT_URL,
  },
  // ...
});
```

It’s really handy to switch between environments. In Listing [2-17](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#PC54), dotenv will attempt to load the .env.production file according to NODE_ENV. It will fall back to .env if needed

Using different .env files
```
import { defineConfig, devices } from '@playwright/test';
import dotenv from 'dotenv';
- dotenv.config({ path: '.env' });
+ dotenv.config({ path: [`.env.${process.env.NODE_ENV}`, '.env'] });
```

Using different .env files
```
NODE_ENV=production npx playwright test
```

### Overrides in Test Files

Sometimes you need to adjust the test settings for a specific file, or a group of tests, without changing the global Playwright Test configuration.

You can call test.use() at the top of a file or inside a describe block. For example, to force every test in a file to run with a French locale:
```
test.use({ locale: 'fr-FR' });
```

You can also override some settings of an individual assertion. The most common is changing the timeout of a single check. Here we unset the timeout with a value of 0.
```
await expect(locator).toBeVisible({ timeout: 0 });
```

### Command Line Interface

Playwright Test CLI options are perfect to temporary override settings while developing. It has a lot of useful options; run npx playwright test --help to get a comprehensive list of commands. Below are my favorite commands. Should it be a cheat sheet?

Filtering tests
```
# All
npx playwright test
# By name
npx playwright test test.spec.ts
# By tag
npx playwright test --grep=@tag
npx playwright test --grep-invert=@tag
# By project
npx playwright test --project=chromium
npx playwright test --project=chromium --project=firefox
# Dry run
npx playwright test --list
```

Execution
```
# Run tests according to their status
npx playwright test --last-failed
npx playwright test --only-changed
npx playwright test --only-changed=origin/main
# Update snapshots
npx playwright test -u
# Workers for parallelization
npx playwright test --workers=1
npx playwright test --workers=99%
```

UI mode and debugging
```
# UI mode
npx playwright test --ui
# Force the trace mode
npx playwright test --trace=on
# Undocumented and experimental CLI watch mode
PWTEST_WATCH=1 npx playwright test
```

## Write Tests Efficiently

Being efficient often means using the right tool for your needs. Let’s see how Playwright can make your life easier.

### Codegen
```
npx playwright codegen
```

### UI Mode
```
To start it up, simply run npx playwright test --ui.
```

### A Great Workflow to Write and Debug Tests

I love using Playwright Test for VS Code because of one reason: it lets you run and debug your tests but also generate their code.

Here is my workflow when writing Playwright test:
1. 1.
    
    **Generate**
    
    I usually first create my test with Record new. If the file exists, I can use Record at cursor.
    
2. 2.
    
    **Verify**
    
    Then I execute what I just generated, to verify that my configuration and latest additions to the test are working as intended. If not, I fix whatever is needed to fix.
    
3. 3.
    
    **Refactor**
    
    Clean it up, refactor it, and rerun it to verify that it still works. I recommend using Turn on Continuous Run to have a watch mode: when the test file is saved, the test will re-run.

![[Pasted image 20261214132039.png]]

Here is the cool thing: when you Record at cursor, it will use whatever state from the browser under test. So it means you can continue test generation where you left it. This means that after step 3, you can use Record at cursor to add new things to your test; this is step 1 **Generate**

![[Pasted image 20261214132105.png]]

## Summary

This chapter was quite dense. Don’t hesitate to practice and come back later with a new perspective on this part.

We covered

- **Actions** on links, forms, but also drag and drop or file upload
    
- A detailed review of **assertions**
    
- Keep in mind that **web-first assertions** verify things in the browser. This is **asynchronous**!
    
- Snapshots, visual regression testing, and the better **Aria snapshots**
    
- How and where to configure Playwright Test
    
- Tooling and my workflow to **Generate, Verify, and Refactor**
    

The next chapter is dedicated to a key notion of Playwright: Locators.

Footnotes

[1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#Fn1_source)

Jest is actually a test framework’s framework: it’s highly modulable, and expect can be used outside of Jest – [https://www.npmjs.com/package/expect](https://www.npmjs.com/package/expect).

[2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#Fn2_source)

You can use beforeAll/afterAll without describe, but I don’t advise it.

[3](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#Fn3_source)

Full list here: [https://playwright.dev/docs/test-assertions#non-retrying-assertions](https://playwright.dev/docs/test-assertions%2523non-retrying-assertions). Jest’s expect documentation is full of great examples: [https://jestjs.io/docs/expect](https://jestjs.io/docs/expect).

[4](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#Fn4_source)

[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

[5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml#Fn5_source)

Adapted from Playwright official documentation [https://playwright.dev/docs/api/class-page#page-event-popup](https://playwright.dev/docs/api/class-page%2523page-event-popup)
