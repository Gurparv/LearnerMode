In this chapter, you will set up a CI pipeline from scratch with explanations on how to get results, test reports, and traces. The example is with GitHub, but don’t worry, I provide an alternative (GitLab CI), and the explanations and principles are the same whatever CI system used.

We will also use Docker to get a more consistent testing environment. The last part is about debugging after the tests are run. You’ll find that Playwright shines in this situation.

## Why Adding Playwright to Your CI?

Continuous Integration is an eXtreme Programming practice that is now a standard in modern development. It states that changes to the code of a project should be checked in and integrated in a continuous manner. For this, we generally use pipelines that will build the project and perform a series of tests automatically to check for any regressions. Many teams practice Continuous Integration by having a pipeline that performs the following steps in a few minutes: check code style, make a static analysis, check types, run unit tests and integration tests, build the application.

But somehow the end-to-end tests are forgotten, or may be relegated to nightly tests in the best cases. That hurts the feedback loop that we need as developers, by making it way too long. Imagine, everything seemed fine including unit tests, so we deployed the app after a change. Turned out, the end-to-end tests failed overnight. The thing is the developers who made the regression are already working on something else, so they have to pause it, switch context, and investigate what happened. You can make it take days if you add a QA service that has to go through some management to report an issue and actually have someone to fix it.

We somehow accepted that end-to-end tests need many hours, but modern testing solutions are changing that. Playwright is fast, like blazing fast. Thanks to great performances with one worker, and the ability to scale horizontally and vertically, your end-to-end tests can run in minutes instead of several hours. Playwright Test is great if you want to put back end-to-end testing to Continuous Integration.

Warning - Implementing Continuous Integration means adding your work to the code base on a regular basis. It can be achieved through Pull Requests with proofreading, but also through Peer Programming or Mob Programming. It also means building and packaging your application quickly (less than 10 minutes), collaborating with colleagues and other teams to avoid breaking everything. A pipeline is one of the tools of Continuous Integration, but it’s not enough.

## Our Pipeline with Playwright Test and GitHub

We will this how to build a pipeline to run Playwright test. In this chapter, I chose to build the pipeline with GitHub Actions, but I will give you all the keys to make it with your other CI solutions.

The steps of our pipeline will be as follows:

- Checkout our code
    
- Install dependencies
    
- Install Playwright Browsers
    
- Run the tests

Also, look at the end of this part to learn about **act**, a tool to try your pipelines locally.

### Prerequisites

In this first step, we will scaffold our workflow file with the right prerequisites, then git checkout the code.

GitHub Workflows are saved under a `.github/workflows` folder; let’s create our file `playwright.yml`. Remember Chapter [1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_1_Chapter.xhtml)? To run Playwright test, we need a Debian or Ubuntu Linux distribution, along with Node.js. We will use actions for this, i.e., reusable code.

```Yaml title=playwright.yml
name: Playwright Tests
on:
  push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: lts/*
```

The `action/checkout` helps you by doing a git checkout of your repo.

### Install Dependencies
The next step is to install the test project Node.js dependencies with the command `npm ci`. Note that in this context, “ci” stands for “clean install.” Unlike `install`, it will totally remove the `node_modules` folder and will not resolve dependencies, but rather rely on the `package-lock.json` file.

It has several advantages for Continuous Integration:

- It’s a clean install; you have no risks of using previous or outdated files.
    
- An installation with the lock file is faster since it will not perform package resolution.
    
- It’s always the exact same versions, which is good for stable, reproducible builds.

```Yaml title=playwright.yml
ame: Playwright Tests
on:
  push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: lts/*
    - name: Install dependencies
      run: npm ci
```

### Install Playwright Browsers

`npx` executes the installed `playwright` package or installs one for you when necessary. By using `npx` after installing our Node.js dependencies, we ensure that it will be the right playwright that installs the right browsers. In a CI, we want a fixed version of Playwright, with its browsers, and the system dependencies that fit the browsers.

Listing [4-3](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_4_Chapter.xhtml#PC3) is the updated file, where we install the browsers with their deps.

```Yaml title=playwright.yml
name: Playwright Tests
on:
  push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: lts/*
    - name: Install dependencies
      run: npm ci
    - name: Install Playwright Browsers
      run: npx playwright install --with-deps
```

You may be tempted to cache browsers, but it’s usually less efficient due to the number and nature of the files needed for the browsers and the system dependencies. A Docker image is more fitting; we’ll discuss more on that later in this chapter.

### Run the Tests
This one is super-easy: we are ready to run our tests! Because we may have specific options passed to the Command Line Interface, I advise you to create an npm script dedicated to end-to-end. It’s more flexible, and we can add more tests depending on our needs.

```json title=package.json
{
  "scripts": {
    "test:e2e": "playwright test",
    "test:e2e:smoke": "playwright test --grep=smoke"
  }
}
```

We now have our final version of the workflow.
```yaml title=playwright.yml
name: Playwright Tests
on:
  push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: lts/*
    - name: Install dependencies
      run: npm ci
    - name: Install Playwright Browsers
      run: npx playwright install --with-deps
    - name: Run Playwright tests
      run: npm run test:e2e
```

Maybe you noticed that the resulting workflow file `playwright.yml` is almost identical to the one in Playwright Documentation, or the one generated by `npm init playwright`. It’s intended! With all the key steps in mind, it’s easy to write a pipeline for other technology than GitHub Actions.

### Run GitHub Actions Locally with act
**act** is a handy utility that lets you run your GitHub Actions locally. It does so by using the power of Docker to run your workflows. It is available on a variety of Linux distributions, as well as macOS and Windows.

Running your pipeline locally has great benefit when writing actions file:

- The feedback loop is much shorter. You’ll get your build, or an error message, in seconds instead of minutes.
    
- You don’t use cloud power. Sometimes it is paid, so you can save money by using act.
    
- No need to git push stuff over and over.
    
- Don’t mess with your runners; leave it to your co-workers to use.
    

You can find act install instruction on its website: [https://nektosact.com](https://nektosact.com/).

Once installed, you can list workflows simply with `act --list`.

```
# list workflows
$ act --list
Stage  Job ID  Job name  Workflow name     Workflow file   Events
0      test    test      Playwright Tests  playwright.yml  push,pull_request
```

Then just use act command line with the event to run.

![[Pasted image 20261214110428.png]]

## Other CI Solutions

The official Playwright documentation has examples for the most popular solutions:

- Azure Pipelines
    
- CircleCI
    
- Jenkins
    
- Bitbucket Pipelines
    
- GitLab CI
    
- Google Cloud Build
    
- Drone

Our GitHub Workflow has to install everything needed to run the tests. GitLab CI, among others, have a different approach: the runner usually relies on Docker images. By using the official Docker images, it will make you save time and bandwidth by not downloading and installing browsers every time. As we said earlier, it is difficult to cache browsers with their dependencies. By using an official Docker image for Playwright, we can skip entirely the install Playwright step as seen in Listing 4-5.

```Yaml title=.gitlab-ci.yml
stages:
  - test
tests:
  stage: test
  image: mcr.microsoft.com/playwright:v1.55.0-noble
  script:
    - npm ci
    - npm run test:e2e
Neat.
```

It’s good practice to set an exact version for the job image. But what happens when you update your version of `@playwright/test` Node.js package? You get an error.

![[Pasted image 20261214110632.png]]

This is great because
- It fails, as it should
- It gives you a clear message on what to do to fix your pipeline

Alternatively, GitHub Actions can also make use of containers. Let’s see that in detail.

## Docker and Playwright
Docker is a well-known container system that allows you to build, package, and run software in a controlled environment. A Docker container allows you to run things from a Docker image that will set up OS, library, files that are needed. This is perfect with Playwright Test in a Continuous Integration.

### Docker

Docker containers are more lightweight than virtual machines because they rely on the host machine Operating System. Because it is lightweight, scalable, and relatively easy to use, it is widely popular. As a developer, you should probably know or learn how to build a Docker image (with a Dockerfile definition) and run it.

Docker is very useful in CI, and this will be our main usage with Playwright Test. It is useful because you won’t need to set up an OS, install Node.js, or install Playwright browsers and their dependencies every time you run end-to-end tests on your CI pipelines. Moreover, caching is easy since you already have everything in the Docker image.

Sometimes, it is also handy to run Playwright Test from Docker locally. There are two cases where it is useful:
1. 1.
    
    Your OS does not comply with the Playwright Test system requirements we’ve seen in the first chapter. Maybe your Windows or macOS version is too old, or maybe you are not using a Debian-like Linux distribution.
    
2. 2.
    
    You are doing visual testing. We’ll see later on that the rendering of a web application does not only depend on the browser, but also the fonts installed, and many small details linked with the Operating System.

### Use Official Docker Image with GitHub Actions

Microsoft conveniently provides official Docker images for Playwright. There are different variants, based on the programming language you want to use, the version of Playwright (as it is preinstalled with the corresponding browsers), and the Ubuntu version code name.

![[Pasted image 20261214110951.png]]

We can also use Docker with GitHub Actions. In Listing [4-6](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_4_Chapter.xhtml#PC11), I have adjusted the Workflow to use a container with a 1.55.0 image. I also removed the setup of Node.js and the installation of browsers, as they are included in the Playwright image.

In my experience, it is slightly faster (at least 30s) and has no downside.
```Yaml title=playwright.yml
name: Playwright Tests
on:
  push
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: mcr.microsoft.com/playwright:v1.55.0-noble
    steps:
    - uses: actions/checkout@v4
    - name: Install dependencies
      run: npm ci
    - name: Run Playwright tests
      run: npm run test:e2e
```

### Taylor Your Own Docker Image

You may want to build and use your own Docker image for Playwright Test for different reasons. Maybe you need the latest version of Node.js or you don’t need all the default browsers (Chromium, Firefox, WebKit). On the contrary, you might need to run tests on Edge or Chrome, which Playwright can install for you. It’s also possible to install any Chromium-based browser like Brave, Chrome, Vivaldi, … Then with some configuration, Playwright Test will be able to use them via CDP (Chrome DevTools Protocol).

To do this, we will make a simple Dockerfile that satisfies the prerequisites of Playwright: Node.js on a Debian distribution.

```docker title=dockerfile
FROM node:22-bookworm
# install different browsers
RUN npx playwright@1.55.0 install edge firefox webkit --with-deps
# more custom things
```

You can easily add extra things as needed, such as another browser that is not prepackaged in the Playwright Docker image. On top of the three default browsers, there is also Chrome, Edge, and variants. Run `_npx playwright install --help` to get the full list.

Once we created the `Dockerfile`, we can build an image, tag it, and try it out.
```docker title=dockerfile
# build
docker build . -t pw
# use
docker run --rm -it pw bash
```

Using your own Docker image, or the official one, is not only useful for Continuous Integration but guarantees a consistent development environment without hassle. This is crucial for visual testing.

## Gotcha: Visual Regression Testing and CI

Visual regression testing is great until it’s not. In addition to choosing the right thing to test, mask unwanted parts and animation, there is yet another difficulty with `toHaveScreenshot()`. Imagine, the tests all pass on your machine, but not on your colleague’s. I’ve met developers who just didn’t care about others because they use Windows or a Mac, or another Linux distro than theirs. This is not considerate to others, makes collaboration difficult, and is just anti-productive.

If your hardware and software setup differ from other contributors, chances are that it also differs from the Continuous Integration runners you are using. The `toHaveScreenshot()` results can vary depending on obvious things like different browser rendering engine, or the installed fonts. It turns out it can also vary on different hardware, like the type of CPU.

Browser rendering can vary based on the host OS, version, settings, hardware, power source (battery vs. power adapter), headless mode, and other factors. For consistent screenshots, run tests in the same environment where the baseline screenshots were generated. —Playwright Documentation

To fill the gap, or at least most of it, we’ll use the same Docker image on the CI and on our machine to generate image snapshots.

We want to update snapshots, inside a Docker container. We’ll use a throwaway one.

![[Pasted image 20261214111329.png]]

Explanation of the docker run command line arguments used in Listing [4-8](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_4_Chapter.xhtml#PC14):

- `--rm` – Automatically removes the container when it exits
    
- `-v $PWD:/app` – Binds the current directory with /app in the container
    
- `-w /app` – Working directory
    
- `--network=host` – Use the host network
    
- `--ipc=host` – Playwright Documentation recommendation for Chromium
    
- mcr.microsoft.com/playwright:v1.55.0-noble – The Docker image to use; change it to your own if needed
    
- `bash -c "npx playwright test snapshot -u"` – bash executable, with a command

Another possibility that I didn’t explain earlier is to tune the acceptable error rate to make `toHaveScreenshot()` a bit more lax. You can do it with

- `maxDiffPixels` – An option to set the acceptable number of different pixels
    
- `maxDiffPixelRatio` – To set an acceptable ratio of different pixels/total, as a number between 0 and 1

`toHaveScreenshot()` is based on `pixelmatch`, an image comparator that works at the pixel-level. There is also an experimental comparator ssim-cie94, based on structural similarity. It should give better results ignoring antialiasing differences.

```
await expect(page).toHaveScreenshot({
  _comparator: 'ssim-cie94',
});
```

There is a final way to manage visual tests that are difficult to maintain: delete them. No, really, delete them. You are wasting your time if they are not so stable. They might not be isolated enough, or maybe you should use something else.

## Advanced Pipeline

At this point, our Continuous Integration pipeline is done. That is, it is functional and ready for day-to-day duty. However, the remaining fine-tuning is more than just a “bonus.” In this part, we will see how to get reports, and what to adjust in our test configuration.

### Adjusting Parallelism and Timeout

When running Playwright Tests in continuous integration, some configuration may need to be adjusted. For example, you may need to adjust parallelism, be sure that nobody left a `test.only()` during debugging, or forbid headed browsers.

First thing first: `test.only()` is a syntax that allows you to debug easily the one test that you are working on. This should never go to the CI as it is meant for debugging only. Fortunately, the configuration created by `npm init playwright` already has this.

```
/* Fail the build on CI if you accidentally left test.only in the source code. */
forbidOnly: !!process.env.CI,
```

Take a look at your runners. Do you have a big CPU? Many runners available? You’ll need to set the number of workers accordingly.

```
workers: process.env.CI ? 1: undefined,
```

Setting it to 1 is often a good idea in Continuous Integration. We will optimize it further later on.

If some of your tests are regularly failing in CI, it may be because their execution takes too long time and reach the test timeout of 30000ms. First, it should be one of your goals to have fast, concise tests.

If many of your tests fail, you might want to tune the test timeout in the configuration file. While we are at it, we’ll use `reportSlowTests` so that Playwright Test marks slow tests and doesn’t tolerate too many of them.

```
export default defineConfig({
  timeout: 60_000,
  reportSlowTests: { max: 5, threshold: 30_000 },
  // ...
}
```

But that might be too broad to change the default timeout for all your tests. If only a few of them need some extra time, you can use `test.slow()`.

```
test('slow', async ({ page }) => {
    test.slow();
    // ...
  });
```

`slow()` is great because it will triple the default timeout (i.e., the timeout from `playwright.config.ts`), can take a condition, and have a description. This allows giving more context on why the test is slow, that will be shown as an annotation in the HTML report.

```
// Mark test as slow
test.slow();
// With a condition and a description
test.slow(browserName === 'webkit', 'This feature is slow in Safari');
// With a description (and a truthy condition)
test.slow(true, "The game takes up to a minute to load");
```

### Retrieve Reports As Artifacts
Reporting is a must-have because it is the best source of information about a test run. Pipeline status and console log are not enough; we need something more readable and more complete.

First, don’t forget to set up reporting in your Playwright Test configuration. Remember, we can use an environment variable to differentiate local and CI configuration.

Another must-have is adding `Trace`. Trace is your time machine to get logs, snapshot, and more on what happened when a test failed. It will be available from the HTML report automatically.

```
export default defineConfig({
  // ...
  reporter: process.env.CI ? [['html'], ['github']]: 'html',
  use: {
    trace: 'retain-on-failure',
  },
}
```

Then we need to make the report accessible. In most CI systems, this means uploading an artifact. Artifacts usually contain installer binaries, reports, intermediate builds, or documentation.

In our pipeline, we will add a GitHub action to upload artifacts as seen in Listing [4-9](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_4_Chapter.xhtml#PC22).

```Yaml title=playwright.yml
name: Playwright Tests
on:
  push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: lts/*
    - name: Install dependencies
      run: npm ci
    - name: Install Playwright Browsers
      run: npx playwright install --with-deps
    - name: Run Playwright tests
      run: npm run test:e2e
    - uses: actions/upload-artifact@v4
      if: ${{ always() }}
      with:
        name: playwright-report
        path: playwright-report/
        retention-days: 30
```

## Reporting

Playwright Test offers several built-in reporters. Basically, you can separate them in two categories: reporters for humans and reporters for machines.

For humans:

- HTML reporter is by far the most useful. It will create a folder that can be served as a web page. It holds results for the tests and any attachments: trace, screenshot, video.
    
- List prints a line for each test being run.
    
- Line is more concise; it’s meant for interactive terminal, as it will update a line with the latest finished test.
    
- Dot is even more concise: one dot per test.

For machines:

- JUnit will create an XML report with the format of the popular Java test framework. This format is understood by a variety of tooling. I used it to report test results in GitLab CI for example.
    
- JSON creates a report with a format specific to Playwright Test.
    
- Blob is mainly used for merging test results from several test runners (sharding, see Chapter [5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml)).
    
- The GitHub reporter adds annotations when running in GitHub Actions.

As we’ve seen previously, you can set several reporters and configure them. Also, we can use the CI environment variable to have a differentiated behavior locally and in Continuous Integration.

```
reporter: process.env.CI
  ? [['list'], ['junit'], ['html', { open: 'never' }]]
 : 'html',
```

There are a number of third-party reporters available. Usually, the installation is straightforward: install the package, add the reporter by its name in the configuration. That’s it!

Here is for Allure, a popular test reporting tool that will give you history, filtering, analytics…

```
npm install –save-dev allure-playwright
```

```
// No specific import
import { defineConfig } from '@playwright/test';
export default defineConfig({
  reporter: 'allure-playwright',
});
```

You can also write your own reporter for Playwright Test. It is rather easy as we will see in Chapter [6](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml).

## Debugging Afterward with Logs, Reports, and Traces

A real difficult task is to make sense of a failed test on the CI. Also known as “it works on my machine.” Or more probably because the pipeline is doing all the verifications that you may have forgotten. After all, that’s the value of CI pipeline: being a safety net and giving you feedback. In this part, we will see the different options available for debugging, afterward.

### Make Sense of Logs

The very first thing to check is the errors logged by the test script. Usually, it will give you clear clues on what happened.

It often goes down to two cases:

1. 1.
    
    Locator was not found, hence an action failed. Usually, this means the action will fail after a timeout. Here you also need to pay attention to test setup, compilation errors, and which timeout failed exactly, i.e., an action will time out when there are no Locators, but a test can fail if it is too slow.

![[Pasted image 20261214112035.png]]

2.

An assertion failed. In this case, the assertion will give a clear message about what was expected and what was the actual value.

![[Pasted image 20261214112104.png]]

### HTML Report

The HTML report is much more user-friendly than digging through Continuous Integration logs. Additionally, you’ll have more context available.

![[Pasted image 20261214112122.png]]

To view the report, you’ll need to either host it or download it and consult it on your machine with npx playwright show-report. You can check an example HTML report here: [https://demo.playwright.dev/reports/todomvc/](https://demo.playwright.dev/reports/todomvc/).

You can easily navigate the results and filter them by result (Passed, Failed, Flaky, Skipped) and by tags. There are tags for the different configured projects, but also the tags you may add to your tests to organize test suites.

It’s very interesting to use filtering and try to make sense of what happened when several tests failed. Maybe it’s only one particular browser? Or are all of your tests failing? It may mean that it’s a setup issue. Perhaps a particular subset of tests is failing?

On the test itself, you will get steps and Playwright API calls, as well as error logs and attachments.

![[Pasted image 20261214112149.png]]

There is also a new shiny `Copy prompt` button in case of failure. It’s meant to copy a prompt for an AI agent. If you don’t use AI, it’s a great way to have a clear text explanation of a problem since it gives context information like the test itself, what failed, and an ARIA snapshot.

### Time-Travel with Traces

Years ago, I was a developer in a team using end-to-end tests that were so long that they had to run overnight. Then you had to try and figure out what the hell happened, only from logs. Now we can make screenshots, or videos, to have a better grasp on what happened during the pipeline run. That’s good, but usually not enough. For a long time, that and logs were the only options to understand what happened.

Playwright’s Traces show command history, browser console, network, screenshot… and even DOM snapshots. When I discovered it, Playwright’s Trace blew my mind. The Trace viewer is truly a killer-feature: no other tool offered such a comprehensive analysis and diagnosis possibilities. Plus, it is free and just works out of the box.

Here are the options to consult the traces of a test:

- Directly from the HTML report.
    
- Download it and launch the Trace viewer from CLI.
    
    npx playwright show-trace trace.zip
    
- Use the online trace viewer [https://trace.playwright.dev](https://trace.playwright.dev/).
    
    Either by uploading the trace file or by passing the URL with the path to a publicly accessible zip. [https://trace.playwright.dev/?trace=<trace.zip>](https://trace.playwright.dev/%253Ftrace%253D%253ctrace.zip%253e)

![[Pasted image 20261214112223.png]]

Here is an overview of the Trace viewer as seen in Figure 4-3:
1.	
Timeline with DOM events and screenshots

 
2.	
Calls to Playwright, i.e., actions and assertions

 
3.	
Pick Locator

 
4.	
DOM snapshot

 
5.	
Test a Locator

 
6.	
Details on each call, e.g., goto with the parameters used

 
7.	
Console of the browser during the test

 
8.	
Check the source code of the test

 
9.	
Network calls


Warning - Be careful on how and to whom you share your trace files. Traces hold many information, some of them might be sensitive. For example, network calls may give clues on API endpoints, network headers may leak API token, response JSON may hold more data than it is shown in the User Interface. There is the code source of your test as well. In some cases, in can be the source code of your app (think source maps).
Note that you can customize the recording options.

#### Select a Time Frame

The timeline not only allows to visualize events, but also to narrow down the trace information to a time. By selecting a time frame on the top, the trace Viewer will display the corresponding actions, logs, console calls, and network events that happened during that period.

#### Pick Locator

Not unlike Playwright Test for VS Code, you can pick a Locator or write a Locator interactively. It’s perfect to debug and fix a Locator that broke, e.g., the page changed greatly, and it needs to readjust the test accordingly. It’s very valuable because you can fix and write Locators back in time at the right point in time of the test.

#### DOM Snapshot

The center view shows a snapshot of the page at that time during the test. But it’s not only a screenshot: it’s a DOM snapshot, HTML, and CSS. It means that you can inspect the DOM with your browser DevTools, you can pick and try Locator. But you also have a full view of the web page, including layout and style. The CSS animations work too.

This is invaluable because you have a browser time machine!

#### Network

Similarly to the network panel of many browsers’ Developer Tools, you can filter requests by their type such as Fetch (also called XHR in some tools), HTML, JS, CSS, Font, Image. The most interesting one for me is Fetch. These are the requests done programmatically by the application under tests. Note that it is called Fetch but it is technology-agnostic: it is exactly the same if you use the Fetch API, XMLHttpRequest, or any third-party like Axios.

Once you’ve clicked on a network call, you’ll get more details: URL, method, request, and response headers… But more than that, you will get the response body! It’s very handy to get the JSON response from the backend.

With the request, you can

- Copy as cURL – e.g., for debug purpose.
    
- Copy as Fetch – to execute as JavaScript.
    
- Copy as Playwright – it will use the request API, useful for API testing with Playwright Test.

#### And More

You also have detailed information on the Playwright call (action or assertion), logs, console message of the browser during the test. There is the source code of the test as well.

### Run It on Your Machine

By this point, you must have a good understanding of what happened and what should be fixed. Or maybe you don’t. Either way, we need to go back to developer mode.

There are several ways to debug a Playwright test; we’ll see here what I personally find useful. In order, I’d recommend

- VS Code debugging
    
- UI mode in addition to adjust Locators easily
    
- Inspector if you don’t use VS Code
    

#### Playwright Test for VS Code

My favorite way to debug Playwright tests is to use VS Code as it resembles my current workflow with developing and debugging frontend applications.

You can set your breakpoints directly in VS Code and execute tests step by step. You can also inspect Locators. When on a breakpoint, you can actually inspect Objects and execute code in a REPL in the debug console. We can also show the browser and open its console.

If you happen to also develop the app under testing, it’s useful to see the application code and debug it alongside your tests!

#### UI Mode

I sometimes navigate between the VS Code extension and the UI mode. I love the trace mode; it’s really a great developer experience to be able to inspect the DOM snapshot at that exact point in time. It’s easy then to rewrite Locator.

#### Playwright Inspector

The Playwright Inspector allows step-by-step execution or inspecting Locators. It’s perfectly usable, but I do prefer VS Code debugging.

```
npx playwright test --debug
```

The `--debug` option will make a number of changes in execution:

- Browser launches in headed mode
    
- Playwright Inspector appears
    
- Default timeout is unset
    
- Max failures is 1


## Summary

In this chapter, we covered

- A GitHub pipeline, **built step by step.**
    
- Steps we covered remain basically the same whatever your CI solution.
    
- **Docker** is great to run tests in a controlled environment.
    
- How to retrieve **artifacts.**
    
- Reporting**.**
    
- And more important: **debugging**.
    

To make Continuous Integration, we should ensure that our test suite is run automatically, regularly, and quickly. In the next chapter, we’ll list different good practices, tips, and tricks and find out how fast Playwright Test can be.