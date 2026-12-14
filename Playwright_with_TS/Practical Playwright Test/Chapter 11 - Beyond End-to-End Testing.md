In this chapter, we’ll continue to explore the possibilities of Playwright. Here we will focus on usages that are not the traditional end-to-end testing.

First, we will see how Behavior-Driven Development can be applied and still keep the advantages of Playwright Test. Then API testing, not only in complement to end-to-end testing, but mixed into a unified context. Finally, we’ll try different ways to perform in-browser component testing. This allows us not only to test in isolation but also to actually experience and inspect components while we develop them.

## Behavior-Driven Development

BDD is a testing practice that uses specifications written in natural language as executable tests. Its goal is to encourage collaboration between different parties: QA, developers, product owners, and business analy

The most common syntax to describe features in BDD is Gherkin with the Given, When, Then keywords as demonstrated in Listing [11-1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#PC1).

Gherkin feature example
```
Given the Maker has started a game with the word "silky"
When the Breaker joins the Maker's game
Then the Breaker must guess a word with 5 characters
```

The Gherkin formalism comes from Cucumber, a tool that will help you use your feature specifications as executable tests. Cucumber is a highly popular test runner that is available for Java, JavaScript, and more.

You can use Cucumber directly with Playwright, but then it means using Cucumber as the test runner. It is fine, but I personally feel it’s a loss, as we won’t have the benefits of Playwright Test like fixtures, project configuration, and so on. As developers, we already have a lot to learn, so it’s best if we can use the same tooling across classic end-to-end and BDD tests.

### Playwright-BDD
Playwright-BDD is a tool that will generate Playwright tests from your Behavior-Driven Development scenarios. In order to do that, you’ll need to write your tests in Gherkin and implement “steps.” In this context, steps are what will transform a sentence into actual code.

The setup is rather easy: install the package and tune the Playwright configuration file. Check the Playwright-BDD website for the exact details and latest instructions. https://vitalets.github.io/playwright-bdd

See Listing 11-2; this is the test itself written in natural language following the Gherkin formalism. Listing 11-3 are steps definition, that can be used across several tests. The steps form the “glue” between Gherkin and Playwright instructions.

Test in Gherkin
```
Feature: Playwright site
    Scenario: Check get started link
        Given I am on home page
        When I click link "Get started"
        Then I see a heading "Installation"
```


Steps
```
import { expect } from '@playwright/test';
import { createBdd } from 'playwright-bdd';
const { Given, When, Then } = createBdd();
Given('I am on home page', async ({ page }) => {
  await page.goto('https://playwright.dev');
});
When('I click link {string}', async ({ page }, name) => {
  await page.getByRole('link', { name }).click();
});
Then('I see a heading {string}', async ({ page }, keyword) => {
  await expect(page.getByRole('heading', { name: keyword })).toBeVisible();
});
```

Once you have your test and steps, you use Playwright-BDD to transform them into actual Playwright tests. Please note that it is advised to not commit the resulting tests as they are considered as intermediate artifacts only, i.e., the Gherkin test should be your unique source of truth. Finally, you run the Playwright tests as usual.

```
npx bddgen && npx playwright test
```

One thing that I appreciate is that the Given, When, Then structure is translated into Playwright steps! This makes the test report easier to read.

![[Pasted image 20261214115336.png]]

### Alternative: Approval Testing
In my experience, product owners and the like will usually not write executable tests (even with the convenience of BDD). But they will be more than happy to review and discuss test results that are clear and human-readable. I believe that more than executable requirements, we need means for collaboration.

I think BDD adds a level of complexity. It requires a lot of code that will only be used as “glue” between the test and the test implementation. BDD tests also can be difficult to debug, as you must find out which step was applied.

An alternative approach to that is **approval testing**. You can write your test as usual but then this test will produce human-readable results exported as a file. This file will serve as a reference for future test runs, and a support to exchange test results with business people. It can also be used as documentation.

The library `approvals feature` helps to generate reference files easily and make comparisons. But we have a much simpler one in our hands: Playwright’s snapshot testing. In the Listing [11-4](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#PC5) example, we just leverage `toMatchSnapshot()` to write the reference file as plain old markdown.

Generating a document file as Given When Then
```
expect(`
Given a coupon of ${coupon.amount}$ with a minimum of ${coupon.minimumPurchase}$ of purchase
When the shopping cart is of ${cartTotal}$
Then the amount billed is ${billedAmount}$ `).toMatchSnapshot('coupon.md');
```

This method has the advantage of being easy to set up. It can prove handy when working on legacy code and during a refactor.

## REST API Testing

Playwright is great at end-to-end testing, but is not limited to that. For example, it also provides a comprehensive solution for API testing thanks to the request fixture. You can create an isolated context and test APIs directly with Node.js, without launching a browser.

Verifying API behavior with or in addition to end-to-end tests is a plus because REST APIs effectively act as a contract between frontend and backend. These parts should be tested together but also in isolation. APIs can be tested independently of the UI, in addition to the backend inner tests, by using what it exposes: the endpoints and methods specified by this contract.

Many REST APIs are accessed with CRUD operations on resources: Create, Read, Update, Delete. These operations are triggered with the corresponding HTTP methods. Playwright’s request can perform all as seen in Table [11-1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#Tab1).

![[Pasted image 20261214115500.png]]

This part explores basic mechanisms to perform HTTP requests and validate data with Playwright. I will give you some example use cases for API tests, how to leverage HTTP requests to set up tests, and even how to combine API and UI testing seamlessly in the same test, sharing the same authentication and context.

### Your First GET

The `APIRequestContext` is very simple to use. You will find it familiar if you already use the Fetch API, in browser or Node.js.

request.get()
```
test('basic GET', async ({ request }) => {
  const response = await request.get('https://dummyjson.com/quotes/1');
  expect(response.status()).toBe(200);
  const data = await response.json();
  expect(data.id).toBe(1);
  expect(data.quote).toBe(
    'Your heart is the size of an ocean. Go find yourself in its hidden depths.',
  );
  expect(data.author).toBe('Rumi');
});
```

Listing [11-5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#PC6) performs a GET with the request fixture. Once we get the response to our request, we can check a few things:

1. 1.
    
    The HTTP response code with response.status()
    
2. 2.
    
    The data itself by inspecting await response.body(), await response.text(), or await response.json()
    
3. 3.
    
    The headers with response.headers() or response.headersArray(). The first method returns an Object, while the second conveniently returns an Array.

Instead of expecting a response code 200, we can use the more robust response.ok(). This method determines whether the response was successful, i.e., with a status in the 2xx range

NoteHTTP response status codes at a glance:
1xx Informational – they indicate progress

2xx Successful

3xx Redirection

4xx Client error

5xx Server error


### Simple Data Validation
Before adding a fancy schema validator library, consider that Playwright Test can make some data validation without adding any plugin or library.

Our applications usually communicate via JSON, so we want to check the corresponding JavaScript Object. For that, we can check each field like in Listing [11-5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#PC6), or we can use `expect().toEqual()` to compare the whole Object. It’s good but not perfect because that would mean that all fields should be equal.

`expect().toMatchObject()` is a better fit since it allows you to omit some fields and compare only what is important. For example, in Listing [11-6](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#PC7), we verify the `quote` and author but not the `id`.

toMatchObject
```
test('toMatchObject', async ({ request }) => {
  const response = await request.get('https://dummyjson.com/quotes/1');
  expect(response.ok()).toBeTruthy();
  const data = await response.json();
  expect(data).toMatchObject({
    quote:
      'Your heart is the size of an ocean. Go find yourself in its hidden depths.',
    author: 'Rumi',
  });
});
```

Playwright will give you a clear diff if the comparison fails, both in the terminal and in HTML report.

![[Pasted image 20261214115718.png]]

Nice, we have a basic data validation!

But it only works with this one resource, given that it does not change its value in the future. It won’t work with [https://dummyjson.com/quotes/random](https://dummyjson.com/quotes/random). This API endpoint will return a random quote every time it is called with a GET. So, maybe we don’t want to validate the exact data of the API response, but rather the shape of the data. This is exactly what we can do with pattern matching (also known as asymmetric matchers).

Comparing with `expect.anything()` checks that there is a value (not undefined nor null). It must be used in an expect such as `toEqual() or toMatchObject()`.

Pattern matching
```
expect(value).toEqual({ prop: expect.anything() });
```

`expect.any()` lets you match with a constructor or a primitive type (like `Number, String, or Boolean`). It is perfect with `toMatchObject()` to check the shape of data for API testing. In Listing 11-8, we verify the API response but not the exact values themself. Anyway, they will change since the quote is random.

toMatchObject with pattern matching
```
test('toMatchObject with pattern', async ({ request }) => {
  const response = await request.get(
    'https://dummyjson.com/quotes/random',
  );
  expect(response.ok()).toBeTruthy();
  const data = await response.json();
  expect(data).toMatchObject({
    id: expect.any(Number),
    quote: expect.any(String),
    author: expect.any(String),
  });
});
```

Playwright Test offers interesting comparison capabilities: object matching, regex, number comparison (toBeGreaterThan, toBeLessThan, …) or pattern matching. However, it might not fit everyone’s needs for API testing. If this is the case, you should then consider schema validation libraries like Zod or Ajv, or even maybe a tool that supports OpenAPI.

### Context Request

So far, we have used the request fixture to write tests in isolation. We also have the option to use page.request or context.request; they share cookies with the browser context.

It means that page.request will perform requests with the context’s cookies, but will also set the browser cookies when responses have the Set-Cookie header. This allows a transparent use of cookies with API requests and browser. For example, you can log in as a user through the UI and perform API checks that require authentication. If the auth is based on cookies, that is.

### Why Playwright for API Testing?

There are perfectly good tools dedicated to API testing, like Postman, so why use Playwright? Or more broadly, what does an end-to-end testing solution have to do with API testing?

Being able to perform actions in the browser and via APIs in the same flow makes many use cases possible:

- Leverage shared (cookie) authentication
    
- Prepare a test context with API: create a user, authenticate, flush data, …
    
- Fast teardown with API instead of UI
    
- Golden master: you make actions in the browser, then compare an API data against a reference
    

I think the key here is Playwright’s ability to mix and match API testing with browser testing at every step of the very same test.

## Component Testing

Most test frameworks use jsdom or happy-dom to simulate a browser. This is sufficient in many if not most cases. But this is only a tradeoff between faster, easier-to-set-up tests and realism. In this part, we will detail solutions to have isolated component tests in a real browser environment.

First, let’s see an example of why Component Testing gives you more confidence.

Fetch greeting
```
import { useState } from 'react';
function GreetingComponent({ url }: { url: string }) {
  const [buttonClicked, setButtonClicked] = useState(false);
  const [greeting, setGreeting] = useState('');
  const fetchGreeting = async (url: string) => {
    setButtonClicked(true);
    // ...
    setGreeting(result);
  };
  return (
    <div>
      <button onClick={() => fetchGreeting(url)} disabled={buttonClicked}>
        Load Greeting
      </button>
      {greeting && <h1>{greeting}</h1>}
    </div>
  );
}
export default GreetingComponent;
```

The GreetingComponent from Listing [11-9](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#PC10) works flawlessly: when the user clicks, it fetches a greeting and displays it. Yet, it does not work in production. This is because the component breaks when we apply the stylesheet.

Broken button
```
button {
  padding: 10px 20px;
  margin: 0 10px;
  font-size: 36px;
  border-radius: 5px;
  cursor: pointer;
  background-color: #99ccff;
  color: #333;
  border: none;
  transition: background-color 0.5s;
}
button, :disabled {
  opacity: 0.5;
  pointer-events: none;
}
button:hover {
  background-color: #77aaff;
}
```

Can you catch the typo?
On line 13 of Listing [11-10](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#PC11), the CSS selector is incorrect.
```
button, :disabled {
```

Instead of applying to a disabled button, it will apply to buttons and disabled Elements. Let’s write an in-browser component test to detect that.

### …with Playwright

We will create our project in the same way that we used the Command Line Interface to scaffold the end-to-end tests. We only need to add the --ct option.

```
npm init playwright -- --ct
```

The wizard first asks which language to use, TypeScript or JavaScript. Then the CLI asks which framework you are using. This information is crucial because, unlike Playwright Test, Playwright Component Testing is bound to the framework.

![[Pasted image 20261214120119.png]]

Let’s take a look at what files the initialization script has added (Table [11-2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#Tab2)).

![[Pasted image 20261214120134.png]]

The CLI also added an npm script for convenience. It is simply launching a test with a specific configuration file.

```
{
  "scripts": {
    "test-ct": "playwright test -c playwright-ct.config.ts"
  }
}
```

This is interesting because it means that running component tests is only a matter of configuration file. You can run component tests and end-to-end tests on the same project, by using different configuration files.

We can now write our test. It consists of the Arrange Act Assert pattern:
1.	
Mount our component.

 
2.	
Click on the ’Load Greeting’ button.

 
3.	
Check that the ’Hello there’ message appears.

Greeting test
```
import { expect, test } from '@playwright/experimental-ct-react';
import GreetingComponent from './greeting';
test('loads and displays greeting', async ({ mount }) => {
  // Arrange
  const component = await mount(<GreetingComponent url="/greeting" />);
  const button = component.getByRole('button', { name: 'Load Greeting' });
  // Act
  await button.click();
  // Assert
  await expect(component.getByRole('heading')).toHaveText('hello there');
  await expect(button).toBeDisabled();
});
```

It is almost identical to an end-to-end test, with two notable differences:

- We import expect and test from the experimental component testing module. They have the exact same behavior as their regular counterparts.
    
- The component under test must be mounted. Actions and assertions will be on the mount result instead of page.
    

At first, the test is successful because we didn’t load the global CSS yet. This can be performed in the playwright/index.tsx file as shown in Listing [11-12](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#PC17). This file is a global initialization and is ideal for global styling, for example.

```title=index.tsx
// Import styles, initialize component theme here.
import '../src/common.css';
```

Now that once we’ve applied our global CSS, we can see the issue: obviously the button is not clickable when it should be.

Playwright Component Testing is using Vite in the background. First, it takes your components that are under test and bundles them into a simple application. It writes to the filesystem and Vite serves it back for Playwright to run the tests on.

![[Pasted image 20261214120312.png]]

Basically, Playwright Component testing is a test harness with a framework-specific mount adapter + a dev server + Playwright Test. Because ultimately it’s still Playwright Test, you can get the usual features:

- Web-first assertions
    
- Locators
    
- Auto-waiting
    
- Testing Library queries
    
- Debugging
    
- Trace viewer
    

On top of that, I use component testing as a workbench. Because the components are rendered in a browser, I can interact with and inspect components while I develop them.

![[Pasted image 20261214120839.png]]

Playwright Component Testing supports React, Vue, Svelte, and Solid. But sadly, it does not support Angular, one of the most popular and used web application frameworks. While community-led alternatives exist,[1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#Fn1) this situation is not optimal.

Moreover, there is no plugin system to easily add a framework mount adapter.

Other limitations include the following:

- This feature is experimental.
    
- Documentation is somehow lacking.
    
- Passing props has some tricky limitations that are not intuitive at first.
    
- To my liking, it’s not quite fast enough for TDD. It’s not as fast as unit tests, and will probably never be. That’s the case for all in-browser component testing solutions that I’ve experimented with.
    

Using an experimental feature has some risks; its API may change drastically or may be deprecated. This and the lack of proper Angular support are, in my opinion, the main drawbacks. The good news is that it is “just” setup. Apart from the test harness, the rest remains plain old Playwright Test. You can pivot from Playwright Component Test to something else, like Storybook.

### …with Playwright and Storybook
Storybook is a popular tool that allows you to render your frontend components (and pages) in isolation to display them in a catalog. It’s perfect if you are building and maintaining a design system, but it’s also valuable if you don’t. Storybook makes components easier to share and document the reusable components of your application.

Components run outside the full application, without the need for a backend or other dependencies, giving you more control. It is performed with code that describes uses cases of the component, called **story**. This isolation is precisely what is interesting for automated testing.

There are three main solutions to do component testing with Storybook:

- Storybook’s test runner
    
    Based on Jest and Playwright, it will be superseded by the Vitest addon.
    
- Storybook’s Vitest addon
    
    It is actually using Vitest Browser Mode, an experimental feature that uses a Playwright-like Locator library and drives browsers with Playwright or WebdriverIO.
    
- Use our favorite end-to-end testing framework against Storybook catalog
    

As of now, I personally prefer the last solution. Here is why: instead of introducing another test runner, or a deep integration between Storybook and Playwright, I just perform end-to-end against Storybook pages.

The main benefit is that you can leverage your knowledge of Playwright and its features, and you get Storybook’s isolation, i.e., test components without the whole application.

Let’s adapt our greeting test to Storybook.

Greeting test with Storybook
```
import { test, expect } from '@playwright/test';
test('loads and displays greeting - with Storybook', async ({ page }) => {
  await page.goto('http://localhost:6006/iframe.html?id=greetingcomponent--default&viewMode=story');
  const button = page.getByRole('button', { name: 'Load Greeting' });
  await button.click();
  await expect(page.getByRole('heading')).toHaveText('hello there');
  await expect(button).toBeDisabled();
});
```

Except for the targeted URL, there is nothing special in Listing [11-13](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#PC18). The test code looks like a regular Playwright end-to-end test.

Note - Each Storybook story can be loaded in isolation via its canvas URL. To get the URL, look for the “Open canvas in new tab” or “Copy canvas link” icon (top-right of the preview panel).

My favorite use case is testing an already existing Storybook. A number of companies have a design system: a set of reusable UI components with consistent UX and branding. Some of them are public, like Google’s Material Design or Shopify’s Polaris.

Let’s take Shopify’s Polaris Storybook: [https://storybook.polaris.shopify.dev](https://storybook.polaris.shopify.dev/).

![[Pasted image 20261214121027.png]]

To test the **Autocomplete** component, we need its canvas URL. It will display the component only and nothing else. The perfect entry point for Playwright Test.

In our case the canvas URL is [https://storybook.polaris.shopify.dev/iframe.html?globals=&id=all-components-autocomplete--with-multiple-tags&viewMode=story](https://storybook.polaris.shopify.dev/iframe.html%253Fglobals%253D%2526id%253Dall-components-autocomplete%252D%252Dwith-multiple-tags%2526viewMode%253Dstory)

We can then create an end-to-end test on this URL to test the component. We can even generate the base of our test with the Playwright VS Code extension.

Shopify Autocomplete component
```
import { test, expect } from '@playwright/test';
test('Shopify Autocomplete component', async ({ page }) => {
  await page.goto(
    'https://storybook.polaris.shopify.dev/iframe.html?globals=&id=all-components-autocomplete--with-multiple-tags&viewMode=story'
  );
  await page.getByRole('button', { name: 'Remove Rustic' }).click();
  await page.getByRole('combobox', { name: 'Tags' }).click();
  await page.getByRole('option', { name: 'Antique' }).click();
  await page.getByRole('combobox', { name: 'Tags' }).fill('refurbished');
  await page.getByRole('combobox', { name: 'Tags' }).press('Enter');
  await expect(page.locator('#storybook-root')).toContainText(
    'AntiqueRefurbished'
  );
  await expect(page).toHaveScreenshot();
});
```

That’s it! An end-to-end test against a public Storybook component.

The main drawbacks of this technique are as follows:

- Storybook setup can be rather hard. You’ll need to write stories (component descriptions) for each component you want to test.
    
- It’s not possible to pass different props from the test itself. You should rely on Storybook stories to get different states of the component.
    
- Not quite fast enough for TDD.
    

My advice is to write tests with Storybook if you already have a catalog of components in place. If not, you may need to consider other solutions.

## Summary

In this chapter, we’ve seen

- How to use **Behavior-Driven Development** and benefit from Playwright Test
    
- Not only testing API but having a **unified testing experience**
    
- **Component testing** with different technical solutions
    

We’ve seen that the experimental Playwright Component Testing has its limitations. The first one being that it might not support the web framework you are using, notably Angular. You should also take into account that as of now, it is not under active development.

Component testing with Playwright Test and Storybook is easy to set up. That is, if you already use Storybook.

Another alternative is Vitest Browser Mode, a promising feature that offers a similar Developer eXperience to Playwright Test.

Component testing in a browser is still relatively new, and evolving. It is definitely something to watch closely.

Beyond end-to-end testing and component testing, you might also wonder if it is possible to use Playwright’s test framework for unit tests. It is possible, but maybe not the best choice as it lacks some key features. Mocking is missing, and this is especially troublesome if you want to mock module imports (i.e., require() or import). I only know of one code base that uses Playwright Test for unit testing: Playwright.

That’s right, the team uses Playwright Test to test their tool. The practice of using their own product is called dogfooding. It is not that rare in the computer industry. For example, in 1980, Apple asked their employees to stop using typewriters in favor of personal computers.

In the next and final chapter, we will discuss the testing strategy and the frameworks that you can use for your testing needs.

Footnotes

[1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml#Fn1_source)

[https://github.com/sand4rt/playwright-ct-angular](https://github.com/sand4rt/playwright-ct-angular)

