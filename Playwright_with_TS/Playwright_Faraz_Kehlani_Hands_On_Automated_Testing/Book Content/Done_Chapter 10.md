# Setting up Visual Regression Testing

Traditional tests check whether your app works, while visual regression testing checks whether it still looks the way it should. It’s a powerful technique to catch unexpected UI changes, such as a misaligned button or a missing icon, before they slip into production.

In this chapter, you’ll learn how to use Playwright to capture and compare screenshots of your application, manage acceptable visual differences, and integrate visual testing into your development workflow

As such, we will cover the following topics in the chapter:
- [[#Getting started with visual testing]]
- [[#Capturing and comparing screenshots]]
- [[#Managing acceptable visual differences]]
- [[#Automating visual regression workflows]]
- How to keep visual tests stable and predictable

## Getting started with visual testing
### Getting started with visual testing – capturing and comparing screenshots

Visual regression testing is a quality assurance process that checks for unintended visual changes in an application’s UI. Instead of just testing functionality (such as does this button work?), it verifies that the UI looks the same as it did before.

Playwright has powerful, built-in tools to make this process seamless. The core idea is as follows:
- Capture a screenshot: You use the `page.screenshot()` method to take a screenshot of a specific element or the entire viewport 
- Compare with a baseline: Playwright automatically compares this new screenshot with a baseline image that you’ve previously approved 
- Generate a diff image: If there’s a difference between the two images, Playwright generates a diff image, which is a visual overlay that makes differences between images easy to spot 
- Report the failure: The test fails, and the test runner provides a clear report, including links to the new, baseline, and diff images

Before we can detect visual changes, we first need to capture what the UI looks like. Playwright makes this easy by allowing you to take screenshots of entire pages, specific elements, or custom regions. These images become the foundation for visual comparisons in future test runs.

It helps you make sure your app still looks the way it’s supposed to, especially after changes to your code

Let’s explore how to take high-quality screenshots, compare them with baselines, and understand when and why tests fail due to visual differences.

### Simple screenshot capture (for debugging)
Sometimes you just want to take a screenshot for manual inspection or debugging. For this, you use the `page.screenshot()` method. This method saves a screenshot of the current viewport to a specified path.

```Typescript title=example.test.ts
import { test, expect } from '@playwright/test';

test('take a simple screenshot for debugging', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Take a screenshot and save it as 'playwright_homepage.png'
  await page.screenshot({ 
    path: 'test-results/playwright_homepage.png' 
  });
});
```

This code should capture a screenshot of `https://playwright.dev/` and save it to your `test-results` folder. By default, it captures only the viewport, but you can set `fullPage: true` to include the full scrollable content.

Here is an example:
```Typescript 
import { test, expect } from '@playwright/test';

test('take a simple screenshot of header', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Take a screenshot of the entire page
  await page.screenshot({ 
    path: 'test-results/playwright_homepage.png', 
    fullPage: true 
  });
});
```

You can also take a screenshot of a specific element instead of the entire page. This is great for testing individual components:

```Typescript
import { test, expect } from '@playwright/test';

test('take a simple screenshot of header', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Take a screenshot of just the header element
  const element = page.locator('header');
  await element.screenshot({ 
    path: 'test-results/element-screenshot.png' 
  });
});
```

This code will save a screenshot like this in the `test-results` folder:
![[Pasted image 20261216141309.png]]

Note - 
When you’re writing tests, it’s a good idea to focus on element-level screenshots, especially for smaller, isolated components. They help your tests run faster and make it easier to spot exactly where a visual change happened. Full-page screenshots can still be helpful in certain situations, but they’re usually a bit more fragile and tougher to troubleshoot.

Note
Simply running `page.screenshot()` will put a nice image in your test report, but it provides zero test coverage. If you want Playwright to automatically catch visual regressions (layout shifts, broken CSS, or color changes), you must use the assertion method: 

`await expect(page).toHaveScreenshot();` 

We’ll dive deeper into `toHaveScreenshot()` later in this chapter.

When using `page.screenshot()`, you have handy options to customize your screenshot.

### Customizing your screenshot
Playwright provides a variety of arguments to customize the screenshot, from the file path and format to the specific area to be captured.

### Core arguments
The following core arguments control where the screenshot is saved, its format, and the basic capture options:

- `path`: A string specifying the file path to save the screenshot. The file extension (such as `.png` or `.jpeg`) will determine the image format. If you don’t provide a `path` option, Playwright will return a buffer containing the image data instead of saving it to a file.
- `type`: Specifies the image format. It can be`'png'` or `'jpeg'`. This is often inferred from the path extension, but you can set it explicitly
- `fullPage`: A Boolean value. When set to `true`, Playwright will take a screenshot of the entire scrollable page, not just the visible viewport. The default is `false`, which captures only what’s currently displayed.
- `quality`: An integer between 0 and 100. This option is only applicable to `jpeg` screenshots and controls the compression quality. A higher number means a higher-quality image but a larger file size.

### Clipping and masking
These options allow you to capture specific parts of a page or hide sensitive or dynamic content during the screenshot process:

- `clip`: An object that specifies a rectangular area of the page to capture. It must contain the following properties:
	- `x`: The x coordinate of the top-left corner of the clip area
	- `y`: The y coordinate of the top-left corner of the clip area
	- `width`: The width of the clip area
	- `height`: The height of the clip area
For example, you can use the clip option to capture the top-left corner of a page like this:
![[Pasted image 20261216142758.png]]

- `mask`: An array of Locator objects. Any elements matching these locators will be covered with a pink overlay when the screenshot is taken. This is useful for masking out dynamic or volatile content, such as ads or timestamps, to make your screenshots more consistent for visual testing.

### Advanced customization
For more control, these arguments let you adjust background, scaling, timing, and behavior during the screenshot:

- `omitBackground`: A Boolean value. When set to true, Playwright will hide the default white background, allowing you to capture a screenshot with a transparent background. This is only supported for png images. 
- `scale`: This argument controls the scaling of the screenshot: 
- `'css'`: The screenshot will have one pixel per CSS pixel on the page. This is useful for keeping file sizes small on high-resolution displays. 
- `'device'`: The screenshot will have one pixel per physical device pixel. This will result in a higher-resolution image on high-DPI screens. The default value is `'device'`.
- `timeout`: A number in milliseconds. It sets the maximum time Playwright will wait for the page to be ready before taking the screenshot. The default is `30` seconds.
- `animations`: This argument can be set to 'disabled' to stop CSS animations, CSS transitions, and web animations before taking the screenshot. The default is `'allow'`. 
- `caret`: Can be set to `'hide'` to hide the text caret (cursor) in input fields.

You can combine these arguments to create highly specific and controlled screenshots for a variety of use cases. For example, to create a lightweight, high-speed screenshot of a specific element that needs a transparent background and should not be affected by any active animations, you could combine them like this:

```Typescript
await page.locator('#my-element').screenshot({
 omitBackground: true, // Transparent background
scale: 'css', // Smaller file size
animations: 'disabled', // Freeze all animations
timeout: 5000 // Wait a maximum of 5 seconds
});
```

The Playwright team often adds more nuanced and powerful options over time to address more advanced use cases. Playwright’s documentation is always the best place to find the most current and comprehensive list of arguments, as it’s kept up to date with each new release: https://playwright.dev/docs/api/class-page#pagescreenshot.


---


## Capturing and comparing screenshots
### Comparing screenshots (visual regression testing)

Comparing screenshots is a great way to catch visual changes. Let’s walk through a simple example step by step. Here, we’ll use

```
https://practicesoftwaretesting.com/ and compare it with its buggy version: https://withbugs.practicesoftwaretesting.com/#/.
```

##### Step 1: the first run (creating the golden snapshot) 
Create a file called `tests/example.spec.ts` and add this:
```Typescript
// In tests/example.spec.ts
import { test, expect } from '@playwright/test';

test('Homepage should look the same', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // This is the magic line!
  await expect(page).toHaveScreenshot('homepage.png');
});
```

The `toHaveScreenshot()` assertion makes screenshot comparisons easy with almost no setup. Here’s what happens the first time you run it (since there’s no baseline image yet):
1. Playwright takes a screenshot. 
2. It saves it in a special snapshots folder. 
3. It fails the test (on purpose, since there’s nothing to compare it to yet).

Now, you could run the test with the following:
```
npx playwright test
```

You’d see something like this in the output:
```
Running 1 test using 1 worker ✓ tests/example.spec.ts:4 ' Homepage should look the same (5s)
```

```
> Error: A snapshot doesn't exist at tests\example.spec.ts-snapsh
```

The filename includes both the browser (`chromium`) and your operating system (`win32` for Windows, in this case). That way, your snapshots are always compared against the right environment.

Note - Use clear and descriptive names for your snapshots. Instead of something vague, such as `test1.png`, go with something such as `checkout-summary-error.png`. This makes it much easier to understand what each snapshot represents, especially when you’re reviewing test results or reports with your team.

##### Step 2: subsequent runs (the comparison)
Now that you have a golden snapshot, run the test again:
```
npx playwright test
```

From now on, every run will do the following: 
- Take a new screenshot in memory 
- Compare it pixel by pixel with the corresponding golden snapshot on disk 
- Pass the test if they match (or if the differences are small enough to fit the threshold you’ve set)

##### Step 3: handling failures (when the UI changes)
If your UI looks different from the baseline, the test will fail, and Playwright will tell you exactly what changed

For example, you might see a message like this:
```
9301 pixels (ratio 0.02 of all image pixels) are different.
```

Let’s update our test to use the buggy site so we can see this in action. In `tests/example.spec.ts`, change it to the following:

```Typescript
import { test, expect } from '@playwright/test';
test('Homepage should look the same', async ({ page }) => {
 await page.goto('https://with-bugs.practicesoftwaretesting.com/');
 await expect(page).toHaveScreenshot('homepage.png');
});
```

Now, run the `report` command:
```
npx playwright show-report
```

The HTML report will show you three images side by side: 
- The expected image (your golden snapshot) 
- The actual image (the new screenshot) 
- The diff image, with differences highlighted

Try using the visual slider in the report to drag between Expected and Actual. This gives you a concrete feel for how Playwright spots changes:

![[Pasted image 20261216164511.png]]

Note -
Because visual snapshots are part of your test baseline, you should commit them to your version control system (such as Git). This allows your team to track intentional UI changes and review visual diffs alongside code changes.

#### Step 4: updating the golden snapshot
If the UI change was intentional (for example, you changed a button’s color), you need to update the golden snapshot. You do this by running the test command with the `--update-snapshots` flag:

```
npx playwright test --update-snapshots
```

This command tells Playwright to overwrite the old golden snapshots with the new versions. After running this, you should commit the updated snapshots to your Git repository

Note -> 
If you need more control, or if you’re not using Playwright Test, you can manually compare screenshots with libraries such as pixelmatch (https://github.com/mapbox/pixelmatch).

Sometimes, tiny differences in screenshots, such as subtle font rendering changes or anti-aliasing quirks, can cause tests to fail, even though nothing’s actually broken. That’s where managing acceptable visual differences comes in.


---
## Managing acceptable visual differences

Playwright gives you flexible tools to control how strict your visual comparisons are. You can set thresholds to allow minor pixel changes or mask out dynamic elements such as timestamps to make your tests more reliable across different environments. In this section, you’ll learn how to fine-tune these settings so your tests only flag meaningful visual changes and ignore the noise.

### Configuring thresholds
Pixel-perfect comparisons can sometimes be too strict, especially due to minor anti-aliasing differences across machines. You can relax the comparison rules using the following options:

- `maxDiffPixels`: The maximum number of pixels that are allowed to be different.
- `threshold`: A number between 0 and 1. This is a per-pixel color tolerance. A value of 0.2 means a pixel’s color can differ by up to 20% to still be considered a match.

You can set these options per-assertion or globally in `playwright.config.ts`. Per-assertion configuration is useful when you need custom tolerances for specific screenshots.

Let’s say we set the `maxDiffPixels` option to a very high value while testing the buggy site. That way, Playwright won’t complain about the pixel differences:
```Typescript
import { test, expect } from '@playwright/test';
test('Homepage should look the same', async ({ page }) => {
 await page.goto('https://with-bugs.practicesoftwaretesting.com/
 await expect(page).toHaveScreenshot('homepage.png', {
 maxDiffPixels: 10000, // allow up to 10000 differing pixels
 });
});
```

You can also use global configuration (`playwright.config.ts`) to reduce repetition across tests:

```Typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  expect: {
    toHaveScreenshot: {
      threshold: 0.2,         // 20% pixel ratio difference allowed
      maxDiffPixels: 100      // max pixels allowed to differ
    },
  },
  // other options ...
});
```

This global config applies unless overridden in individual assertions.

Note - 
Don’t forget to include your snapshots in version control. By committing them alongside your code, you create a clear project history that shows when and why visual changes were made. This makes rollbacks and reviews simpler and helps maintain a stable and predictable UI over time.

### Masking dynamic elements
Your page might contain dynamic content such as ads, timestamps, or animations that will always cause screenshot tests to fail. You can mask these elements, telling Playwright to ignore them during the comparison.

The following is an example:
```Typescript
await expect(page).toHaveScreenshot('homepage.png', {

  // Pass an array of locators to mask
  mask: [page.locator('.dynamic-timestamp'), 
         page.locator('.user-avatar')]
});
```

The`{ mask: [...] }` options object customizes how the screenshot is taken. Inside the `mask` array, you can include elements that you want to hide during the screenshot. Playwright will “mask” those elements, so they won’t show up when capturing or comparing the screenshot.

Just keep in mind that everything else on the page still needs to match the
reference image (`homepage.png`) for the test to pass.

Once you’ve mastered capturing and comparing screenshots, the next step is
to make visual testing part of your everyday development process. Manual
testing is helpful during development, but automation is what truly unlocks
the power of visual regression testing.

---

## Automating visual regression workflows

Visual regression testing becomes most powerful when it’s seamlessly integrated into your development and deployment workflows. Automating these tests ensures that any unintended UI changes are caught early, ideally before they ever reach production

The core idea is to make visual testing a standard, automated check, just like unit or integration tests.

### Overview of the automated workflow
Here’s how the automated workflow typically operates within a Git and CI/CD environment:
1. Baseline screenshots: Your project repository contains a set of golden or baseline screenshots. These are the approved, correct versions of your application’s UI components or pages.
2. Developer makes a change: A developer modifies the code (for example, changes a CSS style or refactors a component) and pushes it to a new branch, creating a pull request.
3. CI pipeline triggers: The push automatically triggers a CI pipeline. This pipeline executes a series of jobs, including your Playwright tests.
4. Playwright executes tests: Inside the CI environment, Playwright performs the following steps for each visual test: 
	- It navigates to the specified page or component 
	- It takes a new screenshot 
	- It compares this new screenshot pixel by pixel with the corresponding baseline screenshot stored in the repository
5. Results and feedback:
	- No differences found: If the new screenshots perfectly match the baselines, the test passes. The CI check shows a green checkmark, which signals that the UI is visually unchanged and the pull request is safe to merge from a visual standpoint
	- Differences found: If Playwright detects any visual mismatch, the test fails. The CI check shows a red X. The pipeline generates a report that includes the baseline image, the new (actual) image, and a diff image that highlights the exact differences. This immediately alerts the developer that their change had an unintended visual side effect
6. Review and update:
	- If it’s a bug, you fix the code and push again, re-running the workflow. 
	- If the change is intentional (such as a planned button color change), you run a command locally (`npx playwright test --updatesnapshots`) to update the baseline screenshots, commit these new baselines to their branch, and push. The CI will then run again, and this time the tests will pass because the new baseline matches the new UI

### Example with GitHub Actions
Integrating this into a CI/CD pipeline is straightforward. Here is a simple
example of a GitHub Actions workflow file that automates this process:

```Yaml title=.github/workflows/playwright.yml
# .github/workflows/playwright.yml

name: Playwright Tests

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Node.js
        uses: actions/setup-node@v4
        with:
          node-version: lts/*

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright Browsers
        run: npx playwright install --with-deps

      - name: Run Playwright tests
        run: npx playwright test

      - name: Upload test report
        # This step runs only if tests fail to upload the diffs
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

We’ve already touched on integrating Playwright tests into CI/CD workflows
earlier in Chapter 7, Integrating Workflows with CI/CD Pipelines, but
here’s a quick refresher on the key steps involved in the automation script.

First, there’s the actions/checkout@v4 step. This checks out your code,
including any baseline screenshots, so everything needed for testing is
available in the CI environment.

Next up is npm ci, which installs your project’s dependencies in a clean and
reliable way. This ensures the testing environment is consistent every time
the workflow runs.

Then, the npx playwright install --with-deps command installs all the
necessary browsers and operating system-level dependencies within the CI
runner. This step is essential for making sure there are no rendering
differences between your local machine and the CI system.

After that, we have npx playwright test. This runs your Playwright tests
and automatically enters comparison mode. If any mismatches are found, the
tests will fail, which helps you catch visual regressions early.

Finally, if the tests do fail, actions/upload-artifact@v4 comes into play. It
uploads the Playwright report, including baseline, actual, and diff images, as
an artifact. This way, you can easily download and review the visual
differences directly from the GitHub pull request.

```
Run visual tests early and often (ideally on every pull request). This helps you catch visual bugs before they make it into your main branch and ensures your UI stays consistent throughout development. 
Modern apps often support multiple themes. Visual tests should verify active themes because color/contrast differences can hide or reveal layout issues. You can test themes by doing the following:
- Toggling the UI control
- Setting cookies or localStorage keys that the app reads 
- Using saved storageState 
- Injecting an attribute/CSS before the page loads
  
  Each approach will be decided by the system you are testing and will have different trade-offs. The most realistic is toggling the UI, while storageState is often the most stable for CI.
```

Visual tests are great for catching UI issues, but they can be surprisingly fragile. To get the most out of them and avoid chasing down false positives, it’s important to create a stable, consistent testing setup.

## How to keep visual tests stable and predictable
Visual tests can be a bit picky. They tend to break when even small details in the test setup change. Things such as a different operating system version, screen resolution, or browser engine can cause tests to fail, even if your app is working just fine

These unpredictable failures are often called flaky because they’re inconsistent and tricky to reproduce. One of the best ways to avoid flaky visual tests is to standardize your testing environment. For example, always using the same browser (such as a specific version of Chromium) across all tests helps prevent issues caused by differences in how browsers render pages. Even tiny changes, such as a Chrome update, can alter how fonts, colors, or layouts appear, which might trip up your tests.

If you generate your baseline screenshots (those golden reference images) on a local Windows or Mac machine, they often embed operating systemspecific details or subtle rendering quirks that don’t match up with CI environments, such as GitHub Actions running on Ubuntu.

This can result in a mismatch, where your tests pass locally but fail in CI, or vice versa, even across different browser types. To sidestep this, it’s smart to generate or update your baselines directly in a Docker container that replicates your CI setup, ensuring everything from the operating system to the browser behaves identically (we have covered Docker in more detail in Chapter 7, Integrating Workflows with CI/CD Pipelines).

You can achieve this by running your tests inside an official Playwright Docker image. Start by pulling an image based on Ubuntu, such as `mcr.microsoft.com/playwright:v1.56.1-noble`, for standard setups, or the ARM64 variant for M1 Macs (you can find a list of images at https://mcr.microsoft.com/enus/artifact/mar/playwright/). Then, use a command such as this to mount your project, install dependencies, and update snapshots:

```
docker run --ipc=host --shm-size=1gb --rm --network host -v $(pwd):/work/ -w /work/ -it mcr.microsoft.com/playwright:v1.32.3-focal /bin/bash
```

Once inside the container, run the following:
```
npm ci && npx playwright install --with-deps && npx playwright test --update-snapshots
```
This setup takes snapshots in a Linux environment that matches CI, so you don’t have to worry about those annoying operating system quirks: your visual tests stay consistent. If you’re working with specific browsers or different architectures, just tweak the Docker image as needed. A little effort up front saves you a lot of headaches later.

Another helpful tip is turning off animations and transitions during tests. Things such as fade-ins or sliding menus can make your screenshots inconsistent, especially if the test happens to catch an animation mid-motion. By adding a simple CSS rule like the following, you can make sure everything stays still and fully rendered when screenshots are taken:

```css
* {
  transition: none !important;
  animation: none !important;
}
```

This leads to much more stable and reliable test results. The more predictable you can make your test environment and app behavior, the fewer false alarms you’ll get from your visual tests.

Note - 
```
When dealing with dynamic content such as multi-language applications, text length changes (such as German versus English) can trigger false positives in visual tests. Instead of masking these areas (which might hide real bugs), the best approach is to segment your tests using Playwright projects in your playwright.config.ts file. By creating a specific project for each locale, you generate separate, stable baselines for every language
```

Summary
Visual regression testing is an essential layer of quality assurance that helps ensure your application’s UI stays consistent and reliable even as the code evolves. With Playwright’s built-in tools, capturing and comparing screenshots becomes a straightforward process, whether you’re testing an entire page or a single element.
In this chapter, you learned how to take and compare screenshots, manage acceptable visual differences, and automate these tests within a CI/CD pipeline. By combining these practices with thoughtful test design and stable environments, you can confidently catch unintended UI changes before they reach your users.
As you continue building modern, visually rich applications, visual testing will become a key part of your toolkit, which helps you ship changes faster, with fewer surprises.
In the next chapter, we’ll focus on testing mobile web experiences by simulating devices and handling responsive designs