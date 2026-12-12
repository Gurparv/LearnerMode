# Browser-Agnostic Testing Across Chromium, Firefox, and WebKit

In modern web development, ensuring that your application behaves consistently across all major browsers is no longer optional: it’s essential. In this chapter, we’ll introduce you to Playwright’s browser-agnostic testing capabilities, showing you how to run a single suite of end-to-end tests against all major browsers with zero code duplication. You’ll learn how to define
multiple projects in your Playwright configuration, each customized to a different browser or device profile, and how to launch them in parallel to catch compatibility issues early in your development cycle.

Next, we’ll dive into all the ways you can tweak your browser contexts:
adjusting viewport sizes and user agents, emulating various devices, and
even setting permissions.

 We’ll also cover how to save and reuse storage state for fast test flows, and how to target branded
channels such as Microsoft Edge or Google Chrome when accuracy really
matters.

The chapter is structured into these sections:
1. [[#Configuring Playwright for multi-browser testing]]
2. [[#Handling browser-specific behaviors]]
3. [[#Writing tests for cross-browser compatibility]]
4. [[#Debugging browser-specific test failures]]

## Configuring Playwright for multi-browser testing

f you want to run your Playwright tests on different browsers, such as Chromium, Firefox, and WebKit. Playwright makes it easy with a feature called `projects`.
By setting up projects in your config file, you can define which browser to use, along with
any custom settings such as viewport size, device emulation, or specific test
options. Playwright then takes care of running your tests in parallel across all the configured browsers.

### Running tests with Playwright projects
A project defines the following: 
- Which browser engine to use (`browserName: 'chromium', 'firefox', or 'webkit'`) 
- Browser-specific options and arguments 
- Device emulation (such as viewport size, user agent, and touch support) 
- Other configuration options specific to that project (such as `baseURL`, `use` options such as `storageState`, etc.)

**Playwright Test** will then run tests in parallel using worker processes
These workers will pick up test files to execute based on the configured projects. Within the `playwright.config.ts` file, you’ll find a `projects` array. This is where you define the different browser configurations you want to run your tests against.

The following is an example of a `playwright.config.ts` file showing a basic multi-browser configuration:
```Typescript title=playwright.config.ts
projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },

    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },

    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
  ],
```

Let’s take a closer look at the `projects` array:
`name`: This is a descriptive name for this project, which will be used in the test reports to identify which browser the tests ran on.
`use`: This object contains configuration options specific to this project. Playwright provides preconfigured device emulations in the `devices` object. By using the spread syntax (`...`), you inherit all the default settings for a desktop version of each browser (such as viewport size, user agent, etc.)

You can further customize how each browser is launched by adding more options within the `use` object of each project.

### Customizing browser launch options
Within the `use` object of each project in your `playwright.config.ts` file, you can add various options that Playwright will pass along when it launches the browser. You can specify a different viewport size, user agent, or even pass command-line arguments to the browser.

Here are some common and useful options.
1.`userAgent` - By default, Playwright uses the real user agent of the browser it launches, but you can simulate different devices or browsers by overriding the user agent string. This is useful for testing how your site behaves across platforms

example given below:
```Typescript title=playwright.config.ts
// userAgent
{
  name: 'webkit-ipad',
  use: {
    ...devices['Desktop Safari'],
    userAgent: 'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:138.0) Gecko/20100101 Firefox/138.0',
  },
},
```
Note that user agent spoofing alone doesn’t change browser engine behavior. If you spoof Firefox’s user agent while running Safari, you’re still using Safari’s rendering engine. To simulate a device such as an iPhone or Galaxy, use predefined devices in Playwright (such as `devices['iPhone 16 Pro'])`, which we’ll discuss later in this chapter.

2.`deviceScaleFactor` - This option sets the device scale factor, which is important for testing on high-DPI screens. By default, it’s set to `1`.
Here is an example
```Typescript title=playwright.config.ts
// deviceScaleFactor
{
  name: 'chromium-high-dpi',
  use: {
    ...devices['Desktop Chrome'],
    viewport: { width: 1280, height: 720 },
    deviceScaleFactor: 2,
  },
},
```

Setting a value of 2 means that one device-independent pixel equals two physical pixels in both width and height. In other words, the browser will display content at double the pixel density of a standard screen (where `deviceScaleFactor` would be `1`). This helps websites and web apps look crisp and clear on high-resolution displays, since they can adjust images and styles based on the screen’s pixel density. By using `deviceScaleFactor: 2`, you’re telling Playwright to mimic a high-DPI environment.

3.`viewport` - This option allows you to set the initial viewport size of the browser window. This is essential for responsive design testing.

```Typescript title=playwright.config.ts
// viewport
{
  name: 'chromium-large',
  use: {
    ...devices['Desktop Chrome'],
    viewport: { width: 1920, height: 1080 },
  },
},
{
  name: 'firefox-mobile',
  use: {
    ...devices['Desktop Firefox'],
    viewport: { width: 375, height: 667 },
  },
},
```

4.`isMobile`- 

```Typescript title="playwright.config.ts"
// userAgent
{
  name: 'webkit-ipad',
  use: {
    ...devices['Desktop Safari'],
    userAgent: 'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:138.0) Gecko/20100101 Firefox/138.0',
  },
},

// deviceScaleFactor
{
  name: 'chromium-high-dpi',
  use: {
    ...devices['Desktop Chrome'],
    viewport: { width: 1280, height: 720 },
    deviceScaleFactor: 2,
  },
},

// viewport
{
  name: 'chromium-large',
  use: {
    ...devices['Desktop Chrome'],
    viewport: { width: 1920, height: 1080 },
  },
},
{
  name: 'firefox-mobile',
  use: {
    ...devices['Desktop Firefox'],
    viewport: { width: 375, height: 667 },
  },
},


// isMobile
{
  name: 'chromium-mobile-only',
  use: {
    ...devices['Desktop Chrome'],
    viewport: { width: 390, height: 844 },
    isMobile: true,
  },
},

// javaScriptEnabled
{
  name: 'chromium-no-js',
  use: {
    ...devices['Desktop Chrome'],
    javaScriptEnabled: false,
  },
},

// ignoreHTTPSErrors
{
  name: 'chromium-ignore-https',
  use: {
    ...devices['Desktop Chrome'],
    ignoreHTTPSErrors: true,
  },
},

// proxy
{
  name: 'chromium-with-proxy',
  use: {
    ...devices['Desktop Chrome'],
    proxy: {
      server: 'http://username:password@yourproxy.com:8080',
    },
  },
},

// permissions: granting geolocation permission
{
  name: 'chromium-with-location',
  use: {
    ...devices['Desktop Chrome'],
    permissions: ['geolocation'], // Grants geolocation permission
  },
}

// permissions: blocking all permissions
{
  name: 'chromium-no-camera',
  use: {
    ...devices['Desktop Chrome'],
    permissions: [], // Blocks all permissions
  },
}

// storageState
// Open a page and perform login. Then save storage state to a file:
// await context.storageState({ path: 'logged_in_state.json' });
// Now you can reference that file in your playwright.config.ts project config:
{
  name: 'chromium-logged-in',
  use: {
    ...devices['Desktop Chrome'],
    storageState: 'logged_in_state.json', // Path to a saved file
  },
},

// Browser-Specific Channels for Branded Browsers
{
  name: 'edge-stable',
  use: {
    ...devices['Desktop Edge'],
    channel: 'msedge', // Stable channel
  },
},
{
  name: 'chrome-beta',
  use: {
    ...devices['Desktop Chrome'],
    channel: 'chrome-beta', // Beta channel
  },
}
```