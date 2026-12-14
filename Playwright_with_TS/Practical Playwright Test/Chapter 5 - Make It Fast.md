The first four chapters of this book covered the basics of end-to-end testing with Playwright Test. At this point, you have everything in your hands to write and maintain high-quality tests with Playwright. Now to have more value, Test should run quickly in your Continuous Integration.

Playwright Test has a reputation for being fast. It’s not only a reputation as benchmarks[1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml#Fn1) shown that it is in fact faster in most situations, even for large test suites. Without parallelization, that is. It means two things: it is good enough as it is, and it can be even faster with some optimization.

I try to follow two principles about Continuous Integration:

- Ten-minute build
- No premature optimizations

The Ten-minute build is a practice from eXtreme Programming. It states that the entire automatic build and tests of a system should not take longer than ten minutes. You will likely switch to another task if it’s longer, or worse, you will forget that you added code to integrate. This is rather short for end-to-end testing, so don’t take it as a hard limit, but more as the ideal to keep in mind. If it’s longer than ten minutes, it means that it’s time to optimize things.

Previously, we’ve seen how to set up Playwright Test and how to write tests efficiently. That’s the easy part: make it work.

Only once you have working tests can you refactor your code and improve your tests as you unveil the intrinsic complexity of your application. It means that only once you’ve written some tests will you know what can be improved and you can ask yourself questions such as: Do I need custom fixtures? Should we use POM? How many tests do we really need? It takes some practice and knowledge to make your tests maintainable and to follow the best practices. In other words: make it right.

As the last step, we will see in this chapter how to lower the execution time of your tests. Faster tests mean that we can keep them in Continuous Integration, and easily improve the Developer eXperience by providing a short feedback loop. Make it fast, on CI and locally.

## Parallelism
One way to have faster tests is to run them in parallel, by adding more workers on the same machine. Workers are the Operating System processes that are running the tests. The workers are created by Playwright Test according to its settings. Each worker starts a browser, so you can see it as a 1 worker = 1 browser instance.

This chapter encourages you to run your tests in parallel for faster results. Either with multiple workers on one machine, several machines, or cloud-based solutions. However, there is a downside to it: parallel tests can be less reliable. For example, two parallel tests running against a shared database can conflict. The best approach is to build your test suite with parallel execution from the beginning. You will thank yourself later.

###  How Many Workers Should You Use?

By default, Playwright Test will use up to 50% of your CPU logical cores. You can limit the number of workers via the command line.
```
npx playwright test --workers=1
```

Or in the configuration file as seen in Listing [5-1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml#PC2). In this case, the value undefined means the default setting.
```Typescript title=playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({

  // Limit the number of workers on CI, use default locally

  workers: process.env.CI ? 1: undefined,

});
```

Instead of a number of workers, you can set a percentage of your CPU logical cores. This can be handy when you don’t know the exact configuration of the machine that runs the tests.
```
npx playwright test --workers=50%
```

`
Depending on the machine you are running tests on and your test suite, the optimal configuration can be different. You should experiment to find the sweet spot that works.

OK, but how many workers, really?

Ivan Tanev gave the answer years ago in a blog post about Jest.[2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml#Fn2) It consists of making benchmarks with **hyperfine**, a simple open source project that compares the execution time in the command line. You can parameterize runs with either a number that iterates (like a for loop) or a list of values. Just run the command and go grab a coffee and wait for the benchmark to complete.

```
hyperfine --parameter-scan w 1 10 --runs 1 'npx playwright test --workers={w}'
```

Here is a sample result:


```
$ hyperfine --parameter-list w 1,25%,50%,75%,99% --runs 1 'npx playwright test --repeat-each=5 --workers={w}'
Benchmark 1: npx playwright test --repeat-each=5 --workers=1
  Time (abs ≡):        219.712 s
Benchmark 2: npx playwright test --repeat-each=5 --workers=25%
  Time (abs ≡):        42.182 s
Benchmark 3: npx playwright test --repeat-each=5 --workers=50%
  Time (abs ≡):        31.495 s
Benchmark 4: npx playwright test --repeat-each=5 --workers=75%
  Time (abs ≡):        27.927 s
Benchmark 5: npx playwright test --repeat-each=5 --workers=99%
  Time (abs ≡):        27.391 s
Summary
  npx playwright test --repeat-each=5 --workers=99% ran
    1.02 times faster than npx playwright test --repeat-each=5 --workers=75%
    1.15 times faster than npx playwright test --repeat-each=5 --workers=50%
    1.54 times faster than npx playwright test --repeat-each=5 --workers=25%
    8.02 times faster than npx playwright test --repeat-each=5 --workers=1
```

99% ran the fastest, but 75% is very close. We can also see that the default setting of 50% is very reasonable.

It’s very instructive to figure out what gives much better performance, and where there are only marginal improvements. Test it for yourself and keep in mind that there are more parameters than raw calculation power: more workers mean more CPU usage, but also concurrent access to memory, storage, and network resources.

# Your Machine vs. a CI Agent

You can fire dozens of workers on your local machine without problem. Continuous Integration agents, also called runners, are often a magnitude less powerful than a developer’s computer.

CI runners are (virtual) machines that are used to perform automated tasks. They are usually small to remain cost-effective, and they don’t have the same requirements as a personal computer – no UI, short-lived tasks, usually not too demanding tasks, non-critical.

Playwright team does not give clear system requirements in terms of CPU and memory usage, mainly because they vary greatly depending on the web application under test. From my experience, the minimal requirements should be close to the following:

- 2 CPU cores, to run the test runner and the browser
- 1 extra CPU core if you run your front-end application alongside the tests. For example, with the webServer setting
- 2GB of memory

The thing is, browsers are heavy applications that need more power than typical CI agent tasks. If you don’t control your CI settings yourself, go talk to your team’s or company’s people that are in charge of your Continuous Integration infrastructure.

![[Pasted image 20261211165457.png]]

The standard GitHub Linux runner has 4 CPUs and 16GB of RAM. If you run your tests and your app, you’ll need 2+1 CPU cores. You can probably add a worker safely.

```
npx playwright test --workers=2
```

This example is trivial, but for other cases you can also use hyperfine to benchmark your settings against your CI agent to find the optimal setting.

## Understand the Different Parallelism Options

As long as you have more than one worker, Playwright Test will run test files in parallel. There are no guarantees in which order the test files will run. We’ll see later on that you can set dependencies between projects, but it’s good practice that the tests remain independent.

Playwright documentation states that the tests inside a file are run in order. What does it mean, and what are the alternatives? Let’s detail the three possible settings: `parallel, default, and serial.`

### parallel
With this option, each test runs in parallel, without particular order. If a test fails, it will be retried independently. This is the most preferable situation, but it means that the tests should not have any relation whatsoever. Also, it means that a test cannot have side effects.

```Typescript title=playwright.config.ts
import test from '@playwright/test';
test.describe.configure({ mode: 'parallel' });
test('runs in parallel 1', async ({ page }) => {});
test('runs in parallel 2', async ({ page }) => {});
```

Also note that you can use `test.describe.configure()` whether you are using a `describe` block or not.

### default
The tests run in order inside a file, one after another. If a test fails and is retried, it will be re-run independently.
```Typescript title=example.test.ts
import test from '@playwright/test';
test.describe.configure({ mode: 'default' });
test('runs first', async ({ page }) => {});
test('runs second', async ({ page }) => {});
```

### serial
The tests are not only running one after another, but they are dependent on each other. It means that if a test fails, the following ones will be skipped. If there is a retry, Playwright will re-run the whole block, being a `describe` or a file.
```Typescript title=example.test.ts
import test from '@playwright/test';
test.describe.configure({ mode: 'serial' });
test('runs first', async ({ page }) => {});
test('runs second', async ({ page }) => {});
```

Warning
Using serial is a bad practice as it shows that your tests are not isolated. You should try to have smaller, focused tests. For something like a customer journey, use steps to separate the different phases of your test.

### fullyParallel
This global setting (top-level or per project) is like setting `parallel` on every test file. It’s great because it sets the bar higher by encouraging you to have parallelism and test isolation by default.
```Typescript title=playwright.config.ts
import { defineConfig } from '@playwright/test';
export default defineConfig({
  fullyParallel: false,
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
      fullyParallel: true,
    },
    // ...
});
```

This is not always easy to achieve. Let’s say that you’ve opted in for fully parallel tests, but there is this one test that keeps breaking. In this case, you can opt out easily test by test, or per describe block.

```Typescript title=example.test.ts
test.describe('A, runs in parallel with B', () => {
  test('A1 runs in parallel with A2 and B', async ({ page }) => {});
  test('A2 runs in parallel with A1 and B', async ({ page }) => {});
});
test.describe('B, runs in parallel with A and its tests', () => {
  test.describe.configure({ mode: 'default' });
  test('in order B1', async ({ page }) => {});
  test('in order B2', async ({ page }) => {});
});
```

B2 will run after B1 in this example, but the rest of the file will run in parallel as it is the configuration file setting. I encourage you to always keep `fullyParallel` in `playwright.config.ts`, and keep in mind that you always have this escape hatch when you need it.

# Sharding
We’ve seen scaling: multiplying the number of workers on a given machine. Sharding allows you to split the tests over several machines. Because Playwright’s startup time is really short, splitting a test suite into three parts virtually means running the tests three times faster. This is well adapted to CI that often has many small runners available. Just keep in mind that each shard may need some preparation job: build and run the application, spinning up a database, etc.

![[Pasted image 20261211170326.png]]

The usage is simple: just tell Playwright which tests to run.
```
# Run the first third
npx playwright test --shard=1/3
```
By sending different test batches to different runners, we effectively split the tests between different machines.

For best efficiency, you should pay attention to the way your tests are organized. Because Playwright Test has no built-in centralized orchestration, it can’t tell what the execution times are and how to split the tests efficiently. So, the tests should be of approximately the same size in order to “balance” the shards. The easiest way for that is to activate `fullyParallel` tests. It will allow Playwright Test to dispatch individual tests, instead of files.

If you don’t have `fullyParallel` activated, Playwright Test will dispatch test files that have a much bigger granularity. In extreme cases, a shard will be bloated by long-running test suites in big files, while others have much less things to do.

## Set It Up with GitHub
Remember Nektos `act`? We will use it again to write and try out our GitHub pipeline locally.
For sharding, we need to make two changes:
- Applying a `matrix` strategy. This will create variations of our test job based on two variables.
- Use the `shardIndex` and `shardTotal` to build the shard parameter to pass to the test script.

This will create two jobs, one running with shard `1/2` and another with `2/2`.

```Yaml title=playwright.yml
name: Playwright Tests
on:
  push
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: mcr.microsoft.com/playwright:v1.51.1-noble
    strategy:
      matrix:
        shardIndex: [1, 2]
        shardTotal: [2]
    steps:
    - uses: actions/checkout@v4
    - name: Install dependencies
      run: npm ci
    - name: Run Playwright tests
      run: npm run test:e2e -- --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}
```

You could also use the GitHub context variable `strategy.job-index` and `strategy.job-total`, but unfortunately they are not available in `act`.

It’s even easier with GitLab CI with the use of `parallel`. The general pattern is the same. Parameterize jobs to define the different shards, then use the context variable or our parameter to build the Playwright Test command.

```Yaml title=.gitlab-ci.yml
tests:
  stage: test
  image: mcr.microsoft.com/playwright:v1.25.0-focal
  parallel: 7
  script:
    - npx playwright test --shard=$CI_NODE_INDEX/$CI_NODE_TOTAL
```

### Reconstruct Reports
Because reports are typically written on the file system, we need to collect the data from the different runners and merge them. When using one of the built-in reporters, we should create a `blob` report first, then use a tool to merge and create our final report.

To create the blob report, we can either pass an option in the command line `npm run test:e2e -- --reporter=blob` or set it conditionally in the Playwright Test configuration file.

```Typescript title=playwright.config.ts
export default defineConfig({
  reporter: process.env.CI ? 'blob' : 'html',
  // ...
});
```

We add an upload artifact step; this shares the files under `blob-report` folder to the next job. Note that the artifact should have a unique name, either based on the matrix parameters or the context. Here too we could use `strategy.job-index`.
```Yaml title=playwright.yml
name: Playwright Tests
on:
  push
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: mcr.microsoft.com/playwright:v1.52.0-noble
    strategy:
      matrix:
        shardIndex: [1, 2]
        shardTotal: [2]
    steps:
    - uses: actions/checkout@v4
    - name: Install dependencies
      run: npm ci
    - name: Run Playwright tests
      run: npm run test:e2e -- --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}
    - uses: actions/upload-artifact@v4
      with:
        name: blob-report-${{ matrix.shardIndex }}
        path: blob-report
```

This new `merge-report` job depends on the previous one with the `need` keyword. So once our tests ran, we first download the artifacts in the `all-blob-reports` folder. Then we use the `npx playwright merge-reports`script before uploading our final HTML report as an artifact.

```Yaml title=playwright.yml
merge-reports:
  runs-on: ubuntu-latest
  needs: test
  container:
    image: mcr.microsoft.com/playwright:v1.52.0-noble
  steps:
  - name: Download blob reports from GitHub Actions Artifacts
    uses: actions/download-artifact@v4
    with:
      path: all-blob-reports
      pattern: blob-report-*
      merge-multiple: true
  - name: Merge into HTML report dependencies
    run: npx playwright merge-reports --reporter html ./all-blob-reports
  - name: Upload HTML report
    uses: actions/upload-artifact@v4
    with:
      name: html-report
      path: playwright-report
```

To run this with `act`, we’ll need to set up a path to save the artifacts files. It should be a temporary folder. At the end of the pipeline, we can retrieve and show the final HTML report!
```
# Run the pipeline
act --artifact-server-path=/tmp/artifacts
# The go to the artifacts folder
cd /tmp/artifacts/1/html-report
unzip html-report.zip
npx playwright show-report .
```

## Third-Party Reporters

The general idea remains the same regardless of the report used:
- Generate report on each shard and upload all of them as artifact.
- Run a merge job that will use a Command Line Interface tool.

When using a third-party reporter, you should refer to their documentation for the exact details on how to generate the reports and how to merge them. You can sometimes use blob reporter as an intermediate format. On the contrary, Monocart reporter doesn’t need a specific format for the intermediate shard report (and doesn’t support blob reports). But then, they provide a CLI tool to merge the reports via a `npx` command.

Again, using `act` or a similar way to run pipeline locally will save you precious time when writing a Continuous Integration pipeline.

## ## Save Time and Money in CI

Adjusting parallelism and using sharding is only one part of the solution: you should also ensure that your testing practices and your settings are not slowing you down.
#### Optimize Your Application and Environment
Before using Playwright’s features to get faster tests, let’s start with your web application itself. Improving the weight and performance of a web page is always a good idea. For the user experience first, but it will also benefit the tests. Indeed, because Playwright is fast, the performance bottleneck will often be your own application. Without going to the point of over-optimization, it is often easy to improve performance.

The first step is to measure your web application’s performance. A tool like Lighthouse, which is integrated in Chrome, can help to have a first overview of what obvious changes3 can be made. Having gzip compression, a good cache policy, checking if the images are adapted in size and file format probably are the first things to look for. Most JavaScript bundle tools offer some analysis option to figure out if some libs take too much space, and if tree-shaking is applied. With these few checks, you should be able to guarantee that your app performs well in terms of network usage and reactivity. We aim to apply the Pareto principle here: 20% of causes make for 80% of problems.

The other crucial thing to take into account is the connectivity between the test runner and the application you are testing, i.e., good network bandwidth and latency. It may be interesting to have your test runner in the same geographical region as the application under test. Ideally, you should have Playwright and the content you are testing on the same network.

Warning: If the application under test and Playwright are on the same network, performance and size optimizations will have less impact on test speed. But they still matter to your users.

Better, Playwright can start one or more servers locally via a command, and wait for the server to be ready before launching the tests. This is done via the `webServer` option in the configuration file. Another alternative is to have a sidecar container, or a service, that runs the server for you next to Playwright Test. I personally prefer the `webServer` option as I can run it locally as well.

## ### Authentication
There is one step that takes significant time and that you probably repeat for many of your tests: authentication. If you already have a dedicated test to verify your login page, there is no need to repeat it again and again. So, we will write setup code that will run first, then we will run our tests.

Instead of doing a sign-in step in every test that needs it, we can use a setup script that will run once. We can sign in by interacting with the page, as usual. Then we save the storage state of the browser in a file: cookies, local storage, and optionally indexedDB.

You should never commit this storage snapshot file as it holds sensitive information, and anyway the token will expire eventually (it should). So don’t forget to add the `.auth` folder in your `.gitignore`!
```Typescript title="auth.setup.ts"
import { test as setup } from '@playwright/test';
const STORAGE_PATH = './.auth/user.json';
setup('signin', async ({ page, context }) => {
  await page.goto('/');
  // Login
  // ...
  // Ensure that we are signed in
  await expect(locator).isVisible();
  // Save the storage
  await context.storageState({ path: STORAGE_PATH });
});
```

We can then retrieve this storage snapshot file and apply it with `use`, either in the test file or in the Playwright configuration. We will do it once, thanks to project dependencies.

You can declare that a project depends on one or more projects. In our case, we will declare that we depend on a setup project so that it runs beforehand. If several projects depend on our setup, it will run only once.

```Typescript title=playwright.config.ts
export default defineConfig({
  // ...
  projects: [
    {
      name: 'setup',
      testMatch: /.*\.setup\.ts/,
      workers: 1,
    },
    {
      name: 'with auth',
      use: {
        // Use prepared auth state.
        storageState: './.auth/user.json',
      },
      dependencies: ['setup'],
    },
  ],
});
```

This pattern does not only apply to authentication, but really to any setup that is common to all your tests. Think populating a database with test data, starting up a Kubernetes environment, …

Because the ordering of such setup script matters, we will do two things to guarantee execution order. First, we will disable parallelism altogether in the setup project by setting only one worker. Note that this setting is only for this project; others will benefit from parallelism as usual. Second, we will set the file order. For that, we name our setup files to benefit from the alphabetic ordering Playwright Test applies by default, e.g., `01-database.setup.ts, 02-auth.setup.ts`, that is, if you want to split your setup into different files.

### Leverage --only-changed Option

The fastest tests are the ones you don’t run. We will select a subset of your test suite as an efficient way to reduce the test execution time
The `--only-changed` option allows running test files that changed, or test which dependencies changed. It is based on git; so it actually means that it will check files that changed against a git ref. It has two usages.

Run tests that have been modified since the last commit.
```
npx playwright test --only-changed
```

Or tests that changed compared to a Git ref, i.e., a branch, a tag, a commit, `HEAD`.
```
# Changes with the remote main branch
npx playwright test --only-changed=origin/main
```

Because we are writing end-to-end tests, there is no hard link between the application tested and Playwright tests. It means Playwright can’t guess that you broke the login feature and that tests should be re-run. `--only-changed` will only see your changed tests (and their deps). Not your code.

Tip
To verify your pattern and rules without actually running the tests, you can simply use the `--list` option.
```
npx playwright test --list
```

The first use of this option is to simply run modified tests locally. When you are working on an end-to-end test, but maybe also its utilities functions, fixtures, POM, you can verify quickly that the modifications don’t stop your tests from passing. Remember to give UI Mode or Playwright Test for VS Code a try, as they both offer a watch mode.

Better than that, you can run changed tests whenever you commit or push code. Git hooks are shell scripts that run on certain events: pre-commit, pre-push, on commit message… It’s fairly easy to set up manually, but you may want to use a tool to manage your Git hooks. I suggest using `simple-git-hooks`. Thanks to this tool, you can, for example, run modified tests and find issues even before pushing it to the remote Git repo.

Other usages of `--only-changed` are in the Continuous Integration pipeline. First, you can run changed tests before running the whole test suite. In this way, it fails fast by verifying what has more probability to break (changed tests and dependencies). We’ll see later that this technique can also help us to get more reliable tests by running them several times and ensure their reliability and reproducibility in this way.

The other CI option is more aggressive: just run changed tests on Pull Request, and run the whole test suite later. Being overnight or on a schedule, you will save money at the expense of a longer feedback loop. If something unexpectedly breaks, you will not know before the next day. I personally don’t want a feedback loop that long, so I don’t choose something as long as nightly tests.

### Pushing the Envelope
Finally, I propose in this part tips and tricks that will probably make your test faster, with a risk of having less stable tests. For each one, I will tell you what the tradeoff is.

#### Fail Fast
The first tip is simply to fail fast. Because of the auto-waiting and the test timeout of 30 seconds by default, failing tests typically take longer time than passing ones. Sometimes it does not make sense to continue the execution of your whole test suite after a given number of failures. If dozens of tests fail, it probably means there is a configuration or operational issue: maybe the website under test is down, or a central API. Below a certain point, it just doesn’t make sense to wait for the whole test suite to fail.

For that, you can set up a maximum number of failures like in Listing [5-11](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml#PC23).
```Typescript title=playwright.config.ts
export default defineConfig({
  maxFailures: 10,
});
```

![A bold, black check mark symbol on a white background.](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9798868821608/files/images/663122_1_En_5_Chapter/663122_1_En_5_Figa_HTML.jpg) **no risk**
It needs some tuning to see what value works for you, but the tests will not change.

#### Don't Wait
I got this one from Stefan Judis, a fellow Playwright Ambassador. Stefan figured out that `goto()` is waiting for requests to finish.[4](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml#Fn4) This is not exactly what users are doing, as they can read the main content while other parts are still loading, and they will probably interact with the website or web app as soon as it is possible.

Let’s take a look at method `goto()`
```Typescript title=example.test.ts
  goto(url: string, options?: {
    referer?: string;
    timeout?: number;
    waitUntil?: "load"|"domcontentloaded"|"networkidle"|"commit";
  }): Promise<null|Response>;
```

The `timeout` is set to `0` by default: no timeout. It might be tempting to adjust this setting to fail earlier if the loading takes too long. But in practice the action, expect, or ultimately test timeout will take care of that.

`waitUntil` is more interesting. It tells `goto()` what event it should wait until we continue.
- `commit`: We received the response from the server and the HTML parsing starts.
- `domcontentloaded`: HTML document is parsed and scripts are executed.
- `load`: The page is fully loaded. This is the default value.
- `networkidle`: There was no connection for at least 500ms. This is discouraged.

Playwright is rather conservative as it waits by default for load instead of an earlier state. This is usually not needed because you don’t need everything to be loaded to interact with a page, and Playwright’s auto-waiting mechanism is resilient enough to not rely on `goto()` waiting.
```Typescript
await page.goto('/', { waitUntil: 'commit' });
```

![A line chart displaying data points with a trend line, showing the relationship between two variables on the X and Y axes. The X-axis represents the independent variable, while the Y-axis represents the dependent variable. Key data points are marked, and the trend line indicates a positive correlation. The chart includes labeled axes and a legend for clarity.](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9798868821608/files/images/663122_1_En_5_Chapter/663122_1_En_5_Figb_HTML.jpg) **moderate risk**
This technique might unveil hydration issues, which I’d argue is a good thing but takes effort to fix.

#### Block Content
Finally, it is possible to block specific resources, such as images or certain domains if they are not necessary for the tests. Keep in mind that your tests will no longer exactly reflect the end user’s experience. So, be careful not to change the application too much at the risk of creating unreliable tests (usually false positives).

You can block a set of URLs or a domain with `page.route()`
```Typescript
await page.route('https://*.ads.com/**', (route) => route.abort());
// Start your tests AFTER you've set up route
await page.goto('/');
```

Or by type of resource.
```Typescript
await page.route('**/*', (route) => {
  return route.request().resourceType() === 'image'
    ? route.abort()
   : route.continue();
});
```
The resource type is a browser interpolation of the content type. Among the possible values, there are `stylesheet, image, media, and font`. We will see later on that `page.route() has more usage for mocking and emulation.

Not loading images, media, or fonts may alter your tests. But in my opinion, there is one kind of content that should be able to be blocked without any issues: advertisements and privacy tracking. Some of your users already do it by using ad blockers. Ghostery is such tracker and ad blocker, and it can easily be added to Playwright.

```
npm install --save-dev @ghostery/adblocker-playwright
```

It only takes two lines to initialize the blocker as seen in Listing 5-12. After that, you are good to go!

```Typescript
import { test, expect } from '@playwright/test';
import { PlaywrightBlocker } from '@ghostery/adblocker-playwright';
test.describe('blocking', () => {
  test('with ad blocker', async ({ page }) => {
    const blocker = await PlaywrightBlocker.fromPrebuiltAdsAndTracking();
    blocker.enableBlockingInPage(page);
    await page.goto('https://canyoublockit.com/testing/');
    await page.getByRole('link', { name: 'Finish' }).click();
    await expect(
      page.getByRole('heading', { name: 'results' }),
    ).toBeVisible();
  });
});
```

Ideally, advertisements should be light, non-intrusive, and respectful of privacy.
From a testing perspective, blocking ads will probably make you save some bandwidth and time. Better than that, it can make your tests simpler and more reliable: no need to have a Locator handler to close random popup, or specific code to wait for interstitial, … It is a good idea to run tests with an adblocker, as real users may, to ensure that the app behaves correctly.

![Warning sign with an exclamation mark inside a triangle, indicating caution or alert.](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9798868821608/files/images/663122_1_En_5_Chapter/663122_1_En_5_Figc_HTML.jpg) **risky**

By blocking content, you WILL lose something. Either some stability or test realism. Please use with care.

## Tests at Scale with Testing Services

We saw earlier that you can trade a longer feedback loop for less cost, by using a cheap Continuous Integration runner. It can be the other way around: hundreds of tests in under a minute, for a fee. No more end-to-end tests that only run at night!

Recently, we’ve seen the emergence of test services that provide massive parallelization for Playwright test. I’m listing here what I think are the most promising ones: Microsoft Playwright Testing and Endform.

### Microsoft Playwright Testing


The Playwright Testing service is a cloud-based solution that offers the possibility to run your tests on multiple remote browsers. Note that this solution is developed by a Microsoft Azure team that is independent from the Playwright team. It means that their offering is not mandatory, are separated, and Playwright Test will stay free and open source. The service does all of the heavy lifting, not your CI that will only run the test runner itself acting as an orchestrator. This allows to run your test suites much faster, with high parallelism.

Another benefit of using remote browsers is the consistency in visual regression testing. Because you can use the service both on a local machine and on CI, image comparison is more reliable as it is effectively always the same test environment.

You can use up to 50 workers via Microsoft Playwright Testing; but I found it difficult to find the ideal number of workers to use. As we’ve seen in the parallelism part of this chapter, more workers don’t necessarily mean much faster test. I recommend starting with a relatively low number of workers (maybe 20?) and see how it goes.

Find more on their website: https://azure.microsoft.com/products/playwright-testing.

### Endform

Endform is another testing service for Playwright Test. It’s made by the people that already experimented with play-lambda: Playwright Test in AWS Lambda functions for massive parallelization.

At the time of writing, Endform is still in an early state, but it looks very promising. The technical approach is different from other testing services as it attempts to defer a maximum of things to remote execution instead of simply offering remote browsers.

I had a great experience with Endform. The performances were better than what I expected and are really impressive. I especially appreciated that you do not need to choose a number of workers or fine-tune anything. It just works. The pricing is per billable minute; each test suite run shows exactly how many minutes were used.

Go check it at [https://endform.dev](https://endform.dev/).
## Summary

Remember that you may not need to optimize your tests now. Make them work, make them correct, and useful.

Then make your tests faster by

- Using **multiple workers locally**
- Adjusting parallelism options, and favoring **fully parallel** tests
- Distributing tests on several workers with **sharding**
- **Optimizing your test environment**

Now that we have fast and reliable tests in Continuous Integration, in the next few chapters, we will see how to customize Playwright to our needs, extending its behavior, use fixtures, then emulation.

## Footnotes
1
Cypress vs Selenium vs Playwright vs Puppeteer speed comparison by Giovani Rago: https://www.checklyhq.com/blog/cypress-vs-selenium-vs-playwright-vs-puppeteer-speed-comparison/.
2
Make Your Jest Tests up to 20% Faster by Changing a Single Setting https://ivantanev.com/make-jest-faster
3
Look for Speed Index, First Contentful Paint, unused JavaScript.
4
https://www.checklyhq.com/blog/why-page-goto-is-slowing-down-your-playwright-test