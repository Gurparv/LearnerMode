# Testing Mobile Web Experiences

In this chapter, we’ll explore how easy Playwright makes it to test your site on mobile devices, even if you don’t have any actual phones or tablets lying around. You’ll learn how to use built-in device presets, create your own custom setups, and simulate real-world conditions such as slow network speeds, different locations, and screen rotations.

We’ll also cover how to test mobile-specific interactions such as taps, and show you how to debug when things don’t go quite as expected. By the end, you’ll be well-equipped to make sure your app works beautifully for every user, no matter what device they’re using

As such, we will cover the following topics in the chapter: 
1. [[#Understanding emulation versus real devices]] 
2. [[#Configuring Playwright for mobile emulation]] 
3. [[#Simulating real-world scenarios with Playwright emulations]] 
4. [[#Debugging mobile-specific issues]] 
5. [[#Common mobile-specific issues and solutions]]

## Understanding emulation versus real devices
Before diving into this chapter, it’s important to understand the environment you’re testing in. There are two main ways to test mobile experiences with Playwright:
1. Mobile emulation: This is Playwright’s default and most common approach. It uses desktop versions of Chrome, Firefox, and WebKit to simulate the properties of a mobile device, including its viewport size, user agent, touch capabilities, and device scale factor. Emulation is fast, cheap, and excellent for catching layout, CSS, and responsive design issues
2. Real devices: For issues related to specific hardware, OS-level integrations, or carrier networks, testing on real physical devices is necessary. Playwright can connect to the Chrome browser on an Android device via the Android Debug Bridge (ADB) or run tests against mobile browser farms in the cloud. However, for most day-to- day debugging of web application behavior, emulation is your first line of defense.

In this chapter, we focus on debugging within Playwright’s emulation context, as this is where you’ll spend most of your development time

## Configuring Playwright for mobile emulation
One of the best things about Playwright is how easy it makes mobile testing. It comes with a built-in library of device descriptors, which are basically ready-to-go profiles for popular devices, including iPhones, Android phones, iPads, and more.

These profiles are pre-configured with all the details you’d need to simulate a real mobile device: screen size, user agent, touch support, and even the device’s scale factor. It’s a quick way to see how your site will look and behave on devices without needing the physical hardware.

### Using built-in device descriptors
To use one of these device profiles, you can simply import the devices object from the Playwright library. When you create a new browser context, you can spread the properties of a specific device descriptor from the devices object. This configures the new context with all the relevant settings for that device.

Let’s walk through an example using the 'iPhone 15 Pro Max' descriptor to test how your layout looks on that device
```Typescript title=example.test.ts
import { test, expect, devices } from '@playwright/test';

test.describe('Responsive layout on mobile', () => {
  test('should display the mobile navigation menu on iPhone 13 Pro', async ({ browser }) => {

    const iPhone15 = devices['iPhone 15'];

    // Create a new browser context with iPhone 15 settings
    const context = await browser.newContext({
      ...iPhone15,
    });
    const page = await context.newPage();

    await page.goto('https://github.com');

    const mobileMenuButton = page.getByRole('button', { name: 'Toggle navigation' });
    await expect(mobileMenuButton).toBeVisible();

    // Clean up the context
    await context.close();
  });
});
```
In this example, we import the `devices` object from the playwright library. We then access the 'iPhone 15 Pro Max' descriptor and spread its properties into the `newContext()` method. This single line of code configures the browser context to behave like an iPhone, with the right user agent and viewport settings included:

![[Pasted image 20261216112750.png]]

You can also choose from other devices (such as Pixel 5, Galaxy S9+, iPad Pro 11, etc.). To see the list of built-in emulated devices, you can use the following:
```Typescript
import { devices } from 'playwright'; 
console.log(Object.keys(devices));
```

### Using a Playwright configuration file
You can also specify a device in your Playwright configuration file (playwright.config.ts) using the projects section. This creates a dedicated testing project for that device. For example, to run tests on a Pixel 5 and an iPhone 12, your config would look something like this:

```Typescript title=playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  projects: [
    {
      name: 'Mobile Chrome',
      use: {
        ...devices['Pixel 5'],
      },
    },
    {
      name: 'Mobile Safari',
      use: {
        ...devices['iPhone 12'],
      },
    },
  ],
});
```

In the first project, `use: { ...devices['Pixel 5'] }` pulls in the predefined
settings for a Pixel 5 from the devices object. The spread operator (`...`)
unpacks all the device-specific settings, such as the viewport size (393 x 851
for Pixel 5) and the browser’s user agent, so Playwright can emulate that
device exactly.
Similarly, the second project uses the settings for an iPhone 12, which would
include details like its smaller viewport (390 x 844) and Mobile Safari’s user
agent.

### Customizing viewport and device properties

While device descriptors are convenient, you might need to test a specific screen size or a custom device configuration that isn’t included in Playwright’s default list. In such cases, you can manually configure the viewport and other device properties.
With the `newContext()` method, you have several options to fine-tune your emulation settings. For mobile testing, the most commonly used properties include the following:
- `viewport`: An object that specifies the width and height of the browser’s viewport in pixels.
- deviceScaleFactor: The device’s pixel density. For example, a Retina display would have a deviceScaleFactor of 2.
- isMobile: A Boolean that, when set to true, enables touch events and ensures the meta-viewport tag is respected. 
- userAgent: A string that identifies the browser and device to the web server.

You’ve already seen these properties in action back in Chapter 3, Browser-Agnostic Testing Across Chromium, Firefox, and WebKit. As a quick refresher, here’s an example of how to set up a custom mobile device configuration:
```Typescript 
import { test } from '@playwright/test';

test('Custom mobile emulation test', async ({ browser }) => {
  const context = await browser.newContext({
    viewport: { width: 375, height: 667 },
    deviceScaleFactor: 2,
    isMobile: true,
    userAgent: 'Mozilla/5.0 (iPhone; CPU iPhone OS 13_5 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.1.1 Mobile/15E148 Safari/604.1',
  });

  const page = await context.newPage();

  // This test's purpose is only to generate a screenshot using 
  // a custom mobile emulation setup.
  await page.goto('https://www.whatsmybrowser.org');
  await page.screenshot({ path: 'custom-mobile-emulation.png' });

  await context.close(); // closes all pages as well
});
```

This script simulates browsing from an iPhone by customizing the browser context with specific mobile-like settings. It sets the viewport size, device pixel ratio, and user agent string to match those of an iPhone running iOS 13.5. These parameters help the target website (in this case, `whatsmybrowser.org`) think that the visit is coming from a real mobile device.

![[Pasted image 20261216113409.png]]

The test wraps up by closing the browser context, cleaning up any open tabs and resources. This kind of test is handy when you want to verify responsive behavior or browser detection logic for mobile users.

Note - For accurate emulation, use the full device descriptor instead of tweaking individual settings one by one, as websites may respond to user agents or other settings beyond just viewport size. Opt for custom descriptors when testing specific or unsupported devices.

### Testing responsive layouts across devices
Running the same functional test across multiple viewports can lead to code duplication. A better approach is to parameterize your tests or create a loop that runs the same set of assertions for different screen sizes

Here is an example of how you can write a single test that verifies a feature across a range of defined viewports:
```Typescript title=example.test.ts
import { test, expect } from '@playwright/test';

const viewports = [
  { name: 'Mobile', width: 390, height: 844 },
  { name: 'Tablet', width: 768, height: 1024 },
  { name: 'Desktop', width: 1920, height: 1080 },
];

for (const viewport of viewports) {
  test(`should render correctly on ${viewport.name}`, async ({ page }) => {
    await page.setViewportSize({ 
      width: viewport.width, 
      height: viewport.height 
    });
    await page.goto('https://www.whatsmybrowser.org/');
    await expect(page).toHaveScreenshot({ fullPage: true });
  });
}
```

This looping strategy keeps your test code DRY (short for Don’t Repeat Yourself) and makes it easy to add or remove viewports from your test suite as your requirements evolve.

Here, we’re using the `toHaveScreenshot()` method instead of the `screenshot()` method from the earlier example. `screenshot()` captures a screenshot manually and saves it to a specific file path you choose. It happens immediately when that line runs.

`toHaveScreenshot()`, on the other hand, is an assertion: it checks that the current page’s visual output matches a previously stored baseline screenshot. Playwright also handles where that baseline lives, and the `fullPage: true` option tells it to capture the entire scrollable page for comparison.

### Using projects with tags
Instead of just running tests against default browsers, we can define specific visual projects that override the viewport settings. This setup allows us to separate our standard functional tests from our heavier visual regression tests.

We use two key Playwright concepts to achieve this:
1. Projects: In the playwright.config.ts file, projects allow us to define different environments under one roof
2. Tags: We use tags such as @visual to mark specific tests, and then tell our projects to exclusively run (or ignore) tests with those marks.

Here is the configuration setup:
```Typescript
// playwright.config.ts
export default defineConfig({
  // ... other global config options ...
  projects: [
    // Standard Functional Project
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
      },
      // IMPORTANT: Set standard projects to ignore visual tests
      grepInvert: /@visual/,
    },

    // Visual Regression Projects
    // These projects exist ONLY to run tests tagged with @visual
    {
      name: 'visual-mobile',
      use: {
        viewport: { width: 390, height: 844 },
      },
      // Only run tests matching this tag
      grep: /@visual/,
    },
    {
      name: 'visual-tablet',
      use: {
        viewport: { width: 768, height: 1024 },
      },
      grep: /@visual/,
    },
    {
      name: 'visual-desktop',
      use: {
        viewport: { width: 1920, height: 1080 },
      },
      grep: /@visual/,
    },
  ],
});
```

The three `visual-*` projects will only execute tests that contain the string `@visual` in their title or description. The `grepInvert: /@visual/` property tells our default `chromium` project to skip any test tagged as visual. This prevents double-testing and keeps your fast functional tests separate from slower visual ones.

Now that the configuration is handling the where and how big, the test file itself can be simple:
```Typescript title=example.test.ts

// tests/visual.spec.ts
import { test, expect } from '@playwright/test';

// The @visual tag connects this block to the projects in the config.
test.describe('Visual regression @visual', () => {

  test('homepage should look correct', async ({ page }) => {
    await page.goto('https://www.whatsmybrowser.org/');
    await expect(page).toHaveScreenshot({ fullPage: true });
  });
});
```

By adding `@visual` to the `test.describe()` block, every test inside it inherits that tag. When this single test runs, Playwright essentially clones it three times. It runs once disguised as a phone, once as a tablet, and once as a 1080p desktop browser, taking a full-page screenshot for each.

Modern users don’t browse the web in perfect lab conditions: they’re on spotty coffee shop Wi-Fi, traveling across time zones, and switching between devices on the fly. Testing for that kind of chaos is where Playwright’s emulation tools shine.

## Simulating real-world scenarios with Playwright emulations

When testing web applications, you want to make sure they hold up in the messy, unpredictable real world. Fortunately, Playwright’s emulation features let you recreate these scenarios without leaving your desk. 
In this section, we’ll dive into how you can use Playwright to mimic network conditions, geolocation, and device orientation to ensure your app delivers a seamless experience, no matter the circumstances.

### Emulating network conditions
Playwright allows you to emulate different network conditions. The following script will use the Chrome DevTools Protocol (CDP) to throttle the network. This method gives you fine-grained control, but it only works with Chromium-based browsers such as Google Chrome and Microsoft Edge. Browsers such as Safari (WebKit) or Firefox don’t support CDP, so if you try this there, it won’t work.

It’s a good idea to add a `skip` condition in your tests when using CDP. This way, tests that aren’t compatible will be automatically bypassed. Here’s an example.
```Typescript
import { test, expect } from '@playwright/test';

// Define the network conditions for a slow 3G connection
const slow3G = {
  downloadThroughput: 500 * 1024 / 8, // 500 kbps
  uploadThroughput: 500 * 1024 / 8,   // 500 kbps
  latency: 400, // 400ms
  offline: false,
};

test.describe('Emulate Slow Network Conditions', () => {
  // This test is specifically for Chromium as it uses the CDP session.
  // You can also define a custom project in your config so the tests 
  // run only in Chromium.
  test.skip(
    ({ browserName }) => browserName !== 'chromium',
    'This feature is currently only supported on Chromium.'
  );

  test('should emulate a slow 3G connection', async ({ page }) => {
    const client = await page.context().newCDPSession(page);
    await client.send('Network.emulateNetworkConditions', slow3G);

    console.log('Slow 3G network conditions have been enabled.');

    // Navigate to a website. The loading time will be noticeably
    // longer due to the emulated network conditions.
    const startTime = Date.now();
    await page.goto('https://playwright.dev');
    const loadTime = Date.now() - startTime;

    console.log(`Page loaded in ${loadTime}ms under slow 3G conditions.`);

    // You can now perform your tests as usual.
    // All subsequent network requests on this page will be throttled.
    await expect(page).toHaveTitle(/Playwright/);

    // You can also disable the emulation if needed by setting the 
    // values back to default (or 0 for no throttling).
    await client.send('Network.emulateNetworkConditions', {
      offline: false,
      latency: 0,
      downloadThroughput: -1, // -1 disables throttling
      uploadThroughput: -1,   // -1 disables throttling
    });

    console.log('Network emulation has been disabled.');
  });
});
```

This code checks how your website handles slower or unreliable internet connections, something that happens more often than we’d like in real life. By intentionally slowing down the network, you can see whether your site still loads quickly, if images are properly optimized, and whether any features start acting up when the connection isn’t great.

The core of the script works by using the CDP. We first define the characteristics of a slow 3G network, including low download/upload speeds and high latency. Then we establish a CDP session with the browser and send a command (`Network.emulateNetworkConditions`) to tell the browser to throttle its network capabilities according to those predefined settings.

Once throttling kicks in, the script heads over to https://playwright.dev and tracks how long the page takes to load. Unsurprisingly, it’ll be slower than usual, which helps see how your site performs under pressure. When the test wraps up, the script turns off the network emulation and gets everything back to normal.

### Emulating geolocation
When developing applications that rely on location data, it’s useful to test how they behave in different geographic scenarios. Playwright lets you emulate geolocation within a browser context, which makes it easy to simulate being anywhere in the world.

Here’s an example:
```Typescript
import { test, expect, devices } from '@playwright/test';

test.use({
  ...devices['Pixel 5'],  // Emulate a Pixel 5 device
  geolocation: {
    latitude: 41.889938,  // Mock latitude (Rome, Italy)
    longitude: 12.492507  // Mock longitude (Rome, Italy)
  },
  permissions: ['geolocation'],
});

test('should mock @geolocation to Rome on Pixel 5', async ({ page }) => {

  await page.goto('https://www.openstreetmap.org/');

  // Click the locator button 
  await page.getByRole('button', { name: /Show My Location/i }).click();

  // Wait for URL to contain Rome coordinates 
  await expect(page).toHaveURL(/41\.88/);
});
```

This example creates a browser context for a Pixel 5 device and sets a specific geolocation with a latitude of `41.889938` and a longitude of `12.492507` (which points roughly to Rome, Italy).

It also grants the browser permission to access geolocation data. This emulation is useful for testing location-based features, such as showing nearby restaurants or tailoring content based on a user’s location.

### Emulating device orientation
This is useful for testing how your website or app responds to different screen orientations. For example, does the layout adjust correctly when a user rotates their phone?

Normally, you emulate a device in portrait mode like this:
```Typescript
const context = await browser.newContext({
  ...devices['iPhone 12'],
  screen: {
    width: 390,  // Portrait width
    height: 844  // Portrait height
  }
});
```

If you want to emulate landscape mode, you’d swap the width and height:
```Typescript
const context = await browser.newContext({
  ...devices['iPhone 12'],
  screen: {
    width: 844,  // Landscape width
    height: 390  // Landscape height
  }
});
```

By combining these tools, Playwright makes it easier to catch issues early and deliver a polished experience.

### Emulating tap gestures
A large portion of your users will interact with your application on a touchscreen. This means your testing strategy must go beyond simple clicks and keyboard inputs. You need to validate that touch-based interactions may trigger different code paths than traditional mouse events. And if they’re not tested properly, you risk frustrating a portion of your audience.

The most fundamental touch gesture is the tap, which is the mobile equivalent of a click. While `page.click()` often works on mobile-emulated pages, the dedicated `page.tap()` method is more explicit and reliable for simulating a true touch interaction. It finds an element and taps it in the center.

Here’s an example:
```Typescript
import { test, expect, devices } from '@playwright/test';

// Use a built-in mobile device
const iPhone15 = devices['iPhone 15'];

test.use({
  ...iPhone15,
  viewport: iPhone15.viewport,
  userAgent: iPhone15.userAgent,
});

test('Wikipedia search field interaction on mobile', async ({ page }) => {
  // Navigate to Wikipedia
  await page.goto('https://www.wikipedia.org/');

  // Tap the search input field
  await page.tap('input[name="search"]');

  // Type something
  await page.fill('input[name="search"]', 'Playwright');

  // Tap the search button
  await page.tap('button[type="submit"]');

  // Assert that a new page loads
  await expect(page).toHaveURL(/.*Playwright.*/);
});
```

This test ensures that the search field works correctly in a mobile environment. It sets the viewport and user agent to match iPhone 15, navigates to Wikipedia’s homepage, taps the search input, enters the `Playwright` query, taps the submit button, and then verifies that the browser navigates to a results page whose URL contains the search term. By tapping elements instead of clicking, the test better reflects how people actually use touchscreens.

Even the most carefully written mobile tests can hit unexpected snags. These quirks can be tricky to reproduce and diagnose without the right approach. Next up, we’ll dive into how to tackle tricky mobile-specific bugs.

## Debugging mobile-specific issues

### Exploring tools for debugging mobile-specific issues
When targeting mobile devices, the process introduces unique challenges, from varying viewports and touch interactions to network inconsistencies. Fortunately, Playwright is packed with great tools designed to make debugging mobile web apps a more manageable process.

#### The Trace Viewer
The Trace Viewer is one of Playwright’s most useful debugging tools, especially handy when working with mobile tests. It gives you a detailed snapshot of your entire test run, which makes it helpful for tracking down issues that show up in headless mode or on a CI/CD pipeline. 

To use it, you’ll need to enable tracing in your `playwright.config.ts` file. A good tip is to turn it on only for the first retry of a failed test. That way, you get the debugging info you need without cluttering your logs from successful runs:
```Typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  // ... other configs
  use: {
    trace: 'on-first-retry', // 'on', 'off', 'retain-on-failure'
  },
});
```
After a test fails and is retried, a `trace.zip` file will be saved in your test output directory. To view it, simply run the following:
```
npx playwright show-trace path\to\trace.zip
```

This opens a rich web application that lets you scrub through the test’s timeline. For each action, you get the following:

- Action details: The exact locator, timings, and logs for each step. 
- DOM snapshots: A “before” and “after” snapshot of the DOM for every action. You can fully inspect the HTML and CSS as it existed at that exact moment. This is awesome for understanding why an element was not visible or clickable. 
- Console logs: Any messages logged to the browser console. 
- Network requests: A complete log of all network activity, which is important for debugging assets that fail to load or API calls that return errors on mobile. 
- Source code: The corresponding line in your test script is highlighted.

The Trace Viewer’s visual timeline makes it very easy to spot when a mobile layout shifts unexpectedly or when an animation hides an element you’re trying to interact with.

Note- You can find a deeper look at Trace Viewer in Chapter 6, Test Parallelization and Performance Optimization.

#### The Playwright Inspector 
The Inspector is a GUI tool that lets you step through your test execution line by line. It’s the best tool for live debugging when a test isn’t behaving as expected. You can launch it by running the `test` command with the `--debug` flag, like this:
```
npx playwright test --debug
```

When you run this, Playwright will open a browser window alongside the Inspector window. The test execution is paused at the first line, allowing you to do the following:

- Step over: Execute the current line and move to the next. 
- Resume: Continue running the test until the next breakpoint or the end. 
- Explore selectors: Use the Pick Locator tool to hover over elements in the browser and see the recommended Playwright locator for it. This is invaluable for fixing broken or unreliable selectors. 
- See the DOM in action: Watch as your script interacts with the page, helping you spot timing issues or unexpected pop-ups that only appear on smaller viewports.

Note - We covered the Playwright Inspector in more detail back in Chapter 8, Headless Testing and Debugging.

#### The page.pause() method
For a quick in-the-moment debugging session, you can insert await page.pause() directly into your test script.

Here’s an example:
```Typescript
import { test, expect, devices } from '@playwright/test';

test('Google autocomplete shows suggestions', async ({ browser }) => {
  const iPhone15PM = devices['iPhone 15 Pro Max'];

  const context = await browser.newContext({
    ... iPhone15PM ,
  });
  const page = await context.newPage();
    
  await page.goto('https://www.google.com');

  // Type a query into the search box
  const searchBox = await page.getByRole('textbox');
  await searchBox.fill('playwright');

  // Pause execution here to inspect the page state
  await page.pause();

  const suggestions = page.locator('ul[role="listbox"] li');
  await expect(suggestions.first()).toBeVisible();

  // Check that at least one suggestion contains "playwright"
  const suggestionTexts = await suggestions.allTextContents();
  expect(suggestionTexts.some(text => text.toLowerCase().includes('playwright'))).toBeTruthy();
  
  // Clean up the context
  await context.close();
});
```

When Playwright hits `page.pause()`, it puts the script on hold and brings up a handy interactive window where you can poke around the browser.
![[Pasted image 20261216121822.png]]

You can click around the page, inspect elements, or even run some code to see what’s going on. The script will remain suspended until you’re ready to hit Resume and let it keep going. 

Playwright shines in mimicking mobile environments, but there are some common issues you might run into

## Common mobile-specific issues and solutions

When you shift from desktop testing to mobile simulation, the game changes a bit. Mobile devices bring their own quirks: tiny screens, touch-only interactions, stricter performance budgets, and browsers that don’t always play by desktop rules. Playwright can handle these challenges well, but knowing what to expect (and how to fix it) will save you from a lot of “why isn’t this working?” moments.

### Handling touch events
Mobile devices rely on gestures such as taps, swipes, or pinches, which don’t exist in desktop testing. As we learned in this chapter, Playwright supports touch events through methods such as `page.touchscreen.tap()`, but you might find that a click doesn’t trigger the same behavior as a tap in a mobile test.

This can happen if a web application has event listeners specifically tied to touch events (such as `touchstart` and `touchend`) that don’t respond to mouse events or if the application’s logic differentiates between touch and click handlers. For example, a button might have a `touchstart` listener for mobile users but rely on a `click` listener for desktop, and triggering one might not fire the other. This is a real issue in cross-device testing.

If the tap fails, inspect the element’s event listeners in the browser’s dev tools to confirm it’s wired up for touch. Sometimes, you’ll need to dispatch a sequence of touch events (such as `touchstart` and `touchend`) manually using the `page.evaluate()` method to simulate more complex gestures.

For swipes, Playwright doesn’t have a direct swipe API, but you can simulate it by combining `touchstart, touchmove, and touchend`. This can get tricky, so test thoroughly and consider libraries such as Playwright’s `dragTo` for simpler drag-like interactions.
(see https://playwright.dev/docs/input#drag-and-drop).

Note -
Before interacting with an element that you suspect is offscreen, you can explicitly scroll it into view using the `scrollIntoViewIfNeeded()` method. Here’s an example: await `page.locator('#myelement').scrollIntoViewIfNeeded();`
Note that this method has limited browser support, and may change or be removed in the future (see http://mdn.io/scrollIntoViewIfNeeded). If the element is consistently off-screen, it’s safer to rely on the widely supported `scrollIntoView()` method instead.

### Managing viewport and orientation issues
Mobile browsers can be a bit tricky when it comes to viewport sizes and orientation changes. A common issue is that elements may appear off-screen or behave differently in portrait versus landscape mode. While Playwright’s device emulation helps with setting the viewport size, you’ll still want to test orientation changes manually when needed.

You can update the page to switch orientations:
```Typescript
// iPhone 15 landscape
await page.setViewportSize({ width: 852, height: 393 }); 
```

If you notice elements not responding, try using `page.locator()` along with `waitFor()` to make sure they’re visible and ready before interacting.

Here’s an example:
```Typescript
await page.locator('#submit-button').waitFor({ state: 'visible' });
await page.locator('#submit-button').tap();
```

This helps prevent flaky tests when elements load slowly or are initially offscreen
Also, keep an eye out for mobile-specific CSS such as `position: fixed` or `overflow: hidden`, as they can interfere with scrolling. To test scroll behavior, you can use `mouse.wheel()` or simulate touch scrolling with `page.evaluate()`

Note - Turning on `isMobile` can also make a site load different layouts, elements, or even completely different content than the desktop version. That means your tests could behave in unexpected ways. So, double-check that the page is showing up the way you expect.

### Dealing with mobile pop-ups and dialogs
On mobile, pop-ups can show up in a few different ways. The simplest ones are the built-in browser dialogs, such as JavaScript’s alert(), confirm(), or prompt(). These usually look like native system pop-ups, styled to match the phone’s operating system, so they might look slightly different on iOS versus Android.

Then there are custom pop-ups made with HTML, CSS, and JavaScript. These are often used for things such as cookie consent notices, login forms, or promotional banners. On mobile, they often depend on touch gestures such as tapping outside the dialog or swiping to close them

Also, some web apps trigger system-level permission pop-ups, such as when asking for your location or to send notifications. These also look and behave differently depending on the browser and mobile OS. Mobile screens are smaller, so pop-ups can easily cover important content or act unpredictably if the viewport isn’t managed properly. While Playwright’s mobile emulation is helpful, it’s still important to keep these differences in mind to avoid flaky tests. 

Playwright makes handling browser-native dialogs (such as alerts, confirms, and prompts) pretty straightforward using the `page.on('dialog', ...)` event listener. When one of these JavaScript dialogs appears, Playwright can catch it for you. From there, you can inspect things such as the dialog’s type, message, or default value and either accept or dismiss it programmatically.

![[Pasted image 20261216123845.png]]

Note -For a practical example of working with browser-native alerts and confirmation dialogs, see Chapter 2, Advanced Selectors and Handling Dynamic Content.

Now, things get a bit more complex when you’re dealing with custom popups. Many mobile websites use modals built with HTML and CSS instead of native dialogs to create a more customized experience. These modals might need a tap on a Close button, a swipe down, or even a tap outside the modal to dismiss them. Since these aren’t browser-native dialogs, Playwright’s dialog event won’t catch them: they’re just regular DOM elements. That means if your script tries to interact with something hidden behind a modal, it might fail.

To handle this, you’ll want to inspect the modal’s DOM structure and use Playwright’s `page.locator()` and touch-specific actions to interact with it.

For example, if a site shows a cookie consent banner with a Got it button, you could tap it like this:
```Typescript
await page.locator('#cookie-consent-accept').waitFor({ state: 'visible' });
await page.touchscreen.tap('#cookie-consent-accept');
```

Using `waitFor()` makes sure the modal is fully visible before you try to tap it. This is especially important on mobile, where things can take a bit longer to load due to network speed or rendering time.

If the modal doesn’t have a dedicated close button (such as if it closes when you tap outside of it), you can mimic that by tapping somewhere outside the modal, like this:
```Typescript
await page.touchscreen.tap(10, 10); // Taps near the top-left corner
```

This assumes the top-left corner isn’t covered by the modal, so double-check your page layout first.

### System-level permissions dialogs

Mobile web apps often trigger system-level permissions dialogs, such as requests for geolocation, camera access, or notifications. These are browserspecific and can vary between mobile OSes. Playwright lets you predefine permissions in the context (or in the Playwright config) to avoid these dialogs altogether:

```Typescript
const context = await browser.newContext({
  ...devices['iPhone 13'],
  permissions: { 'geolocation': 'grant', 'notifications': 'deny' },
});
```

This grants geolocation access and denies notifications, so the dialogs won’t appear during testing. If you need to test the dialog itself, you can allow it to appear and handle it as a native dialog (if it’s implemented that way) or as a custom modal. Although the examples in this chapter use built-in permissions (such as allowing access to geolocation) to keep things simple, it’s good to remember that not every browser shows permission prompts as native system dialogs. Some display them directly on the page instead. In real testing, you don’t want to skip these custom flows. Users will run into them, and your automated tests should be ready to recognize and handle them.

### Addressing mobile performance challenges

Mobile devices just don’t have the same horsepower as desktops: slower processors, less memory, and spotty network connections. This can lead to all sorts of problems, such as pages that take forever to load or animations that stutter and jerk.

Playwright has some handy tools to help you out here. For example, you can use `context.setOffline()` or `context.route()` to simulate things such as a slow 3G connection or even no internet at all. That’s great for seeing how your app holds up when the network’s not cooperating. But here’s the catch: these simulations don’t always tell the whole story. A page might seem fine in your tests but still choke on a real phone because of something such as limited memory or other device-specific quirks that an emulator just can’t mimic.

To get a more accurate sense of performance, Playwright’s trace viewer is a lifesaver. You can spot things such as a large image slowing down the load time or some heavy JavaScript hogging resources.

Honestly, nothing beats testing on actual devices when you can. Real phones will show you problems such as thermal throttling or memory limits that emulators might gloss over. By mixing Playwright’s simulation tools, Trace Viewer insights, and real-device testing, you’ll be in a much better spot to make sure your app runs smoothly for mobile users, no matter how tough the conditions get.

### Summary

In this chapter, we built on what we already knew about testing across different browsers and saw just how easy Playwright makes it to emulate mobile devices. You learned how to set up these emulations, whether you’re coding them directly or using a config file, and even how to tweak settings for a specific device. 

We also got into simulating real-world situations, such as faking slow internet, pretending to be in a different location, and even flipping your phone around. Plus, we covered how important it is to handle mobile gestures such as taps so your tests really act like a human user. 

When things went wrong (because they always do), we checked out Playwright’s great debugging tools, such as the Trace Viewer and the Inspector, and how `page.pause()` can be a lifesaver for quick checks. Finally, we looked at common mobile headaches, such as weird touch events, slow performance, screen layout issues, and annoying pop-ups, with some practical fixes. 

By now, you should feel pretty confident writing solid, reliable mobile tests with Playwright. This means your web apps will look and feel great, no matter what device or situation your users are in. 

In the next chapter, we will explore testing form interactions, including inputs, validations, and specialized fields, to ensure robust handling of user inputs.

