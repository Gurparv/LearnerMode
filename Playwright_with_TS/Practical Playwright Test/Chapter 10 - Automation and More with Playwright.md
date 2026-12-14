So far, we have exclusively focused on end-to-end testing with Playwright Test. Not only the basics but the intricates of flaky tests, fixtures, performance optimization, and so on. For the last part of this book, we will focus on other usages, both in terms of automation and testing, and how to integrate Playwright Test to your testing strategy.

I remember a few years back when I gave my first public talk. It was on Playwright and my attempt at a definition for this new promising tool was: Playwright is a browser automation solution for end-to-end testing that rocks! While Playwright shines at testing, it is a very capable automation solution. In this chapter, we will explore other uses of Playwright. Automation with the Playwright Library, and the differences with the test runner. We will see examples of usage like scraping and content generation. Finally, I’ll introduce Checkly, a synthetic monitoring tool based on our favorite end-to-end testing library.

## Playwright Library
At the heart of Playwright Test, there is the automation part named Playwright Library. While Playwright Test provides tooling and architecture for end-to-end testing, Playwright Library is solely dedicated to browser automation without the whole testing framework.

Changing from one another feels a bit like switching from an urban bicycle to a unicycle. It works well, you can do nice tricks with it, but it’s not practical to go to work daily and it’s more difficult to begin with. Playwright Library and Test are just meant for different usages.

Playwright without any bells and whistles means you can’t use assertions, or fixtures, and it is basically plain old Node.js. This also means that you can run directly with node `./getstarted.js` which is nice.

Get started
```Typescript
const { chromium } = require('playwright');
(async () => {
  const browser = await chromium.launch({ headless: false });
  const context = await browser.newContext();
  const page = await context.newPage();
  await page.goto('https://playwright.dev/');
  await page.getByRole('link', { name: 'Get started' }).click();
  await context.close();
  await browser.close();
})();
```

Listing 10-1 is a simple example; it shows some specificities of the automation library. Instead of importing `@playwright/test`, you require `playwright`. Note that we use an IIFE (Immediately Invoked Function Expression) to be able to run an async function.

Note- I am using CommonJS syntax, with require, in this chapter, as it works everywhere and this is what codegen will give you. You can switch to ES Module by renaming your `.js` files to `.mjs` or add `"`type": "module"` to the package.json. With ESM, you can import modules and use top-level await.

You can use Chromium, Firefox, and WebKit. Also, the technical requirements are the same as Playwright Test (see Chapter 1). You’ll need to write more code to create a browser instance, a context, then a page, and don’t forget to close them. All that heavy lifting to get an isolated `page` is usually done automatically by Playwright Test. Fortunately, you can use Codegen to create your automation script easily with the necessary setup and teardown. For that, just select Library under Node.js as seen in Figure 10-1.

![[Pasted image 20261213123511.png]]

Codegen is ideal for a record and playback workflow as it will record your actions: navigation, filing input, clicking, …

## Web Scraping
Sometimes public API are not available, incomplete, or not obvious to use. This is frustrating when you just need one piece of information from a web page. Think of checking whether a bicycle is in stock, or if the result of a survey has been published. It is rather easy to use a short Playwright Library script to look for a change on a page and get notified on update.

If we go further from these simple use cases, we extract structured data from a website. This is web scraping.

Warning - Always look for the terms of service and robots.txt file to understand what usage is allowed or not. For example, [https://playwright.dev/robots.txt](https://playwright.dev/robots.txt) discourages crawling the “next” version of the documentation. Be gentle and don’t flood a website by aggressively crawling it. Finally, don’t steal art and other copyrighted material.

A nice practical usage of scraping is a price watcher. Back in 2022,1 Sakis from Greece built a solution to track prices from different local supermarkets, allowing consumers to compare prices between shops and have a price history. Playwright Library is ideal for this usage, because it can render dynamic pages with JavaScript in a real browser and extract the information needed effortlessly.

The general workflow for scraping is as follows:
1.	Launch the browser and open a page.
2.	Go to the target URL.
3.	Wait for a Locator to appear.
4.	Extract text and/or images.

Web scraping example
```Typescript
const { chromium } = require('playwright');
(async () => {
  // 1. Launch browser
  const browser = await chromium.launch();
  const context = await browser.newContext();
  const page = await context.newPage();
  // 2. Go to the target site
  await page.goto('https://playwright.dev');
  // 3. Wait for a Locator
  await page.getByRole('link', { name: 'Get started' }).waitFor();
  // 4. Extract text
  const heading = await page.getByRole('h1');
  console.log(`Heading is: ${heading}`);
  await context.close();
  await browser.close();
})();
```

You can see that the best practices for automation and testing are quite different. Methods that we have avoided so far such as `waitFor()` or `Locator.innerText()` are common here.

Playwright provides useful methods for data extraction:
- `innerText() or innerHTML()` to get text content
- `screenshot()` more details on that in the next part
- `Locator.allInnerTexts()` returns an array of text from all matching Elements

Unlike Playwright Test, where we want strict Locators that points to a unique Element, in scraping we often target a list of elements. For that, you can use `Locator.all()` to iterate on them.

Looping on Elements
```Typescript
for (const row of await page.getByRole('listitem').all()) {
  console.log(await row.textContent());
}
```

Once we get these data, we can add them to a database, or write them to a file. Using Node.js is very useful here to be able to manage the data we just got.

Note that you will have the responsibility to implement a solution for parallelization or rate-limit by yourself. Especially the last one, to avoid overloading servers and possibly being blocked. You can start with something as simple as no parallelization and the `slowMo` context option.

## Generating Artifacts: Screenshots, PDFs, Videos
Playwright not only can test or interact with websites, it can also create content from them, be it screenshots, videos, or even PDFs.

### Screenshots for Your Documentation
Capturing screenshots of a website or a web application can be useful, for example, to create up-to-date documentation. Just like with Playwright Test, we can use device emulation too as seen in Listing [10-4](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_10_Chapter.xhtml#PC4). That’s perfect to generate a mobile screenshot, for example.

The screenshot options are the same as `toHaveScreenshot()`: you can specify an area with clip, make a screenshot of the viewport or the full page, apply a CSS style… Similarly, you can make a screenshot of the page or of a Locator. Because we want to save a file, and not a reference image like with testing, we usually want to specify the `path`.

Screenshot
```Typescript
const { chromium, devices } = require('playwright');
(async () => {
  const browser = await chromium.launch();
  const context = await browser.newContext({
    ...devices['Pixel 5'],
  });
  const page = await context.newPage();
  await page.goto('https://playwright.dev');
  // Full-page screenshot
  await page.screenshot({ path: 'home.png', fullPage: true });
  // Element screenshot
  const chart = page.locator('header');
  await chart.screenshot({ path: 'header.png' });
  await context.close();
  await browser.close();
})();
```

### Recording Videos
I created a video to demo Playwright Library at my first talk. For that, I used the best way to make a video of a browser automation: recording it with Playwright.
You simply can add a `recordVideo` option when creating the context, with a path to the directory to save the videos. The only downside is that I had to explain why I used `slowMo` and `waitForTimeout` to my audience, while it was only to make a video easier to follow.

Video
```Typescript
const { chromium, devices } = require('playwright');
(async () => {
  const browser = await chromium.launch({
    slowMo: 1000,
  });
  const context = await browser.newContext({
    recordVideo: { dir: 'videos/' },
    ...devices['Pixel 5'],
  });
  const page = await context.newPage();
  await page.goto('http://playwright.dev');
  await page.click('text=Get started');
  await page.waitForTimeout(3000);
  await context.close();
  await browser.close();
})();
```

The video files are saved upon browser context closure. If you have issues with video recording, make sure you have awaited `context.close()` and it did not stop unexpectedly.

![[Pasted image 20261213124027.png]]

### PDF Generation
A few years ago, I was working on a project where we needed to generate reports in PDF to be sent by email or downloaded by users. The backend was in Java, and after some research, we found that backend solutions we evaluated to generate PDF were not satisfactory. This makes sense: it’s hard to render a document that looks great with different fonts, and includes charts and images. But we could get great results rather easily in the frontend. In the end, the team used browser automation to create a microservice that generates multi-page PDFs from a dedicated frontend-page effortlessly.

It’s easy and efficient to generate PDF files with Playwright Library, either with the command line or in Node.js as you can see in the following examples.

Generate PDF in command line
```
npx playwright pdf https://example.com example.pdf
```

The option `--wait-for-selector` is very handy if you use the CLI. It allows you to wait for a specific selector. By selector, it means CSS selectors and legacy Locators as seen in Chapter [3](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_3_Chapter.xhtml), e.g., `"text=Log in", "css=.class", or "data-testid=submit"`. For something more complex, you’ll have to write a Node.js script.

Generate PDF with Node.js
```Typescript
const { chromium } = require('playwright');
(async () => {
  const browser = await chromium.launch();
  const context = await browser.newContext();
  const page = await context.newPage();
  await page.goto('http://www.example.com/');
  await page.pdf({
    path: './example.pdf',
    format: 'A4',
  });
  // ---------------------
  await context.close();
  await browser.close();
})();
```

Here are some points of attention:
- The `browser` can be changed and will have an impact on the final render.
- The paper format defaults to `Letter`, a paper size that is commonly used in North America. You may want to change it to `A4`, which is used in other countries.[2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_10_Chapter.xhtml#Fn2)
- You can set page range, margin, header and footer, scale…

Generating a PDF file with Playwright is very much like printing a document. This is perfect because you get the flexibility of automation (with CSS injection if needed) and benefits of the rendering fidelity of modern browsers.

## Monitoring with Playwright and Checkly
Many efficient development practices aim to reduce the feedback loop between your changes and their results. TDD and pair programming give you feedback in seconds, CI in a few minutes, stand-up meeting with colleagues in a day, … What if, just like we do Continuous Integration, we could do Continuous Testing?

Even with thorough testing during development cycles, production can break: a component deployment unexpectedly affects another functionality, a third-party service is down or just too slow, you face a DNS problem in some region of the world… On the other hand, monitoring your production is not always enough, maybe the APIs are doing well and no errors are logged in the clients but a change in CSS prevents clicking a button. Testing your production end-to-end allows getting feedback very early on when something breaks. In this way, you can even detect issues before they affect your customers.

This is what Checkly is about. Checkly performs Playwright tests, in production, on a cadence.

### Peace of Mind
Surely, you can slap together a CI pipeline and a Slack bot to get some form of alerting from your Playwright tests. But Checkly makes it easier and offers features related to monitoring instead of testing only.

![[Pasted image 20261213124251.png]]

First, Checkly offers a monitoring dashboard with checks, their results with different server locations, your application availability, performance hints… In case a test has failed, you will have access to the Playwright Traces to investigate what happened.

Alerts can be sent via phone call, SMS, Slack, email, or pretty much anything since Checkly works with webhooks. With Continuous Testing and alerting, you can find out about issues before your users. Discover problems early and get Playwright Traces to diagnose help to get a shorter Mean Time Between Failure, i.e., short visible outages. Because Checkly is designed for monitoring, it offers fine-grained alerting levels and frequency of tests to have alerting for things that matter. This helps with alert fatigue, when teams are desensitized to notifications because of too many unimportant alerts.

Finally, Checkly provides a status page to make availability and incident status visible to your users.

### Use with Playwright
Like Playwright, Checkly offers a command-line wizard. You can run `npm init` to get started (or `npm create` as the docs states, it’s the same).

```
npm init checkly
```

Checkly CLI wizard
```
? Which template would you like to use for your new project?
    An advanced TypeScript project with multiple examples and best practices (recommended)
    An advanced JavaScript project with multiple examples and best practices
⟩   A boilerplate TypeScript project with basic config
    A boilerplate JavaScript project with basic config
```

For your first steps with Checkly, I advise you to select the “A boilerplate TypeScript project with basic config” option from the wizard. It will create a small, familiar project structure as seen in Table [10-1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_10_Chapter.xhtml#Tab1).

Take a look at `__checks__/homepage.spec.ts;` it’s a plain old Playwright test.
![[Pasted image 20261213124436.png]]

Checkly is an online service, so you will need to log in from the CLI before you can run tests locally, or deploy your configuration and tests to [https://www.checklyhq.com](https://www.checklyhq.com/).

```
# init
npm create checkly@latest
# login
npx checkly login
# local run
npx checkly test
# deploy your project to your Checkly account
npx checkly deploy
```

### Benefits
Testing your application continuously is great because it gives you more confidence and peace of mind. Like end-to-end tests prove that your app works, Continuous Testing proves that users can actually interact with the app. Regardless of DNS, location, or time.

I find Checkly neat because you can leverage your existing Playwright tests and transform them into checks. I advise you to run smoke tests or a “happy path” rather than trying to run all your tests. Select something that is worth worrying about. For example, if users can’t access their profile, it’s bad but not as bad as if they can’t log in. If you don’t have tests that would make good checks, it’s good that we learned how to write good, reliable end-to-end tests.

All the Checkly configuration can be saved and versioned in Git, as well as the checks. At the times of infrastructure as code, documentation as code, and pretty much everything as code, it’s only logical to offer monitoring as code.

## Summary

While **Practical Playwright Test** focuses on end-to-end testing, I wanted to give you an overview of what more is possible with Playwright. It allows you to automate tasks, extract content, generate artifacts (like PDFs), or monitor your application. Browser automation has surprising usages, and I believe that more will emerge.

I believe that Playwright Library is here to stay. It has a prominent role in browser automation as it is becoming the favorite building brick for many software applications. Look carefully and you will realize it’s under the hood of many automation and testing solutions.

Footnotes
1 See his blog for the full story: https://www.sakisv.net/2024/08/tracking-supermarket-prices-playwright/.
2 Insert random joke about system of units.