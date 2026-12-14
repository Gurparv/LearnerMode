In this chapter, we will see how to use device definitions and make our own to mimic the characteristics of real-life phones, computers, or TVs. We will also change the testing environment with locale and timezone, and travel through space and time!

My favorite mocking features give the ability to read, modify, or replace network requests. They give full control of what is retrieved from APIs. Finally, we will use advanced techniques to get even more control on the application under test and the Chromium browser itself.

To me, mocking and emulation are the sides of the same coin. They are both tools that will ultimately give you more in control of your application and its environment during testing. Let’s start with emulating devices.

## Device Emulation

Nowadays, the web is not only used on desktop computers but also on mobile phones, tablets, connected TVs… Often the user interface of our applications will adapt to these different devices, sometimes with big changes in terms of usability. Emulation helps to represent these different machines in our tests.

What defines a mobile device is the inconsistency. It’s usually a device with a touch screen, less power than a computer, with network. It may or may not have a physical keyboard. The screens come in all kinds of shapes and sizes. The network can be excellent 5G, Wi-Fi, or 3G with huge latency and frequent cuts (think mobile network in a train).

iPhone 15 Pro device definition
```
"iPhone 15 Pro": {
  "userAgent": "Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/26.0 Mobile/15E148 Safari/604.1",
  "screen": {
    "width": 393,
    "height": 852
  },
  "viewport": {
    "width": 393,
    "height": 659
  },
  "deviceScaleFactor": 3,
  "isMobile": true,
  "hasTouch": true,
  "defaultBrowserType": "webkit"
}
```

Different characteristics of a phone, tablet, or laptop are in the notion of device in Playwright. Let’s take a closer look.

### userAgent
```
"userAgent": "Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/26.0 Mobile/15E148 Safari/604.1",
```

The user agent is typically used to get a clue on what the device is (OS, browser, manufacturer, type of device…). Depending on this, some backends may serve different content. The best way to forge a realistic user agent is actually to get one from a real device. This is the best way, as user agents vary greatly with the device hardware and software (browser and sometimes firmware version). Several websites list user agents of common devices; this is a good alternative.

Changing this value will affect what is sent to the backend in the HTTP header User-Agent, and the value accessible to the frontend via navigator.userAgent.

### screen, viewport, deviceScaleFactor

```
"screen": {

    "width": 393,

    "height": 852

  },

  "viewport": {

    "width": 393,

    "height": 659

  },

  "deviceScaleFactor": 3
```

viewport is the actual usable space in a page. You can optionally override screen, that will represent the total size. Imagine a browser on a computer window that is not full screen. viewport is the usable page size in the window; screen is the computer’s total screen size. In other words, it’s the document size (document.documentElement.clientHeight) and the screen size (screen.height).

I frankly have mixed feelings about the usage of screen in Playwright. While it gives some clue of the usable space vs. screen space, it cannot represent more complex cases: mobile browsers will show or hide the navigation bar, and the same goes for the mobile’s status bar. Some devices have a notch or Apple’s dynamic island: an area that is not usable to display content (it’s usually where there is the front camera and other sensors). Devices may report safe areas in CSS, but this cannot be fully emulated with Playwright as of today.

Viewport safe area with fallback
```
env(safe-area-inset-top, 20px);
env(safe-area-inset-right, 1em);
env(safe-area-inset-bottom, 0.5vh);
env(safe-area-inset-left, 1.4rem);
```

deviceScaleFactor is similar to the device pixel ratio, the ratio between physical pixels1 and CSS pixels. This notion appeared when mobile phones started to have denser screens, i.e., got more pixels on the same form factor. To keep it workable and have a consistent experience, the CSS pixels remained the same but with more pixels underneath. This allows crisper fonts, vector graphics, and images (when adapted). You may know this as Apple’s Retina screen.

Viewport size will impact the application real estate, while the application under test might display different images depending on the DPR. As far as I know, screen only affects window.screen.

### Is This a Mobile?
```
"isMobile": true,
  "hasTouch": true,
  "defaultBrowserType": "webkit"
```

You may wonder why isMobile and hasTouch are different settings.
- isMobile specifies if the HTML <meta> tag viewport is taken into account. This meta allows some control over the viewport and scaling. To add insult to injury, some devices that are not mobile might take meta viewport into account.
    
- Believe it or not, there was a time when smartphones didn’t have a touchscreen. This is past, but now you might have a laptop with a touchscreen. So while they overlap, having two different settings is welcomed.

The defaultBrowserType can be either chromium, firefox, or webkit. This is super useful because the emulation will be closer to the real behavior, like using WebKit to emulate an iPhone.

### Usage

Playwright’s device list is not exhaustive but gives you definitions of common devices. Device definitions can be used in projects or directly in test files with test.use().

```Typescript title=playwright.config.ts
import { defineConfig, devices } from '@playwright/test';
export default defineConfig({
  projects: [
    {
      testDir: './e2e/smoke',
      name: 'Smoke',
      use: { ...devices['Desktop Chrome'] },
    },
    // ...
  ],
});
```

Listing 8-3a with test.use()
```
import { devices, test } from '@playwright/test';
test.use( ...devices['Desktop Chrome'] );
// ...
```

The spread syntax (...) expands an Object, and you still can also override it as in Listing [8-3a](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#PC7) if you set values after the spread. If needed, you can also create your own definition file with your collection of devices. Myself, I just set the device emulation at the project level.

Spread syntax with overrides
```
import { defineConfig, devices } from '@playwright/test';
export default defineConfig({
  projects: [
    {
      name: 'TV',
      use: {
        ...devices['Desktop Chrome'],
        userAgent:
          'Mozilla/5.0 (Web0S; Linux/SmartTV) AppleWebKit/537.36 (KHTML, like Gecko) Chr0me/94.0.4606.128 Safari/537.36 LG Browser/8.00.00(LGE; 50UR7300PSA; 03.31.82; 0x00000001; DTV_W23P); webOS.TV-2022; LG NetCast.TV-2013 Compatible (LGE, 50UR7300PSA, wireless)',
      },
    },
    // ...
  ],
});
```

The built-in device definitions can also be used in the command line, with Codegen for example.
```
npx playwright codegen --device="iPhone 11"
```

## Mobile Testing

I mentioned that not everything can be emulated in Playwright, and this is only the tip of the iceberg. Things like subtle rendering differences, behavior in battery-saving mode, screen notch, and multi-touch are hard to emulate. The harsh truth is: nothing beats testing on a real device. Even better, a set of various devices.

Playwright Test offers experimental support for Android devices, letting you test on Chrome and Android WebView. WebViews are typically used for hybrid application frameworks like Ionic. Android support is achieved via the Android Debug Bridge adb. I can’t really recommend it as not everything works. Moreover, it does not seem to be under active development.

iOS is a no-go at the moment. There are no means to run Playwright automation or tests against Safari.

Usually device emulation is “good enough” for functional testing. If you need automated tests on actual hardware, I suggest you explore other solutions such as Selenium WebDriver.

## Space and time

In this part, we’ll change user preferences and their environment:

- **Locale**: What language does the user prefer
    
- **Timezone**: Where is the user and how does it impact local and international time
    
- **Clock**: What time is it
    
- **Geolocation**: Where exactly are they

### Locale

test.use({ locale: 'en-US' });

The locale defines the language preferences of the user. This means not only the text translation, but also how to represent a date, how numbers are formatted, how to collate elements of a list, … You get it; locale will have an effect on the internationalization (i18n) provided by the tested application and the APIs it uses.

You can set a locale to a language-country pair like fr-CA (Canadian French) or just a language, fr (French). In this case, it will default to one variation of the language, i.e., fr will use France’s French. en will use American English.

The locale matching mechanism is forgiving and can create issues. When preparing examples, I opened a browser with npx playwright open --lang="en-UK" and the date was ’7/31/2025’. Wait, the 7th of the 31st month!

Can you guess why?

en-UK does not exist; it should be en-GB.[2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#Fn2) But the browser will recognize en; ignore the rest and fall back to American English with no errors.

The locale has several impacts:

- navigator.language, used for frontend language detection
    
- Accept-Language, an HTTP header automatically sent by the browser, which affects language detection in the backend
    
- Date formatting
    
- Number formatting, for example, with .toLocaleString() or Intl.NumberFormat()

### Timezone

test.use({ timezoneId: 'Europe/Paris' });

At the same moment it’s 9PM in Paris and 4AM in Shanghai. Timezones are very complex as they are based on the position on Earth (longitude) but also politics and history. China has one gigantic timezone, Nepal has an offset of UTC+5:45, some countries use daylight saving, some do not, some are geographically close but will not apply DST at the same dates…

If your tests rely on local time, they may break when running in a different timezone. This typically happens when your CI runners are not in the same location as your local PC.

In Playwright, you can emulate the timezone by setting an ICU identifier (International Components for Unicode) for the timezoneId setting. This means you can use values like America/New_York or Asia/Shanghai, but not an offset like +09:00.

The timezone will impact local time and date in the browsers. This option is useful to validate behavior for international users, Date manipulations, i18n, or scheduling. We didn’t time travel here, but the Clock API can.

### Clock API

We can control two things with this API: the current time, and timers. Great Scott!

setFixedTime makes new Date() and Date.now() return the fake time that you set. Playwright’s documentation states that the timers are still running; this means that you can ask for the time every second in a setTimeout or setInterval, the current time is always the same. This mock is useful to write predictable tests when Date.now() is used.

For more complex use cases, the API becomes way more complex as well.

Now, let’s say that you need to make a countdown. This can be to close a user session automatically after inactivity, to stop a game when the play time is reached, for a cooking timer… Our example app in Figure [8-1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#Fig1) will display a 5-minute countdown (1), a message when 1 minute remains (2), and finally a message when the countdown is over (3).

![[Pasted image 20261214124151.png]]

For the sake of demonstration, we have two implementations: one that checks time regularly and another that actually counts down the remaining seconds. Bear with me, it will matter later.

```
// This checks time every second
const endTime = Date.now() + 5 * 60_000;
const renderTime = () => {
  const diffInSeconds = Math.round((endTime - Date.now()) / 1000);
  // ...
  if (diffInSeconds <= 0) {
    document.getElementById("timesup").textContent = "Time is up!";
  } else {
    setTimeout(renderTime, 1000);
  }
};
renderTime();
// This counts every second
let totalSeconds = 5 * 60;
setInterval(() => {
  totalSeconds--;
  if (totalSeconds <= 60) {
    document.getElementById("warn").textContent = "Only 1 minute remaining!";
  }
}, 1000);
Listing 8-5Countdown
```

In this book, we’ve paid attention following best practices to write fast tests, so we can’t reasonably wait for 5 minutes to test our countdown. So we will manipulate time. We need to install our fake clock first. This should be done before any time-related API call. Then we can just fast-forward 5 minutes with clock.fastForward().

“Time is up!” is shown when running Listing 8-6, but not “Only 1 minute remaining!”. This is because fast-forward is more like a jump in time, so it did not run through all the time intervals. In other words, the time changed, but the time didn’t actually elapse.

Fast-forward
```Typescript
import { test, expect } from '@playwright/test';
test('countdown fast forward', async ({ page }) => {
  await page.clock.install();
  await page.goto('/countdown-timer.html');
  await page.clock.fastForward('05:00');
  await expect.soft(page.getByText('Only 1 minute remaining!')).toBeVisible();
  await expect(page.getByText('Time is up!')).toBeVisible();
});
```

On the contrary, clock.runFor() means that it will run all the timers for 5 minutes. If you run the test headful, you’ll see the countdown run all the way to 0 (but faster).

Run
```Typescript
test('countdown run', async ({ page }) => {
  await page.clock.install();
  await page.goto('/countdown-timer.html');
  await page.clock.runFor('05:00');
  await expect(page.getByText('Only 1 minute remaining!')).toBeVisible();
  await expect(page.getByText('Time is up!')).toBeVisible();
});
```

Note

Think of the difference between fastForward and runFor like watching Blu-ray, a DVD, or online video with chapters. If you skip to a chapter (fastForward), you jump in time but didn't watch what happened during that time. If you x2 the playback speed, you'll see everything (like runFor).

The fake clock has an impact on several APIs: Date, Timeout, Interval, AnimationFrame, IdleCallback, Performance.

### Permissions

```
test.use({ permissions: ['notifications'], });
```

When a website needs sensitive information or features, the browser will ask the user if they wish to grant or deny access. It’s usually things linked to privacy such as geolocation, microphone, notifications… Playwright will set the permissions listed by this setting programmatically instead of asking for a manual approval.

The Playwright documentation gives a list of permissions that “**may** be supported by **some** browsers.” This is where differences between browsers make it difficult because they have wildly different behavior (aka fragmentation). According to MDN, only a handful of permissions are supported across Chrome, Firefox, and Safari: camera, geolocation, microphone, notifications, push. For others, you may have to verify browser compatibility and experiment by yourself.

Permissions are granted (or denied) for a context. This makes sense if you think of context as a browser session.

Remember, we can roughly consider that

- browser is Chromium, Firefox, WebKit…
    
- context is an incognito session
    
- page is a tab in this session

### Geolocation
```
test.use({

  geolocation: { longitude: 48.1173, latitude: -1.6778 },

  permissions: ['geolocation'],

});
```

For geolocation, you’ll need two things: grant the permission and set a location. This can be done with test.use() as seen in Listing [8-8](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#PC17), or in the Playwright Test configuration file.

Geolocation example
```
import { test } from '@playwright/test';
test.use({
  geolocation: { longitude: 48.1173, latitude: -1.6778 },
  permissions: ['geolocation'],
});
test('Geoloc', async ({ page }) => {
  await page.goto('https://www.bing.com/maps');
  await page.getByRole('link', { name: 'Accept' }).click();
  await page.getByRole('button', { name: '3D Flyover' }).click();
});
```

You can also set and modify the location afterward with context.setGeolocation().

WarningThis setting only impacts the geolocation declared by the browser via the Geolocation API. Some websites may use other means to estimate your position, such as your IP address. For example, to restrict access based on your region (geofencing).

Network
Inspecting and mocking network requests needs more heavy lifting, but it’s totally worth it. The route feature is one of my favorites as it makes it possible to reproduce conditions that may be difficult otherwise: variations of the backend responses, or partner APIs that may be unreliable, or avoiding real paid subscriptions on live environments.

Route
The page.route(), or context.route(), needs two parameters: a glob pattern to match3 and a handler function. This mechanism will match network requests and let you handle them yourself.

I always found glob patterns a bit confusing. I often wondered what to do to capture subfolders in a file system or match an URL. The most common patterns are as follows:
`*` matches any character but stops at the next /

`**` matches everything

`?` is a wildcard for one character

`{png,jpeg}` matches exactly one of the strings

Table 8-1 shows glob pattern examples for common use cases of route matching.

![[Pasted image 20261214124513.png]]

The handle function is responsible for taking care of the request. You can either abort, continue, or fulfill it with modifications to the response. We already used a route handler to abort image requests in Chapter [5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml)! In Listing [8-9](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#PC18), we abort or go on with the request, depending on a criterion.

Abort image route
```
await page.route('**/*', (route) => {
  return route.request().resourceType() === 'image'
    ? route.abort()
   : route.continue();
});
```

My personal favorite is to trick the frontend with a forged or modified API answer. In Listing [8-10](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#PC19), we just create our own JSON response.

Simple fulfill
```
await page.route('*/**/api/v1/fruits', async route => {
  const json = [{ name: 'Strawberry', id: 21 }];
  await route.fulfill({ json });
});
```

Even better, we can make a real API request and modify its answer before it goes to the frontend. In Listing 8-11, line 2, we use route.fetch() to request the backend and get the response. We then use this data and modify it before fulfilling the request on line 8. The frontend will have a mix of the real backend response with our modifications. We can change the JSON response, but we can also tamper with headers, response status, …

Fullfill with modified response
```
await page.route('**/api/v1/public/account/features*', async (route) => {
  const response = await route.fetch();
  const json = await response.json();
  const features: Feature[] = json.features;
  const proPlan = features.find((feature) => feature.name === 'Pro Plan');
  proPlan.status = FeatureStatus.ACTIVE;
  return route.fulfill({ json: { features } });
});
```

Writing routes can be a bit tricky: you have to make the right glob to capture the correct route, have knowledge of the API, and know exactly what to modify. To start, I usually write a simple function, make the request to the backend, and debug that in VS Code. It’s much easier once you make sure that the route is captured and when you can inspect the returned data.

Use debugger to ease the writing of a route
```typescript
await page.route('**/api/v1/fruits', async (route) => {
  const response = await route.fetch();
  const json = await response.json();
  // debug here the response and check it live in VS Code debug console
  debugger;
  await route.fulfill({ json });
});
```

### Emulating a Slow Network

It may seem counterintuitive wanting to slow down the network when in Chapter [5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_5_Chapter.xhtml) we tried to make our tests faster. It is not, because we will slow down the network on purpose to test that our web app works as intended. This time, network speed is consciously in our control instead of being a variable.

When we think of network speed, there are actually two notions: bandwidth and latency. The first one is how fast you can download data. It has more impact on large content like images. The second is the response time. Consider a request from an API: the time for the backend to build the answer, access a database, the round-trip time over the network, the time to initiate a request. All that waiting time adds up. Bandwidth and latency are different notions, but in our case it doesn’t make much difference: either way, the network requests are fulfilled later.

So, let’s introduce latency to our network calls with the Playwright Test “route” API. Follow along with Listing [8-13](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#PC22).

1. 1.
    
    Catch every API call.
    
2. 2.
    
    Wait for a while. Because the handler function is async, we’ll do it with a Promise.
    
3. 3.
    
    Continue.

Wait before proceeding with the request
```Typescript
import { setTimeout } from 'node:timers/promises';
import { test, expect } from '@playwright/test';
test('slow network', async ({ page }) => {
  // 1
  await page.route('**/api/v1/*', async (route) => {
  // 2
  await setTimeout(1_000);
  // 3
  await route.continue();
  });
  await page.goto(
    'https://todobackend.com/client/index.html?https://csharp-todo-backend.azurewebsites.net/api/v1/todo',
  );
  await page
    .getByRole('textbox', { name: 'What needs to be done?' })
    .fill('tomatoes');
  await page
    .getByRole('textbox', { name: 'What needs to be done?' })
    .press('Enter');
  await page.reload();
  await expect(page.getByText('tomatoes')).toBeVisible();
});
```

If you want to go further, you could use a random delay or even randomly fail. Moreover, I found that slowing down API calls only yields more interesting results. This is a technique inspired by chaos engineering that will create bad conditions on purpose to test your app resilience. In the next chapter on test reliability, we will use this to stress-test our tests as well.

### Record and Replay HAR

Another way to mock network requests is to create a route from a HAR file. HTTP ARchive (HAR) is a format based on JSON that holds the network requests, usually between a browser and a backend, with request, response, headers… It’s like a snapshot of the network view of your browser’s DevTools. This format is widely adopted in various analysis tools and in browsers, in which you can easily record and save requests to HAR.

The syntax and mechanism of page.routeFromHAR() differ from page.route(). Here we are not handling a route with a function but more simply with a HAR file previously recorded and saved to Git. The first parameter is the path of the HAR file and the glob pattern to match is passed as a url option.

routeFromHAR
```
await page.routeFromHAR('./hars/fruit.har', {
  url: '*/**/api/v1/fruits',
  update: false,
});
```

To record an HAR file from Playwright, the easiest way is probably to add update: true in the page.routeFromHAR() options seen in Listing [8-14](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#PC23). With this, Playwright will perform the real network requests to the backend, then save them to the HAR file. You can then commit this file for future tests. You can also analyze HAR files with tools such as Google’s HAR Analyzer or the VS Code extension HAR Viewer. Being JSON, HAR files can be modified fairly easily.

Warning

Network requests recorded in HAR will contain sensitive information. Cookies, tokens, client data… anything that went through the network can be recorded.

Recording and replaying network calls in this way is very powerful and handy. However, I personally prefer page.route() as it is more fine-grained and gives me a lot of control over what is mocked, modified or left as is.

## Injecting JavaScript

I was initially reluctant to write about JavaScript injection as I found that it is complex and overkill most of the time. But there is a hidden gem in Playwright’s documentation for init scripts.

Let’s start with page.evaluate() before going any further. This method will simply evaluate code in the browser land and return the value in your test script. You can use a string in a similar fashion to eval(). More conveniently, you can pass a function as in Listing [8-15](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#PC24).

Evaluate
```
const res = await page.evaluate('1 + 2');

console.log(res); // Prints "3"

const res2 = await page.evaluate(() => 1 + 2);

console.log(res2); // Prints "3"
```

The function will be serialized by Playwright first, then executed in the browser land. Keep in mind that the function you pass to page.evaluate() runs in the browser, not Playwright. That is why you can’t use variables from your test directly. However, you can use arguments to page.evaluate() that will be passed along to the function. See Listing [8-16](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#PC25) for an example of do and don’t.

Evaluate with parameters
```
const name = 'Jane';
// Displays "Hello "
await page.evaluate(() => document.writeln(`Hello ${name}<br>`));
// Displays "Hello Jane"
await page.evaluate((n) => document.writeln(`Hello ${n}<br>`), name);
```

There are several ways to execute and expose functions in the browser land from Playwright, but I find addInitScript particularly interesting because it can create mocks. Init scripts are executed before the page loads; this is somehow reminiscent of Chrome’s extension content scripts. So, let’s see the interesting bit from the documentation I was talking about.

Math random, mocked
```
import { test, expect } from '@playwright/test';
// Add script for every test in the beforeEach hook.
test.beforeEach(async ({ page }) => {
  const value = 42;
  await page.addInitScript(value => {
    Math.random = () => value;
  }, value);
});
```

In this example, the init script is used to modify Math.random() behavior. JavaScript is very flexible by nature, so with trickery you can redefine pretty much anything. This can be seen as a last resort when other methods don’t apply, i.e., don’t do this to mock geolocation or network as Playwright Test offers easier, better solutions out of the box.

## Chrome DevTools Protocol

As a developer, you probably use Chromium’s DevTools often, if not daily. It is actually a client-server application: the browser is the server and DevTools acts as the client. It means that with this client you can connect to another debug server such as a remote browser on a smartphone or a Node.js application, as it also implements the DevTools Protocol.

CDP allows for automation, and this is precisely what Puppeteer was created for: automating Chrome via its debug protocol. Sound familiar? That’s the same approach used by Playwright. That’s no coincidence, since part of the Playwright team is behind CDP and Puppeteer.

Using Chrome DevTools Protocol is leveraging low-level features of Playwright and Chrome. We will use its possibilities to do something that is not available in higher-level APIs of Playwright.

### Using CDP to Slow Down the CPU

Now is the time for some kind of sorcery. We will ask a Chromium browser to slow down the CPU for us to emulate a slower machine. Nowadays, personal computers and high-end smartphones are extremely powerful machines. As developers, we often have access to machines with 20+ cores, 32 GB of RAM, SSD. These do not reflect everyone’s configuration, and it’s a good idea to check that an app works on low-end devices.

We will use the Chrome DevTools Protocol to tell the browser to slow down. See in Listing [8-18](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#PC27) how we filter out browsers that are not based on Chromium. Then we create a new CDP session from the context. Finally, we can set the CPU slowdown by sending a setCPUThrottlingRate command.

page with and without CPU throttlin
```Typescript
import { test, expect } from '@playwright/test';
test('CPU throttling', async ({ context, browserName }) => {
  if (browserName !== 'chromium') {
    test.skip();
  }
  const page1 = await context.newPage();
  await page1.goto('https://dacris.github.io/jsmark/benchModern.html');
  const page2 = await context.newPage();
  const client = await page2.context().newCDPSession(page2);
  await client.send('Emulation.setCPUThrottlingRate', { rate: 4 });
  await page2.goto('https://dacris.github.io/jsmark/benchModern.html');
});
```

The documentation for this CDP command is as follows:
```
Emulation.setCPUThrottlingRate
```

Enables CPU throttling to emulate slower CPUs.

**Parameters**

- **rate** (number): Throttling rate as a slowdown factor (1 is no throttle, 2 is 2x slowdown, etc.)
    

Using Chrome DevTools Protocol directly is pretty straightforward. Here are two great resources to begin with:

- A getting started guide with several examples.
    
    [https://github.com/aslushnikov/getting-started-with-cdp](https://github.com/aslushnikov/getting-started-with-cdp)
    
- The Chrome DevTools Protocol itself. The website allows navigating and searching the complete protocol documentation. Note that the Git repository contains the protocol definition itself, in JSON.
    
    [https://chromedevtools.github.io/devtools-protocol/](https://chromedevtools.github.io/devtools-protocol/)
    

## Summary

Real hardware and manual testing are useful for exploratory testing. But for automated tests, emulation and mocks give you great control on your test environment.

Main takeaways from this part:

- Using Playwright’s or your own **device definitions** makes tests more realistic.
    
- You can easily change **space and time**. At least in a browser.
    
- Route and HAR mocking let you **change network response**.
    
- You can also **simulate a slow network**.
    
- We even saw how to have **fine control on the browser with JavaScript injection and CDP**.
    

Let’s continue with advanced topics and see how to handle flaky tests and make our tests more reliable.

Footnotes

[1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#Fn1_source)

Well, actually it’s the screen size reported by the operating system, which might be doing some scaling too compared to the native size of the screen.

[2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#Fn2_source)

For “United Kingdom of Great Britain and Northern Ireland” and not Great Britain. Go figure!

[3](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_8_Chapter.xhtml#Fn3_source)

You can also use a regex or a predicate function, but globs are nice once you get it.