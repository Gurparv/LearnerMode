In this chapter, you’ll learn how to customize Playwright to fit your needs. Not only configuration, but all the different customization points to create your own test reporter, assertions, and more… Such tooling and utils are often called test harness. Test harness is the code we write to put a piece of software under test. There are many kinds of test harnesses like stubs, fixtures, and custom utility code. Having tailor-made tooling and utils allows you to focus on your tests.

## Custom expect
One thing you want to tune is assertions. Not only can it be personalized for better readability, but you can also create your own.

### Custom expect Message
You can personalize an assertion error message. It will make your tests clearer by giving an exact explanation of what failed and more context when assertions are not obvious.

expect message
```Typescript
test("better assertions", () => {
  // Arrange
  test.step("log in", () => {});
  // Act
  // ...
  // Assert
  expect(2, "to be 3: Adel, Filip, Frank").toBe(3); // custom expect message
});
```

In case the test has an error, the result gives the explanation of why the assertion failed

The error is much clearer
```
Running 1 test using 1 worker
  1) [chromium] › tests/assertions/better.spec.ts:3:1 › better assertions ──────────────────────────
    Error: to be 3: Adel, Filip, Frank
    expect(received).toBe(expected) // Object.is equality
    Expected: 3
    Received: 2
```

### Extend expect
A great way to make your tests clearer and more concise is to make your own assertions. It may be handy if you have specific things to check over and over, or more simply something that is complex to check with the existing assertions.

Assertions are called **matchers**, this is the vocabulary that is common with Jest and other test frameworks. Playwright assertions system took inspiration from Jest’s expect library. Playwright is largely compatible with this library, so some extensions originally meant for Jest works. Sure, nothing is guaranteed, so you should experiment for yourself to find what works or not.

Let’s use some matchers from `jest-extended`! This library adds additional matchers for more convenience, mainly adding checks on JavaScript Primitives (Array, Boolean, Date, …).

jest-extended.spec.ts
```Typescript
import { toBeFinite, toBeValidDate } from 'jest-extended';
import { test, expect as baseExpect } from '@playwright/test';
const expect = baseExpect.extend({ toBeFinite, toBeValidDate });
test('valid date', async () => {
  expect(new Date()).toBeValidDate();
  expect(new Date('01/01/2018')).toBeValidDate();
  expect(new Date('01/90/2018')).not.toBeValidDate();
});
test('passes when value is a finite number', () => {
  expect(1).toBeFinite();
  expect(Infinity).not.toBeFinite();
  expect(NaN).not.toBeFinite();
});
```

In this example in Listing [6-2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC3), we import and use two matchers (`toBeFinite, toBeValidDate`) to extend Playwright’s `expect`. Once this is done, it is as if these new matchers were parts of the API. Now let’s see how we can write our own matchers.

### Make Your Own CSS Matcher
Let’s say that you want to do something that has the reputation to not exist: testing CSS. More precisely, you want to test your layout and the relative positions of Elements. For example, this can be handy to verify that the menu is on the left of the main content on desktop, and has a different position on mobile.

I find it rather difficult to understand how to build a matcher, so let’s get help from TypeScript.

- The function should return a `MatcherReturnType` or a `Promise<MatcherReturnType>`if async. You probably want to have an async function, as it will allow you to resolve Locators and either make an action or call methods to get data from them. That is why all the web-first assertions are asynchronous.
- The arguments of a matcher function are way more lax. There is a “receiver” and other arguments of type any. The receiver is the parameter of the `expect()` function, while the rest is whatever you want.

In our case, we want a matcher that takes a second Locator as a parameter. This assertion means that the receiver `Locator` is at the right of the reference one. We now know the signature of our function, in Listing [6-3](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC4). That’s much easier.

toBeRightOf signature
```Typescript
async function toBeRightOf(
  locator: Locator,
  reference: Locator,
): Promise<MatcherReturnType>
```

The logic of our matcher in Listing [6-4](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC5) is as follows:

1.	We get the bounding box of each Locator. Lines 7–8.
2.	If any of the bounding boxes are missing, it’s a fail. This should only happen when the Locator has an issue. Remember, Locators are resolved only when we need them. In this case, when we get the bounding boxes.
3.	We do a little math on line 12 to check if the candidate Element is at the right of the other one.
4.	Notice line 15 that we need to take not into account by effectively inverting the result.

```Typescript title=layout-matchers.ts
export async function toBeRightOf(
  locator: Locator,
  reference: Locator,
): Promise<MatcherReturnType> {
  let pass: boolean;
  const candidateBox = await locator.boundingBox();
  const refBox = await reference.boundingBox();
  if (!candidateBox || !refBox) {
    pass = false;
  } else {
    pass = candidateBox.x >= refBox.x + refBox.width;
  }
  if (this.isNot) {
    pass = !pass;
  }
  const message = pass ? () => 'wouhou' : () => 'nope';
  return {
    message,
    pass,
  };
}
export async function toBeLeftOf(
  locator: Locator,
  reference: Locator,
): Promise<MatcherReturnType> {
// ...
```

Our layout matchers are ready, but what if we want to use them along Playwright’s matchers and also `jest-extended`?

### Compose Your Matchers Collection
It is rather easy to centralize all your custom matchers in one place. You just need to import matchers and extend the Playwright expect, before re-exporting the result as seen in Listing [6-4a](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC6).

```Typescript title=my-expect.ts
import { expect as baseExpect } from '@playwright/test';
import { toBeFinite, toBeValidDate } from 'jest-extended';
import * as layoutMatchers from './layout-matchers';
export const expect = baseExpect.extend({
  toBeFinite,
  toBeValidDate,
  ...layoutMatchers,
});
```

Then simply import your custom enriched expect instead of Playwright’s one (Listing [6-5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC7)).

```Typescript title=expect-collection.spec.ts
import { test } from '@playwright/test';
import { expect } from './my-expect';
test('valid date', async () => {
  expect(new Date()).toBeValidDate();
  expect(new Date('01/01/2018')).toBeValidDate();
  expect(new Date('01/90/2018')).not.toBeValidDate();
});
test('passes when value is a finite number', () => {
  expect(1).toBeFinite();
  expect(Infinity).not.toBeFinite();
  expect(NaN).not.toBeFinite();
});
test('layout', async ({ page }) => {
  await page.setContent(`
  <table>
    <tr><td id='7'>7</td><td id='8'>8</td><td id='9'>9</td></tr>
    <tr><td id='4'>4</td><td id='5'>Reference text</td><td id='6'>6</td></tr>
    <tr><td id='1'>1</td><td id='2'>2</td><td id='3'>3</td></tr>
  </table>`);
  await expect(page.getByText('6')).toBeRightOf(
    page.getByText('Reference text'),
  );
});
```

## Reporters
Test reporters are vital because they give the most information about a test run. The difficulty is sometimes getting the right information, in the right format. Especially when your system needs to communicate with another software.

Test results are useful information, so they should be easily accessible via a static URL, in your Continuous Integration tool, or in a Pull Request web page. Reports provide a clear overview as well as valuable details, and they are often the first step to fixing failed tests.

### Add Extra Information
Before adding new reporters, we can leverage the standard one and add more information to the test results.

#### Tags
We’ve seen earlier that tags can be used to filter tests to execute. Tags also convey information and ease the reading of reports. For example, you can filter results by tagging in the HTML reporter.

Keep in mind that tags must start with `@`. Also, you are not limited to one tag per test: the `tag`parameter accepts a tag or an array of tags.

Adding tags
```Typescript
import test from "@playwright/test";
test.describe("1", { tag: ["@TV", "@slow] }, () => {
  test("one", () => {});
});
```

#### Annotate
Annotations allow adding one or more information to your reports with an arbitrary type and `description`. This is handy to display additional context for the test, or pass data along for a reporter to process.

Single annotation
```Typescript
test(
  'annotation',
  {
    annotation: {
      type: 'issue',
      description: 'https://github.com/microsoft/playwright/issues/23180',
    },
  },
  async () => {
    // ...
  },
);
```

Playwright’s HTML reporter displays annotations and changes URLs into links.

Several annotations in HTML report
![[Pasted image 20261213115218.png]]

To hide an annotation from display, `prefix` its type with an underscore. Notice how `_hidden` is defined in Listing 6-7a but not shown in Figure 6-1.

Several annotations
```Typescript
test(
  'Several annotations',
  {
    annotation: [
      {
        type: 'issue',
        description:
          'https://github.com/microsoft/playwright/issues/23180',
      },
      {
        type: 'comment',
        description:
          ' Annotations can be used to add arbitrary content',
      },
      {
        type: '_hidden',
        description: 'https://en.wikipedia.org/wiki/The_Game_(mind_game)',
      },
    ],
  },
  async () => {
    // ...
  },
);
```

#### Attach
If you want to add data rather than just additional hints on a test, you can attach a file.

This can be either a file on the local system or it can be created in-memory (from a string or Buffer). In Listing [6-8](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC11), we will attach Axe scan results.

Axe allows performing automatic accessibility testing. It will help you catch accessibility issues early. For example, form elements without label, images without alternative text, poor color contrast that makes text hard to read… I suggest you adding Axe to your personal toolbox as it helps you to make better applications, and its integration with Playwright is trivial.

In Listing [6-8](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC11), we perform an Axe scan on lines 8–10. Note that it can be refactored to a custom fixture or a helper function. Then in line 12, we use testInfo.attach to simply add the Axe scan result as a JSON file.

Perform an Axe scan and attach its result
```Typescript
import { test } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';
import { AxeResults } from 'axe-core';
test('example with attachment', async ({ page }, testInfo) => {
  await page.goto('https://emma11y.github.io/tester-a11y/cas-pratique-5');
  const accessibilityScanResults: AxeResults = await new AxeBuilder({
    page,
  }).analyze();
  await testInfo.attach('accessibility-scan-results', {
    body: JSON.stringify(accessibilityScanResults, null, 2),
    contentType: 'application/json',
  });
});
```

Playwright Test attaches files in the same manner when adding a Trace file or image snapshots. The built-in HTML reporter will display attachments along with the test results.

#### HTML Report Title
Some reporter will take additional parameters when added with `playwright.config.ts`. In this case, it must be written as a **tuple**.

HTML reporter with a title
```Typescript 
import { defineConfig } from '@playwright/test';
export default defineConfig({
  reporter: [['html', { title: 'Custom test run #1028' }]]
});
```

If a title is defined, it will be displayed in the generated HTML report. Note that the text will be linkified.

Note - A tuple is an Array of fixed structure and length. For example, `[x, y, z]`.

### Third-Party Reporters

All kinds of third-party reporters exist. There are reporters that will notify you on Slack, Teams, by email… If you are using a system holding your test results, there are reporters for Allure, ReportPortal, Xray, and more. There are also alternatives for human-readable reports that come as a replacement to the HTML reporter, like Monocart Reporter.

![[Pasted image 20261213115835.png]]

Reporters often offer configuration points as **tuple**. You can see in Listing [6-10](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC13) the configuration of playwright-slack-report.

playwright-slack-report configuration
```Typescript
import { defineConfig } from '@playwright/test';
export default defineConfig({
  reporter: [
    [
      "./node_modules/playwright-slack-report/dist/src/SlackReporter.js",
      {
        channels: ["pw-tests", "ci"], // provide one or more Slack channels
        sendResults: "always", // "always" , "on-failure", "off"
      },
    ],
  ],
});
```

Find more third-party reporters on Awesome Playwright: [https://mxschmitt.github.io/awesome-playwright/#reporters](https://mxschmitt.github.io/awesome-playwright/%2523reporters).

### Write Your Own
Writing your own reporter is not as difficult as it seems. It may be handy to report specific information to humans, or test results to a specific tool. In this part, we will write an Axe reporter that takes the attachments from earlier on and displays them as HTML.

For that, we simply have to implement the `Reporter` interface from Playwright. The test runner can then call our custom reporter on different events during the tests execution. All methods are optional, so it is up to us to choose which methods are useful for our reporter.

![[Pasted image 20261213120000.png]]


The calls lifecycle is as follows:
- **onBegin/onEnd** when the main test suite starts and ends
- **onTestBegin/onTestEnd** on each test
- **onStepBegin/onStepEnd** on each step, if any
- **onExit** before the test runner exits

Our Axe reporter will perform the following actions:
- Clean the report folder **onBegin**.
- Look for Axe scan result `attachment` **onTestEnd**, then create an HTML report thanks to the `axe-html-reporter` npm module.
- Display a message **onEnd**.

Our very own reporter
```Typescript
class MyReporter implements Reporter {
  path: string;
  constructor(options: { path?: string } = {}) {
    this.path = options.path ?? DEFAULT_PATH;
    console.log(`my-awesome-reporter path set to ${this.path}`);
  }
  onBegin(config: FullConfig, suite: Suite) {
    console.log(`Starting the run with ${suite.allTests().length} tests`);
    rm(this.path, { recursive: true }, () => {});
  }
  onTestEnd(test: TestCase, result: TestResult) {
    const attachment = result.attachments.find(
      (a) => a.name === 'accessibility-scan-results',
    );
    if (!attachment?.body) {
      return;
    }
    const scanResults: AxeResults = JSON.parse(attachment.body.toString());
    if (scanResults.violations.length === 0) {
      console.log(`${test.title} accessibility passed`);
      return;
    }
    console.log(`${test.title} accessibility failed`);
    createHtmlReport({
      results: scanResults,
      options: {
        reportFileName: `${test.id}.html`,
        outputDir: this.path,
      },
    });
  }
  async onEnd(result: FullResult) {
    console.log('To view the reports, run:');
    console.log(
      chalk.cyan(`
  npx serve ${this.path}
`),
    );
  }
}
export default MyReporter;
```

Notice the constructor on line 4 of Listing [6-11](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC14). It takes a path option that can be set in `playwright.config.ts`.

```Typescript
export default defineConfig({
  reporter: [['./myreporter/my-awesome-reporter.ts', { path: 'reports' }]],
});
```

## Test Data
This library will help you create realistic but fake data for your tests such as name, postal address, email… In different languages. For that, you will be using different functions that will randomly generate the data for you. These functions are grouped by categories: person, airline, animal, phone number. This is perfect to fill a form with something else than “Jane Doe”.

Using Faker with Playwright is straightforward; you just have to generate your data and write your tests as usual. Consider Listing [6-12](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC16) with different usages. Notice here that we chose to generate test data with the fr locale; this can be adjusted to your needs, or you may want a random locale.

Faker example with name, date, address, …
```Typescript
import { faker } from '@faker-js/faker/locale/fr';
import { expect, test } from '@playwright/test';
test('should create an account', async ({ page }) => {
  const dateBirth = faker.date.birthdate().toISOString().split('T')[0];
  await page.goto('https://practicesoftwaretesting.com/auth/register');
  await page.getByLabel('First name').fill(faker.person.firstName());
  await page.getByLabel('Last name').fill(faker.person.lastName());
  await page.getByLabel('Date of Birth').fill(dateBirth);
  await page.getByLabel('Street').fill(faker.location.streetAddress());
  await page.getByLabel('Postal Code').fill(faker.location.zipCode());
  await page.getByLabel('City').fill(faker.location.city());
  await page.getByLabel('Phone').fill(faker.phone.number());
  await page.getByLabel('Email').fill(faker.internet.email());
});
```

Faker will give you more realistic tests and may uncover problems that you would not detect otherwise. Here are some examples prone to bugs:

- Most family names are made of one character in China, like “Li” (李). 
- Even when using Roman letters, one- or two-letter names are common. It means it’s probably a bad idea to check for a minimal length.
- Many Indo-European languages have diacritics that may mess up with your encoding or rendering, like Jean-François.
- Here is a valid email address: lm1sds67@yahoo.co.jp. Does your home-made Regex take into account these kinds of domain names?
- German is very wordy, contrary to Chinese that is very compact (most words are two characters). This may break your styling.

i18n is hard because diversity is hard. Even if your app is meant for one specific demographic in one country, the reality is that people come from many different horizons. It means you sometimes have to think a little bit more than yourself and immediate surroundings, as they are probably not representative of the diversity of the real world. The least we could do is to not harm or exclude people with the software that we are writing.

It can be a problem that Faker creates new data on every call. You have three techniques for that (read along Listing [6-13](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC17)).

1.	If it doesn’t cause any issue, leave it as is.
2.	Reuse the same value for the expected result if needed.
3.	Set the seed. Pseudo-random generators generally use a seed value. If you set the same seed value, you’ll get the same data. This is a bit like rolling a die and using its value every time.

Faker.js reproducible tests
```Typescript
test.describe('reproducible tests', () => {
  // 3. Re-seed the faker instance to guarantee test independance.
  test.afterEach(() => {
    faker.seed();
  });
  test('Reuse value for assertion', async ({ page }) => {
    const firstName = faker.person.firstName();
    const welcomeLocator = page.locator('.something');
    await page.goto('/');
    await page.getByLabel('First name').fill(firstName);
    // ...
    // 2. Reuse the generated value
    await expect(welcomeLocator).toContainText(firstName);
  });
  test('Seed', async ({ page }) => {
    // 3. Seed our faker instance with some static number.
    faker.seed(123);
    await page.goto('https://practicesoftwaretesting.com/auth/register');
    const dateBirth = faker.date.birthdate().toISOString().split('T')[0];
    await page.getByLabel('First name').fill(faker.person.firstName());
    await page.getByLabel('Last name').fill(faker.person.lastName());
    await page.getByLabel('Date of Birth').fill(dateBirth);
    await page.getByLabel('Street').fill(faker.location.streetAddress());
    await page.getByLabel('Postal Code').fill(faker.location.zipCode());
    await page.getByLabel('City').fill(faker.location.city());
    await page.getByLabel('Phone').fill(faker.phone.number());
    await page.getByLabel('Email').fill(faker.internet.email());
  });
});
```

### Define Test Cases in JSON or CSV
Because Playwright Test is running in Node.js, you have the flexibility to leverage this and extend your tests with regular Node.js code. It means that you can feed your tests with all kinds of data sources and setups: read from a file, set up a database, call a server…

An easy and elegant solution is to set test data into a JSON file, as you will be able to import it directly, as seen in Listing [6-14](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC18).

Import test data from JSON
```Typescript
import { expect, test } from '@playwright/test';
import testData from './test-data.json' with { type: 'json' };
test('JSON', async ({}) => {
  expect(testData.username).toBe('test_user');
  expect(testData.role).toBe('admin');
});
```

In this second example (Listing [6-15](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC19)), we read a CSV file thanks to the `csv-parse` library.

Import test data from CSV
```Typescript
import { expect, test } from '@playwright/test';
import { parse } from 'csv-parse/sync';
import { readFileSync } from 'fs';
import path from 'path';
test.describe('CSV', () => {
  const records = parse(readFileSync('./tests/input.csv'), {
    columns: true,
    delimiter: ';',
    cast: true,
  });
  const record = records[0];
  test(`foo`, () => {
    expect(record.some_value + record.another_value).toEqual(record.total);
  });
});
```

### Parametrize Tests

Getting test data from a dedicated source is very flexible. You can generate data from a library like Faker or your own test data factory, you can import data or simply start by extracting constants.

We can go further: parametrize data, expected value, and test name. And do it for a list of tests.

We can enrich the example of Listing [6-15](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC19) and run different tests for the data described in `input.csv`. By calling the `test` method on each line of the CSV file, we effectively create different test cases.

Import test data from CSV
```Typescript
import { expect, test } from '@playwright/test';
import { parse } from 'csv-parse/sync';
import { readFileSync } from 'fs';
import path from 'path';
test.describe('CSV', () => {
  const records = parse(readFileSync('./tests/input.csv'), {
    columns: true,
    delimiter: ';',
    cast: true,
  });
  for (const record of records) {
    test(`foo: ${record.test_case}`, () => {
      expect(record.some_value + record.another_value).toEqual(
        record.total,
      );
    });
  }
});
```

This is a great pattern because we can reuse the same code to test several different cases. Another usage could be testing a page with different devices, but it’s more efficient to use projects for that.

### Parametrize Projects with Test Options
Remember, we’ve said previously that projects are groups of tests with the same configuration. It means a group of tests can share the same testing data. Let’s see how we can achieve that.

First, let’s modify the test method to add our test data. Notice that we define the `TestOptions` type in line 3 of Listing [6-17](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC21). This helps us to be type-safe.

```Typescript title=my-test.ts
import { test as base } from '@playwright/test';
export type TestOptions = {
  person: string;
};
export const test = base.extend<TestOptions>({
  person: 'John',
});
```

We successfully injected `person` by extending `test`. In our spec file, we just need to import our extended test instead of the Playwright base one.

Using the modified test method
```Typescript
import { expect } from '@playwright/test';
import { test } from './my-test';
test('default value', async ({ person }) => {
  expect('John').toBe(person);
});
```

Great, but it is hard-coded in our overridden `test`. By declaring our variable as an option, we can make it configurable in the Playwright configuration file (see Listing [6-18](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml#PC23)). We can then set the value in a project!

```Typescript title=my-test.ts
import { test as base } from '@playwright/test';
export type TestOptions = {
  person: string;
};
export const test = base.extend<TestOptions>({
  person: ['John', { option: true }],
});
```

Listing 6-18a - `playwright.config.ts` project sets a person option
```Typescript
use: { ...devices['Desktop Chrome'], person: 'Alice' },

```

The usage in the spec file doesn’t change. Notice that the value is now the one set up by the project, and not the default one defined in our modified test.

```Typescript title=example.test.ts
import { expect } from '@playwright/test';
import { test } from './my-test';
test('default value', async ({ person }) => {
  expect('Alice').toBe(person);
});
```

We performed a Dependency Injection by extending `test`; that’s actually one of the use cases of test fixtures. We will see in the next chapter that Playwright Test’s fixtures are much more than that.

## Summary
In this part, we’ve seen
- How to write our own expect matchers
- How to extend expect and get a collection of matchers
- Third-party reporters and test attachments to get a better grasp on our results
- Parametrize tests are an easy way to keep the code simple and have several test cases

Fixtures are the preferred way to extend tests and set the testing environment easily. They are a key part of Playwright; that’s why, we will see fixtures in detail in the following chapter.

