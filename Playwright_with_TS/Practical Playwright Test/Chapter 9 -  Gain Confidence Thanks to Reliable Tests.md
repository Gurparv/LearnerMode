The working title for this book was _Confidence with Playwright Test_. Because my goal is that you, the reader, become confident in your usage of this tool but also that you can have confidence from your tests. Confidence that your system works, that you didn’t break anything with a new development and that you can refactor your code safely. I believe that good tests give more freedom, build trust in your code, and increase confidence in your team.

This is why automated tests should be reliable. You can’t trust them if they sometimes fail for no reason, or even worse, pass when they shouldn’t. Flaky tests are a common problem for end-to-end testing. In this chapter, we will see common Playwright Test mechanisms that help: auto-waiting and retry. We will also learn how to detect flaky tests and how to fix them for good.

## Built-In Reliability: Auto-Waiting, Retries, and Timeouts
I sometimes came across beginners who misunderstood Playwright’s capabilities. They claim that Playwright is unreliable, but forget to use `await` for asynchronous functions. Or some may say that Playwright’s auto-waiting is just a marketing claim.

While it’s incorrect to say that a test framework is inherently flaky or reliable, it can encourage good practices. Consider this part a refresher: we will review good practices and concepts for actions, assertions, and retries. We will also go deeper into the different mechanisms of Playwright Test that make for reliable tests.

### Understanding Actions Auto-Waiting

When I write a Locator that does not find an Element and use the action `click()`, it will fail after 30000 ms. So, Playwright just waited over and over? What is automatic about it?

```
await page.locator('fail').click();
```

We actually hit the timeout for a test, because actions don’t have timeout by default, i.e., actions won’t time out but the test eventually will. You can set a timeout for action either in the configuration file, as in Listing [9-1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC2), or for a single action as in Listing [9-2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC3).

```Typescript title=playwright.config.ts
import { defineConfig } from '@playwright/test';
export default defineConfig({
  use: {
    actionTimeout: 5_000,
  },
});
```

Action with timeout
```Typescript
test('fail fast', async ({ page }) => {
  await page.locator('fail').click({ timeout: 5_000 });
});
```

Some may be puzzled by why this is called auto-waiting, since it seems that Playwright Test apparently just waits. It will automatically wait for actionability. Depending on the action, the checks are different:
- `click()` will wait for the Element to be visible, enabled but also receives events.
- `fill()` will check that the Element is editable (among others).

It is called **auto**-waiting because it automatically waits for the right state of Element. In the case of a Locator that never resolves, Playwright Test waits for a state on an Element that will not be there.

If we disable this auto-waiting mechanism, the test framework will click immediately. It may seem unnecessary to wait for readiness, so let’s see what happens when we use the force option. Consider Listing [9-3](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC4) where a button is in the page, but disabled, before it is ready. This can happen because we are still fetching content, or the click listener is not registered yet, which is oftentimes called hydration.

Readiness problem
```Typescript
import test, { expect } from '@playwright/test';
test('clicks blindly (force)', async ({ page }) => {
  await page.setContent(`
    <button id="btn" disabled="true">Click me</button>
    <div id="message" style="display:none">Success</div>
    <script>
      setTimeout(() => {
        document.getElementById('btn').disabled = false;
      }, 1000);
      document.getElementById('btn').addEventListener('click', () => {
        document.getElementById('message').style.display = 'block';
      });
    </script>
  `);
  await page
    .getByRole('button', { name: 'Click me' })
    .click({ force: true });
  await expect(page.getByText('Success')).toBeVisible();
});
```

If Playwright clicks immediately, the action will never be triggered. Hence the test fails. To avoid that, we can add an assertion before clicking. However, to be complete, we would need to check for visibility and more.

Use expect to check readiness
```Typescript
import test, { expect } from '@playwright/test';
test('clicks blindly (force)', async ({ page }) => {
  // ...
  await expect(
    page.getByRole('button', { name: 'Click me' })
  ).toBeEnabled();
  await page
    .getByRole('button', { name: 'Click me' })
    .click({ force: true });
  await expect(page.getByText('Success')).toBeVisible();
});
```

Clicking immediately with `force` seems to be a performance optimization, but it is not: if the auto-waiting checks pass, Playwright will perform the action immediately.

**What can fail:** If you forget to wait for an action, or don’t use auto-waiting, usually the next action or assertion will fail.

### Web-First Assertions
We’ve seen in Chapter [2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_2_Chapter.xhtml) that web-assertions are good because they are adapted for testing the DOM. I also mentioned that they are called auto-retrying assertions. Let’s see what it means in practice.

`Locator.textContent()` returns, obviously, the text content of an Element. It returns immediately. Well, almost, because Playwright needs to resolve the Locator and get the text in the browser land. It means that this method should be awaited.

If we make a non-retrying assertion, it will look like Listing [9-5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC6). Note how the `expect().toBe()` does not need to be awaited.

Non-retrying assertion
```Typescript
expect(await locator.textContent()).toBe('Hello');
```

This assertion will fail if the Element is not visible at this exact point in time. To improve that, we can retry the assertion until it is true with `poll()`

Retry non-retrying assertion
```Typescript
await expect.poll(async () => await locator.textContent()).toBe('Hello');
```

That looks like auto-retrying assertions with extra steps. You should use web-first assertions whenever possible.

Warning - Don’t forget to await your web-first assertions.
**What can fail:** Assertions fail randomly.

### Fine-Tune Your Timeouts

You can set timeouts individually with the options of actions, assertions, tests… and also set these timeouts in the Playwright configuration file.

Every timeouts with their default values
```Typescript title=playwright.config.ts
import { defineConfig } from '@playwright/test';
export default defineConfig({
  timeout: 30_000,
  globalTimeout: 0,
  expect: {
    timeout: 5_000,
  },
  use: {
    actionTimeout: 0,
    navigationTimeout: 0,
  },
});
```

There are many fine-grained settings. This can feel overwhelming, but as usual, Playwright Test has reasonable defaults and gives you the possibility to adjust the settings.

My advice is to keep Playwright’s defaults as they are rather low but reasonable. Then if a test needs more time, use `test.slow()` and tag it as `@slow`. Only if many of your tests are slow and you have already optimized them, you may consider changing the test timeout in the configuration file.

You can also set some individuals’ expect timeout to 0 (no timeout), so Playwright will wait until hitting the test timeout. The error message will not be as clear, so this should be an exception.

Listing [9-8](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC9) demonstrates all these syntaxes in action.

A slow test with custom exception timeout
```Typescript title=example.test.ts
import { test, expect } from '@playwright/test';
test('extended timeouts', { tag: '@slow' }, async ({ page }) => {
  // Hello world appears after a long delay
  // ...
  test.slow();
  const locator = page.getByRole('heading');
  await expect(locator).toHaveText('Hello world', { timeout: 0 });
});
```

**What can fail:** Test fails with a test timeout (30000 ms), at different steps of the test.

### Test Retry
In addition to auto-retrying assertions (such as toBeVisible) and retrying blocks (with toPass), there is a third level of test retry.

Playwright can retry a test when it fails: the framework will retry until the test passes, for a maximum number of attempts. This is very useful when a test is failing intermittently. Thanks to retry, a single unstable test will not throw away a whole Continuous Integration pipeline.

As usual, there is a setting for test retry in the Playwright configuration file as well as a CLI flag. Note how the settings created by npm init playwright set different values in CI in Listing [9-9](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC10).

```Typescript title=playwright.config.ts
export default defineConfig({
  /* Retry on CI only */
  retries: process.env.CI ? 2 : 0,
  // ...
});
```

In Chapter [5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml), we’ve seen that the different parallelism options influence how tests are retried.
- parallel or fullyParallel: If a test fails, it will be retried independently.
- default: If a test fails, it will be retried independently.
- serial: Playwright will re-run the whole block, being a describe or a file.

When a test fails at first and eventually passes after one or more retries, Playwright Test will mark such a test as flaky. This is visible in the HTML report as in Figure [9-1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#Fig1). Even more than a resilient CI, to me the benefit of test retry is to detect such unstable tests.

![[Pasted image 20261213135645.png]]

**What can fail:** Congratulations! Playwright Test detected a test as flaky.

## Flakiness
Some tests are said to be “flaky.” They are tests that are non-deterministic: not only are they fragile, but they act unexpectedly. It’s like flaky tests are plotting against you. They may pass, or fail, in unexpected ways.

You may find different root causes such as a poorly written test, network conditions, test environment, or race conditions. It is difficult to untangle most of the time. Not only do these tests fail in a seemingly random way, but they also pass by chance. It works by accident.

Because failure is not 100% correlated with your tested application not working as intended, you just can’t trust flaky tests. It’s very problematic because the very purpose of tests is to give you more confidence in the current state of your web application. Having flaky tests will make developers suspicious of test results and may create alert fatigue. Because of the signal vs. noise ratio, nobody will pay attention to failed test results anymore. Then when the web app is really broken, nobody will notice.

In this part, we will see what causes flakiness, how to find flaky tests, how to avoid them, and finally how to **fix them for good**.

### How to Detect Flaky Tests

Two things will help us find flaky tests: statistics and making the odds more favorable. More runs increase the chances of finding faulty cases. We can also artificially make the conditions worse for the tests, to make them randomly fail more often. But first, we should be able to find flaky tests in our daily workflows.

#### Find Flaky Tests Daily in CI

Your first line of defense should consist in a simple practice: pay attention to your CI tests results. Observe regularly your tests results and look for flaky tests. We saw earlier that test retries will help by not failing a whole test suite every time Playwright stumbles on an unstable test. Moreover, Playwright Test will mark these tests as “flaky.”

Treat flaky tests as technical debt, i.e., it is not blocking right now but it will slow you down in the future. If you don’t fix flaky tests, they will make your test suite slower, will add noise in the logs and reports, and make introducing new tests and features more difficult. If you let them, flaky tests will follow Murphy’s law and fail at the worst possible moment, when you need to release a new version or apply a hotfix. Some teams have a zero-bug policy; it means that as soon as a bug appears they try to fix it. It’s demanding but in the case of flaky tests, it’s a good idea to not delay the correction of the tests and sometimes the application under test.

#### Test Burn-In

You just wrote a great end-to-end test, but how do you ensure that it is always reliable? It is important to build confidence in our tests by only adding trusted ones to the Continuous Integration. We will simply use statistics and run tests many times to find seemingly random failures.

Murat Ozcan calls this process test burn-in. I quite like this name because, like fixtures, it comes from real-life testing practice. In electronics, burn-in testing consists of running the components for a given time to detect any flaw early on. The component under test can also be subject to higher temperature, voltage, and many power-on cycles.

This is exactly what we will do to ensure that our test is reliable: make it battle-tested by running it a hundred times with the command line option `--repeat-each`. On top of that, I suggest deactivating retries. Indeed, here we already use repetition to detect flaky tests and the failed attempt will appear as a failure which is clearer in our context.

repeat each
```
npx playwright test --retries=0 --repeat-each=100
```

Great, but we may encounter another problem as we run all of our suites a hundred times. Playwright is fast but running a whole test suite a hundred times may lead to thousands or dozens of thousands of runs! That can take a tremendous amount of time.

The first approach is to test only what is needed, i.e., new tests, tests that changed, or tests affected by fixtures changes. This is exactly what `--only-changed` does. As seen in Chapter [5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml), this option can run tests that changed compared to a Git ref. Here we can use it to detect changes against the remote main branch.

Repeat each changed tests
```
npx playwright test --only-changed=origin/main --retries=0 --repeat-each=100
```

Test burn-in is also a nice use case for testing services at scale. Microsoft Playwright Testing and Endform are designed to run hundreds of tests, if not thousands, in a few minutes. See Chapter [5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml) for more details.

Finally, let’s put this command in an npm script, as it is rather long and complex.
```Json title=package.json
{
  "scripts": {
    "lint": "eslint .",
    "test": "playwright test",
    "test:burn-in": "playwright test --only-changed=origin/main --retries=0 --repeat-each=100"
  },
  // ...
}
```

When you run your new tests a hundred times, you have pretty good confidence that it will work without issues later on. If you already have end-to-end tests and never practiced test burn-in, now is a good time to try it on your test suite and go grab a coffee.

#### Chaos

Playwright makes reliable tests easy to write, so sometimes we need to create artificially bad conditions for the test faults to emerge. This is the same as Netflix’s chaos engineering: making things bad on purpose to test resilience.

One popular solution is to clog your machine by starting many parallel workers. Ideally, it should be enough to make your CPU hurt. There is a great command for that: `--workers`. You can pass a number of workers but also a percentage of your logical CPU cores. The trick is to set it **higher than 100%**.

Real numbers from my personal machine
```
$ npx playwright test --workers=150%
Running 45 tests using 42 workers
```

We can also emulate a slow CPU. In fact, Chapter [8](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml) describes how we can use Chrome DevTools Protocol to ask the browser to apply CPU throttling. Let’s throw in a slower network as well. We achieved that in Chapter [8](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml) with `page.route()`. Finally, we’ll make this as a fixture that will be great not only to detect flaky tests but also to investigate and fix them.

Fixture to detect flaky tests
```Typescript 
import { setTimeout } from 'node:timers/promises';
import { test as base, Page } from '@playwright/test';
export type MyFixtures = {
  chaos: () => Promise<void>;
};
export const test = base.extend<MyFixtures>({
  chaos: async ({ browserName, page }, use) => {
    await use(async () => {
      // 1
      if (browserName !== 'chromium') {
        test.skip();
      }
      // 2 CPU throttling
      const client = await page.context().newCDPSession(page);
      await client.send('Emulation.setCPUThrottlingRate', { rate: 4 });
      // 3 Slow XHR
      await page.route('**', async (route) => {
        if (route.request().resourceType() === 'xhr') {
          await setTimeout(1_000);
        }
        await route.continue();
      });
    });
  },
});
export { expect } from '@playwright/test';
```

Let’s break down Listing [9-14](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC15):
- Line 11: Because we use CDP, this fixture is only for Chromium.
- Line 16: We tell the browser to apply a slowdown of 4. It means the browser will be 4 times slower than your machine. This may still be very good compared to a low-end smartphone, so don’t hesitate to adjust this value.
- Line 20: We apply a wait to every XHR request. In my experience, slowing down API calls (usually XHR or fetch) yields better results than slowing down every network request. We could also add a random delay to introduce more chaos.

The fixture exposes a function but we could override `page` or add an option. I just find that a function that you must call is more explicit.

#### Case Study: TODO App

While preparing the example for route to slow down network, for Chapter [8](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml), I actually ran into an issue. While the slowdown is fine, the test of Listing [8-13](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#PC22) does not always succeed.
This sample uses a simple TODO application with a client and backend. The test is as follows:
1.	Add an item in the TODO list.
2.	Reload the page.
3.	Assert that the item is retrieved from the backend.

Without network delay, it would often fail in headed mode but not so much in headless. With our chaos fixture, it fails consistently at the assertion line 16 of Listing [9-15](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC16).

Can you guess why?

Flaky TODO
```Typescript
import { test, expect } from './fixtures';
test('flaky TODO', async ({ page, chaos }) => {
  await chaos();
  const backendURL = getBackendURL();
  await page.goto(`/`);
  const inputLocator = page.getByRole('textbox', {
    name: 'What needs to be done?',
  });
  await inputLocator.fill('tomatoes');
  await inputLocator.press('Enter');
  await page.reload();
  await expect(page.getByText('tomatoes')).toBeVisible();
});
```

 Adding a new item will trigger an HTTP POST request for the backend to create a new entry. But then, we reload the page right after submitting the item. Let’s take a look at what happened in the browser.

![[Pasted image 20261213140342.png]]

We reloaded the page before the POST had a chance to go through. If the POST request takes more than a few dozen milliseconds, the test fails.

### Strategies to Fix Flaky Tests

Now that we have the means to detect flaky tests, we have to fix them. Whether we found flaky tests early with burn-in or noticed them later in Continuous Integration, if we can’t fix them right away, we will have to mark them and put them in quarantine. In this part, we will also see how to fix flaky tests, for good.

#### Enforce Good Practices

The best way to avoid simple mistakes is to make them impossible, or difficult. Poka-yoke is a Japanese term for error prevention mechanism that made it in industry, design, and process. It’s in the microwave that stops when you open the door, or the computer ports with different shapes.

The first way to avoid simple mistakes early is to use TypeScript. Using it rather than just JavaScript will help you catch issues when you write tests, thanks to type safety. Remember, you can write your Playwright tests in TypeScript even if the application under test doesn’t use it. The app can be written with anything like JavaScript or even Blazor.

My favorite way to avoid simple mistakes is using a linter, also known as a static code analyzer. ESLint is probably the most popular; I personally use it both in CI and with the VS Code ESLint extension. It allows for a short feedback loop, as errors and warnings are visible right in the editor as seen in Figure [9-3](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#Fig3). Not only will you avoid mistakes as you write tests, but you will be able to analyze a test at a glance and oftentimes fix issues quickly.

![[Pasted image 20261213140420.png]]

The following are ESLint rules that I find useful. They are from typescript-eslint and ESLint Plugin Playwright.

`playwright/missing-playwright-await` is great to catch missing `await`. Indeed, to benefit from auto-waiting and auto-retrying assertions, we have to wait for them!

`@typescript-eslint/no-floating-promises` is more generic and not specific to Playwright; it will catch some edge cases that the previous rule doesn’t.

![[Pasted image 20261213140546.png]]

`playwright/no-useless-await` will look for `await` that are not necessary, such as with generic assertions. It’s a nice addition because useless `await` harm the code readability and may confuse readers.

![[Pasted image 20261213140629.png]]

`playwright/prefer-web-first-assertions` will look for assertions that could be changed in favor of web-first assertions. As seen earlier in this chapter, these auto-retrying assertions make more reliable tests.

![[Pasted image 20261213140659.png]]

Warning- Many of these rules need to configure TypeScript in order to work. A basic configuration can be done in only two steps: install TypeScript as a dev dependency, and init a simple `tsconfig.json` file.
```
npm install --save-dev typescript
```
```
npx tsc --init
```

These rules are auto fixable. It means that you can fix all of them safely with a single command.

```
npm run lint -- --fix
```

Using TypeScript and ESLint not only helps you follow good practices but will also catch potential issues, automatically. This allows you to focus on better, more interesting, problems.

Unfortunately, none of this helps for our TODO App. Time to put this test aside.

#### Quarantine

If we can’t fix flaky tests right away, we are exposed to the risk of seeing them pile up. When this happens, the value of the whole test suite can decrease as you can’t trust tests anymore.

Playwright already marks flaky tests in reports, but it’s not quite enough. To avoid noise and avoid contaminating the healthy tests, we will use tags to put these tests in quarantine.

Tag and annotation

```Typescript
test(
  'flaky test',
  {
    tag: '@flaky',
    annotation: {
      type: 'issue',
      description: https://github.com/acme/app/issues/42',
    },
  },
  async () => {
    // ...
  },
);

```

Thanks to tags not only we can clearly identify unstable tests, but we can also exclude them from the CI. With grepInvert, in CLI or projects as in Listing [9-20](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC22) and Listing [9-20a](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC23), you can make different runs for the healthy tests and the unstable ones.

Grep invert as CLI option
```
npx playwright test --grep-invert @flaky
```

. Grep invert in playwright.config.ts
```Typescript title=playwright.config.ts
import { defineConfig, devices } from "@playwright/test";
export default defineConfig({
  testDir: "./e2e",
  projects: [
    {
      // ...
      grepInvert: /@flaky/,
    },
  ],
});
```

Putting tests in quarantine doesn’t mean that you shouldn’t run them but rather have a differentiated pipeline or reporting. In this way, you can focus on what is important.

Isolate helps, but you still have to fix it. It’s probably a good idea to file a bug and add its reference as a test annotation, as in Listing [9-19](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC21). Then, depending on your team working style you may want to fix this flaky test at a dedicated time, or right when they appear, or if a maximum is reached. Anyhow, flaky tests must be fixed.

#### Fix Flaky Tests for Good

We usually don’t need to wait for an Element to be ready or to change, as action’s auto-waiting is an implicit check. However, there are some cases where we need to perform an explicit check. It can happen when we navigate to a new page with `page.goto()` or if we make an interaction that won’t use auto-waiting, e.g., moving the mouse, scrolling, using the keyboard.

To explicitly wait for a Locator, `waitFor()` is fine. But I think that using an assertion is better because it shows that we want to perform a check, before going on with the rest of the test. Also, a failing assertion is clear and easy to debug.

![[Pasted image 20261213141040.png]]

Sometimes, auto-waiting fails. All checks for an action pass but nothing happens. This may be caused by an hydration issue. For example, a button is in the DOM, is available, and clickable but actually the application is not quite ready yet to process the click action. It may not be obvious, but usually our `chaos` fixture will find such case.

This can happen in frameworks that use hydration, partial rehydration, Incremental Static Regeneration… or more simply in any case where HTML is built and made available before interactions (e.g., JavaScript is still loading). Such hydration issues must be fixed in the application:

- Display a button; set it as disabled until it is ready.
- Show a loading wheel while submitting data to the backend.
- Display placeholders

It is not always possible to fix the application under test. `expect.poll()` adds retrying to a generic assertion. `expect.toPass()` can be seen as a variant that allows retrying blocks of code. It is very useful in these tricky hydration situations: we will retry an action and make an assertion until it passes.

toPass()
```Typescript title=example.test.ts
await expect(async () => {
    await page.getByRole('button', { name: 'Click me' }).click();
    await expect(page.getByText('Success')).toBeVisible();
  }).toPass();
```

Another form of race condition appears when running different tests in parallel and is due to lack of test isolation. I encouraged you to use parallelization at different levels: sharding in CI, files parallelization on local machine, test parallelization with `fullyParallel`, massive parallelization with hundreds of tests thanks to Microsoft Playwright Testing or Endform. But having fully isolated stable parallel test is not so easy.

Tests should be isolated, i.e., they should not have side effects. It is easy with unit tests, where you don’t change the state of the application, but it’s more difficult with end-to-end tests. For example, you might add new items, change user settings, delete a record.

There are usually two strategies to perform test isolation:
- Make a new state from scratch. For example, reset the database at the beginning of a test suite run. Unfortunately, it is too costly to make before every single test.
- Cleanup. The most common. We set up and tear down with `beforeEach, afterEach`, or fixture. But cleanup alone doesn’t prevent collisions. Moreover, in case of a test failure, it’s likely that cleanup also fails and infects other tests by leaving a bad state.

To have better test isolation, you can use scoped data, i.e., create a new user if needed, and make your changes in this new context. Also, you can leverage mocks when applicable.

Start with limited parallelism to avoid issues. It is probable that your CI is not using parallelism yet anyway. Having one worker on one CI agent is a common setup, and is often good enough. Ramp up parallelism gradually; use it first on your local machine to benefit from multicore CPU. Then try introducing sharding in CI. A great advantage of Microsoft Playwright Testing or Endform is that you can use them locally before scaling up in Continuous Integration.

Finally, there is one technique that fixes a flaky test for good: delete it. That seems radical, but if you cannot figure it out after adding explicit wait, careful setup, and debugging with traces, then just delete it. Delete it and then rewrite the test from scratch. Sometimes it’s better to restart rather than trying to patch up an existing fragile code.

By that time, you probably have a good idea of what you want to verify with this test and maybe you have better knowledge of Playwright, and the application under test, than when the test was written. An alternative might be to resort to manual testing: maybe the functionality is not clear or needs a complicated setup that may benefit from some rework before automating the corresponding tests. Manual testing is sometimes a good opportunity to fine-tune a test before automating it.

#### Case Study Solution

We’ve identified earlier that our TODO App test was faulty because we reloaded the page right after creating a new entry. This effectively aborts the POST request to the backend if it is still in progress. Unfortunately, we can’t wait for the new item in the list: it’s added regardless of the POST request. Worse, the new item will be shown in the list even if the network is cut.

The best solution is to fix the TODO application so that it reflects the real state of the application. For example, it can add the item to the list only once the backend request is done, or it could show some kind of sync status.

To fix the test without changing the app, we will need to wait for another event. Since we know that a POST will happen, we can use `waitForResponse()` to wait for it.

Flaky TODO, fixed
```Typescript title=example.test.ts
import { test, expect } from './fixtures';
test('flaky TODO fixed', async ({ page, chaos }) => {
  await chaos();
  const backendURL = getBackendURL();
  await page.goto(`/`);
  const inputLocator = page.getByRole('textbox', {
    name: 'What needs to be done?',
  });
  await inputLocator.fill('tomatoes');
  // 1 no await
  const responsePromise = page.waitForResponse(
    (response) =>
      response.url() === backendURL &&
      response.request().method() === 'POST',
  );
  await inputLocator.press('Enter');
  // 2 wait for POST
  await responsePromise;
  await page.reload();
  await expect(page.getByText('tomatoes')).toBeVisible();
});
```

Notice how we create the response Promise before adding the TODO item (1 in Listing [9-23](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_9_Chapter.xhtml#PC26)), but wait for the Promise after (2). In this way, we start listening to changes before acting on the application.

Another way to write this is to use `Promise.all()` to wait for every Promise to complete. Some find it much more readable because there’s no additional variable.

Flaky TODO, fixed with Promise.all()
```Typescript title=example.test.ts
import { test, expect } from './fixtures';
test('flaky TODO fixed', async ({ page, chaos }) => {
  await chaos();
  const backendURL = getBackendURL();
  await page.goto(`/`);
  const inputLocator = page.getByRole('textbox', {
    name: 'What needs to be done?',
  });
  await inputLocator.fill('tomatoes');
  await Promise.all([
    inputLocator.press('Enter'),
    page.waitForResponse(
      (response) =>
        response.url() === backendURL &&
        response.request().method() === 'POST'
    ),
  ]);
  await page.reload();
  await expect(page.getByText('tomatoes')).toBeVisible();
});
```

This is far from ideal because it relies on implementation details (the way the app saves an item). The TODO App has an underlying issue that should ultimately be solved.

## Summary

I believe we write tests for the sole objective of gaining confidence in what we create. However, this only works if our tests themselves are reliable in all circumstances. That is why fixing flaky tests is not only useful but crucial.

In this part, we’ve seen
- An in-depth explanation of the various auto-waiting and retry mechanisms of Playwright Test
- A definition of flakiness
- Different ways to detect uncertainty like test burn-in or chaos engineering
- How to fix flaky tests for good

Up until now, we focused on using Playwright for end-to-end testing. But what else can we do with Playwright? We will explore automation, monitoring, and more types of testing in the next chapter.
