In manufacturing, test fixtures are physical devices that create a controlled environment for testing. They allow standard conditions for repeatable and reliable tests. These pieces of equipment can make a test harness to contain the component under test, set up specific conditions that are always the same, add measurements…

![[Pasted image 20261212092841.png]]

In software, fixtures are usually pieces of code that set up state and data before each test, with optional cleanup after each. The traditional approach is to use test hooks like `beforeAll, afterAll, beforeEach, and afterEach`. We will see in this chapter that there are more than testing hooks.

We will use a **practical** example where Playwright Test fixtures improve test readability, make setup and teardown easier, and group your tests by their meaning instead of their technical setup. You are already using fixtures daily: `page, context, or baseURL` are fixtures. This chapter also details the popular Page Object Model design pattern, and how to integrate it as fixtures with Playwright.

### Improve Your Tests with Fixtures
It is important to refactor existing code regularly to make it clearer and more maintainable. Every so often some code looks terrible, but remember that maybe it was written by someone else, or maybe it was yourself from the past. Anyway, they did the best they could, given their knowledge and resources at that time. Let’s take a few existing tests and improve them, step by step.

Note
Go check the git repository that accompanies this book to explore the full example.
[https://github.com/Apress/Practical-Playwright-Test](https://github.com/Apress/Practical-Playwright-Test)

The existing tests in our example are rather simple; they verify sign in to an application with different roles. They do not use custom fixtures, but they do use the built-in page fixture. We have two files that require your attention: `home.spec.ts` and `settings.spec.ts`.

```Typescript title=home.spec.ts
import { expect, test } from '@playwright/test';

test.describe('normal user', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/signin');
    await page.getByRole('textbox', { name: 'Username:' }).fill('user');
    await page.getByRole('textbox', { name: 'Password:' }).fill('user123');
    await page.getByRole('button', { name: 'Sign In' }).click();
    await expect(
      page.getByRole('heading', { name: 'Welcome to the App!' }),
    ).toBeVisible();
  });
  test.afterEach(async ({ page }) => {
    await page.getByRole('button', { name: 'Logout' }).click();
  });

  test('home should say hello', async ({ page }) => {
    await page.goto('/');
    await expect(page.getByRole('heading', { level: 2 })).toHaveText(
      'Hi user! 👋',
    );
  });

  // ...
});

test.describe('admin user', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/signin');
    await page.getByRole('textbox', { name: 'Username:' }).fill('admin');
    await page
      .getByRole('textbox', { name: 'Password:' })
      .fill('admin123');
    await page.getByRole('button', { name: 'Sign In' }).click();
    await expect(
      page.getByRole('heading', { name: 'Welcome to the App!' }),
    ).toBeVisible();
  });
  test.afterEach(async ({ page }) => {
    await page.getByRole('button', { name: 'Logout' }).click();
  });

  test('home should say hello admin', async ({ page }) => {
    await page.goto('/');
    await expect(page.getByRole('heading', { level: 2 })).toHaveText(
      'Hello admin.',
    );
    await expect(
      page.getByRole('link', { name: 'Settings' }),
    ).toBeVisible();
  });

  test('settings page should display when admin', async ({ page }) => {
    await page.goto('/settings');
    await expect(page.getByRole('heading', { level: 1 })).toContainText(
      'Settings',
    );
  });
});
```

```Typescript title=settings.spec.ts
import { test, expect } from '@playwright/test';

test.describe('settings', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/signin');
    await page.getByRole('textbox', { name: 'Username:' }).fill('admin');
    await page
      .getByRole('textbox', { name: 'Password:' })
      .fill('admin123');
    await page.getByRole('button', { name: 'Sign In' }).click();
    await expect(
      page.getByRole('heading', { name: 'Welcome to the App!' }),
    ).toBeVisible();
  });
  test.afterEach(async ({ page }) => {
    await page.getByRole('button', { name: 'Logout' }).click();
  });

  test('should display options', async ({ page }) => {
    await page.goto('/settings');
    await expect(
      page.getByRole('heading', { name: 'Application Settings' }),
    ).toBeVisible();
    await expect(
      page.getByRole('heading', { name: 'User Management' }),
    ).toBeVisible();
    await expect(
      page.getByRole('heading', { name: 'System Configuration' }),
    ).toBeVisible();
  });
});
```

A few things are off:
- The tests are quite verbose, and the same admin login logic is repeated in the home and settings tests.
- Home tests are scattered in two describe blocks. It does not work well here, as our intent is to check the home in different cases.
- A test case for settings is in the home test file!?

Not great, not terrible. While some code repetition in tests is not a big deal, this is probably too much and will become a problem when we want to add new tests. Moreover, the tests are organized by the users logged in; I would personally prefer to organize them differently. This refactoring will lay out better bases for future tests. Time to level up and leverage fixtures to make the tests clearer.

### Your First Fixture
Fixtures are alternatives to traditional testing hooks like `beforeEach(), afterEach()`. Let’s write a simple fixture and see what the differences are.

To create our first fixture, we need to extend the `test` Object.
```Typescript title=my-test.ts
import { test as base } from '@playwright/test';
import { faker } from '@faker-js/faker/locale/fr';

export const test = base.extend<{ myFixture: string }>({
  myFixture: async ({}, use) => {
    console.log('Setup');
    await use(faker.person.firstName());
    console.log('Teardown');
  },
});
```

In Listing 7-3
- Line 4: We use the `test.extend()` function.
- Line 4: We define the fixture `myFixture`.
- Line 6: `use()` is when the test will actually run, and this is where we inject the first name.

Now, we need to import the overridden `test` Object in our tests and add our new fixture in the same manner as we do for built-in fixtures like `page`. Fixtures are on-demand; they will be active only when you add them to your test parameters.

```Typescript title=example1.spec.ts
import { test } from './my-test';

test('example test', async ({ myFixture }) => {
  console.log(`Hello I'm ${myFixture}!`);
});
```

The test in Listing [7-4](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_7_Chapter.xhtml#PC4) retrieves what you passed in `use()` to display it.

Let’s see the output when we run the test:
```
Setup
Hello I'm Suzon!
Teardown
```

Notice how the code before and after `use()` are setup and teardown, just like `beforeEach()` and `afterEach()`.

![[Pasted image 20261212094450.png]]

Fixtures do the same preparation job as `beforeEach` and `afterEach`, except that they are not bound to a `describe` block! We can now improve our tests with this new knowledge.

## ### Decoupling Setup and Test

OK, back to our tests. We could extract helper functions for login and logout, but even if it is an improvement, it is far from ideal. We will instead create fixtures to set up the test context for us.

Let’s move the setup and teardown (i.e., `beforeEach()`, `afterEach()`) for user login into a fixture.

```Typescript title=my-test.ts
import { test as base, expect, Page } from '@playwright/test';
type MyFixtures = {
  loggedInPage: Page;
  loggedInAdminPage: Page;
};
export const test = base.extend<MyFixtures>({
  loggedInPage: async ({ page }, use) => {
    await page.goto('/signin');
    await page.getByRole('textbox', { name: 'Username:' }).fill('user');
    await page.getByRole('textbox', { name: 'Password:' }).fill('user123');
    await page.getByRole('button', { name: 'Sign In' }).click();
    await expect(
      page.getByRole('heading', { name: 'Welcome to the App!' }),
    ).toBeVisible();
    await use(page);
    await page.getByRole('button', { name: 'Logout' }).click();
  },
  loggedInAdminPage: async ({ page }, use) => {
    // ...
  },
});
export { expect } from '@playwright/test';
```

Notice in Listing [7-5](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_7_Chapter.xhtml#PC6) that we define the `MyFixtures` type to help TypeScript figure out what is added in the tests with our fixtures. Put in other words, it’s the type of what is in `use()`.

We do the same with a `loggedInAdminPage` fixture. Then we can make a first rewrite of our home test by simply removing the `beforeEach()` and `afterEach()` for their fixture counterpart.

```Typescript title=home.spec.ts
import { expect, test } from './my-test';
test.describe('normal user', () => {
  test('home should say hello', async ({ loggedInPage: page }) => {
    await page.goto('/');
    await expect(page.getByRole('heading', { level: 2 })).toHaveText(
      'Hi user! A black hand symbol on a white background, commonly used to indicate a stop or caution sign.',
    );
  });
  // ...
});
test.describe('admin user', () => {
  test('home should say hello admin', async ({
    loggedInAdminPage: page,
  }) => {
    await page.goto('/');
    await expect(page.getByRole('heading', { level: 2 })).toHaveText(
      'Hello admin.',
    );
    await expect(
      page.getByRole('link', { name: 'Settings' }),
    ).toBeVisible();
  });
  test('settings page should display when admin', async ({
    loggedInAdminPage: page,
  }) => {
    await page.goto('/settings');
    await expect(page.getByRole('heading', { level: 1 })).toContainText(
      'Settings',
    );
  });
});
```

The test is shorter while keeping its meaning. But we can go further and get rid of the “normal user” and “admin user” describe blocks. Because the setup and teardown are not linked to these blocks, we can now reorganize them as we wish. We’ll also move back the “settings page should display” test. Listing [7-7](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_7_Chapter.xhtml#PC8) shows the final result of our refactoring.

`home.spec.ts` refactored

```Typescript title=home.spec.ts
import { expect, test } from './my-test';
test.describe('home', () => {
  test('should say hello', async ({ loggedInPage: page }) => {
    await page.goto('/');
    await expect(page.getByRole('heading', { level: 2 })).toHaveText(
      'Hi user! A black hand symbol with fingers spread apart, resembling a stop or caution gesture. The background is white, providing contrast to the symbol.',
    );
  });
  // ...
  test('should say hello when admin', async ({
    loggedInAdminPage: page,
  }) => {
    await page.goto('/');
    await expect(page.getByRole('heading', { level: 2 })).toHaveText(
      'Hello admin.',
    );
    await expect(
      page.getByRole('link', { name: 'Settings' }),
    ).toBeVisible();
  });
});
```

`settings.spec.ts` refactored
```Typescript tile=settings.spec.ts
import { expect, test } from './my-test';
test.describe('settings', () => {
  test('settings page should display when admin', async ({
    loggedInAdminPage: page,
  }) => {
    await page.goto('/settings');
    await expect(page.getByRole('heading', { level: 1 })).toContainText(
      'Settings',
    );
  });
  test('should display options', async ({ loggedInAdminPage: page }) => {
    await page.goto('/settings');
    await expect(
      page.getByRole('heading', { name: 'Application Settings' }),
    ).toBeVisible();
    await expect(
      page.getByRole('heading', { name: 'User Management' }),
    ).toBeVisible();
    await expect(
      page.getByRole('heading', { name: 'System Configuration' }),
    ).toBeVisible();
  });
});
```

If you prefer a user/admin dichotomy, this is fine too. The key point is that now you can organize your tests by their meaning, what makes sense to you, and not their common technical setup.

### Composition
There is yet another characteristic of fixtures that is useful to improve tests. Maybe you noticed, our `loggedInPage` and `loggedInAdminPage` are using fixtures too! Moreover, a fixture can depend on another custom fixture.

Fixture dependencies
```Typescript
import { test as base } from '@playwright/test';
type MyFixtures = {
  one: string;
  two: string;
};
export const test = base.extend<MyFixtures>({
  one: async ({}, use) => {
    await use('Hello');
  },
  two: async ({ one }, use) => {
    await use(`${one} world`);
  },
});
```

In Listing [7-9](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_7_Chapter.xhtml#PC10), the fixture two transparently relies on fixture `one`. It’s the same thing for our previous fixture `loggedInPage` that uses `page`, a built-in fixture that itself is based on `context`. Even better, the test does not need to know about the fixture “one”.

Fixtures dependencies usage
```Typescript 
import { test as base } from '@playwright/test';
test('dependency', async ({ two }) => {
  console.log(two); // "Hello world"
});
```

### Wrap-Up
Test fixtures are an alternative to test hooks, with some unique characteristics. We’ve seen the following key benefits:
- Encapsulation
- Decoupling
- On-demand
- Composition
Encapsulation allows having setup and teardown in the same function. This makes the reuse of fixtures much easier.

Fixtures and tests are decoupled. This means that you are not bound to describe block anymore to set up tests, and can organize tests logically rather than by common setup.

Because they are on-demand, fixtures will not clutter tests unnecessarily. There are no risks of slowing down tests because of the number of reusable fixtures you defined.

Fixtures can transparently rely on other fixtures by composition. No more hassle with complex before/after code that must be set in the right order.

## Page Object Model

The Page Object Model is a design pattern that was popularized by Selenium WebDriver. It consists of using objects that represent areas of the web application under testing, be it a page or even something smaller. To be precise, the Page Object represents the services offered by a page as methods.

### POM Class

With Playwright, POMs are usually written as a TypeScript class that takes `page` as a constructor parameter. Listing [7-11](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_7_Chapter.xhtml#PC12) may appear lengthy but is very simple.

POM class
```Typescript
import { expect, type Page } from '@playwright/test';
export class CheckoutPage {
  readonly page: Page;
  constructor(page: Page) {
    this.page = page;
  }
  async fill() {
    await this.page
      .getByPlaceholder('email@example.com')
      .fill('user@example.com');
    await this.page.getByPlaceholder('Full name').fill('John Doe');
    await this.page
      .getByRole('button', { name: 'Enter address manually' })
      .click();
    await this.page.getByPlaceholder('Address line 1').fill('adress');
    await this.page.getByPlaceholder('Postal code').fill('10000');
    await this.page.getByPlaceholder('City').fill('City');
    await this.page
      .getByPlaceholder('1234 1234 1234')
      .fill('4242 4242 4242 4242');
    await this.page.getByPlaceholder('MM / YY').fill('01 / 28');
    await this.page.getByPlaceholder('CVC').fill('123');
  }
  async submit() {
    await this.page.getByTestId('hosted-payment-submit-button').click();
    await expect(
      this.page.getByTestId('submit-button-success'),
    ).toBeVisible();
  }
}
```

Our `CheckoutPage` class in Listing 7-11 exposes two methods: `fill` and `submit`. They represent services that the page offers, namely, filling out a valid payment form and submitting it. When using both methods, you’ve performed a payment. We can also add Locators as members of the class, just for convenience.

The advantages of the Page Object Model (POM) are as follows:
- Reduction of duplicated code…
- …which means there is only one place to fix if the tested application changes.
- Readability. Selenium selectors are often difficult to read (think XPath or CSS selectors) and may depend upon the implementation details. An extra abstraction is welcome in this case; this may be one strong point of using POM with Selenium WebDriver. I will argue that it’s less the case with Playwright.

In its original form, the pattern supposed that a Page Object should return a Page Object. Being originally used in Java several years ago, it also encouraged class inheritance. With the years passing by, and our practices changing, it seems these recommendations are not used anymore.

Now that we defined the class, we can instantiate it and use the methods of our Page Object to interact with our application.

Page Object usage
```Typescript
import { test, expect } from '@playwright/test';
import { CheckoutPage } from './checkout-page';
test('checkout', async ({ page }) => {
  await page.goto('/checkout');
  const checkoutPage = new CheckoutPage(page);
  await checkoutPage.fill();
  await checkoutPage.submit();
  // ...
});
```

### POM with Fixture
Just like we used fixtures to initialize and add test data, we can conveniently instantiate our Page Object and pass it to the test. This allows us to delegate the creation of the Page Object to the fixture, making the test code more concise.

Note in Listing [7-13](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_7_Chapter.xhtml#PC14) the addition of typing to ease the usage of fixtures. We add an instance of `CheckoutPage`, so that’s the type of the fixture.

Fixture allows us to instantiate the POM class
```Typescript
import { test as base, expect } from '@playwright/test';
import { CheckoutPage } from './checkout-page';
// Declare the types of your fixtures.
type MyFixtures = {
  checkoutPage: CheckoutPage;
};
export const test = base.extend<MyFixtures>({
  checkoutPage: async ({ page }, use) => {
    const checkoutPage = new CheckoutPage(page);
    await use(checkoutPage);
    // Clean up if any
  },
});
export { expect } from '@playwright/test';
```

The result is a simple-to-use fixture. We don’t even need to care how checkoutPage was created, and TypeScript will help your IDE auto-complete to discover the POM methods.

Fixture usage
```Typescript
import { test, expect } from './fixtures';
test('checkout', async ({ page, checkoutPage }) => {
  await page.goto('/checkout');
  await checkoutPage.fill();
  await checkoutPage.submit();
  // ...
  await expect(page.getByRole('heading')).toContainText('Thank you!');
});
```

Using fixtures has several advantages. The POM is instantiated on-demand when you use the `checkoutPage`. You can perform setup and teardown in the fixture as needed, giving you great control over the lifecycle of the POM Object. Lastly, you still can use page: in our example, the checkout happens on the very same page. This is a good example of fixture composition.

## More Fixtures Usages
This part lists some more advanced scenarios that we haven’t mentioned yet. In addition to this chapter, I advise you to consult the official documentation. It lists even more details like overriding built-in fixtures, worker fixtures, timeouts, and so on.

### Injecting Test Data
It’s easy to use a fixture to add testing data conveniently, on-demand.

userData fixture
```Typescript
import { test as base } from '@playwright/test';
type MyFixtures = {
  userData: { firstName: string; lastName: string };
};
export const test = base.extend<MyFixtures>({
  userData: async ({}, use) => {
    const person = {
      firstName: 'Jane',
      lastName: 'Doe',
    };
    await use(person);
  },
});
```

Our custom fixture is accessible the same way as usual. Notice in Listing [7-15](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_7_Chapter.xhtml#PC16) that we define the `MyFixtures` type to help TypeScript figure out what is added in the tests with our fixtures. Put in other words, it’s the type of what is in `use()`.

userData fixture
```Typescript
test('get started link', async ({ page, userData }) => {
  // ...
  await locator.fill(userData.firstName);
});
```

That’s already usable and interesting, but let’s go one step further and generate our test data with Faker! We saw in the previous chapter that Faker can help us to generate realistic data, such as a person’s name or address. The test remains unchanged.

Populate userData fixture
```Typescript
import { faker } from '@faker-js/faker/locale/de';
import { test as base } from '@playwright/test';
type MyFixtures = {
  userData: { firstName: string; lastName: string };
};
export const test = base.extend<MyFixtures>({
  userData: async ({}, use) => {
    const person = {
      firstName: faker.person.firstName(),
      lastName: faker.person.lastName(),
    };
    await use(person);
  },
});
```

Remember the Arrange Act Assert pattern? Here is a refresher:
- **Arrange** prepares the environment and data for the test case.
- **Act** performs an action that will create a change.
- **Assert** checks that the state of the web app is as expected.

Creating the test data like we did in our `userData` is part of the Arrange step. By having the generation of test data in a fixture, you can focus on your test itself and not worry about setup code too much.

### Automatic Fixtures
We can make a variant of a fixture that will be added to every test without explicitly adding it. For that, we just need to add the `auto` option. It means the fixture will be automatically added when using this test Object.

forEachTest automatic fixture
```Typescript
import { test as base, expect } from '@playwright/test';
export const test = base.extend<{ forEachTest: void }>({
  forEachTest: [
    async ({}, use) => {
      console.log('setup');
      await use();
      console.log('teardown');
    },
    { auto: true },
  ], // automatically starts for every test.
});
```

Note the funky tuple syntax. In the same way as reporters with options, we now set the fixture to an Array made of the function and an option Object.

As seen in Listing [7-19](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_7_Chapter.xhtml#PC20), the usage is simple: you have nothing to do as long as you are importing and using the extended `test` Object. Unlike other fixtures that are set up on demand, our new `forEachTest` is an automatic fixture.
```Typescript
import { test, expect } from './myTest';
test('basic', async ({}) => {
  console.log('test');
});
```

Automatic fixture usage
Automatic fixtures can be useful for use cases like test annotations, logging, … Consider automatic fixtures like a `beforeEach/afterEach` executed for every single test.

For example, we can re-create the screenshot-on-fail feature. The automatic fixture in Listing 7-20 will check the test result after its run, i.e., after `use()`. Then it will make a screenshot if the test fails.

Screenshot on failure auto fixture
```Typescript
export const test = base.extend<{ forEachTest: void }>({
  forEachTest: [
    async ({ page }, use, testInfo) => {
      await use();
      if (testInfo.status !== testInfo.expectedStatus) {
        const screenshot = await page.screenshot();
        await testInfo.attach('screenshot', {
          body: screenshot,
          contentType: 'image/png',
        });
      }
    },
    { auto: true },
  ],
});
```

### Test Options
In the previous chapter, we used options to parametrize tests in projects. In this way, we can define a value in a project and use it in tests. Options are a kind of fixture, so they can be used in fixtures.

Let’s improve our screenshot on failure fixture. It’s an automatic fixture, but it doesn’t mean we want it to be active all the time. We will add the possibility to configure when we want to generate screenshots.

We will need two things:

- Define `screenshotOnFail`, a boolean option. In the same way as automatic fixture, we use a tuple to pass the default value, and the fixture options.
- Use `screenshotOnFail` in the `forEachTest`. We simply use it like a fixture.

Screenshot on failure auto fixture, with an option
```Typescript
import { test as base, expect } from '@playwright/test';
export const test = base.extend<{
  screenshotOnFail: boolean;
  forEachTest: void;
}>({
  screenshotOnFail: [false, { option: true }],
  forEachTest: [
    async ({ page, screenshotOnFail }, use, testInfo) => {
      await use();
      if (screenshotOnFail) {
        if (testInfo.status !== testInfo.expectedStatus) {
          const screenshot = await page.screenshot();
          await testInfo.attach('screenshot', {
            body: screenshot,
            contentType: 'image/png',
          });
        }
      }
    },
    { auto: true },
  ],
});
```

Auto fixture usage; nothing to see here!
```Typescript
export { expect } from '@playwright/test';
test.use({ screenshotOnFail: true });
test('homepage has wrong title', async ({ page }) => {
  await page.goto('https://playwright.dev/');
  await expect(page).toHaveTitle(/DefinitelyWrongTitle/);
});
```

It’s a convenient way to configure fixtures similarly to other Playwright setups. This example can easily be extended to add a path option; maybe in the form of a config Object for `screenshotOnFail`

## Create Your Fixture Collection
Once you start to have more fixtures, you will need to organize them in a clear fashion. This part explains how to organize your fixtures, mix them with third-party ones, all while keeping it simple.

### Keep One Custom Test

I personally suggest grouping fixtures into a unique file that exports your custom `test`. Having different test Objects is overcomplicated and can be confusing (you may ask yourself “what test am I using?”).

Depending on the number and complexity of your fixtures, you may either define them in-place, extract their definition to a constant, or even to separate files as seen in Listing [7-23](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_7_Chapter.xhtml#PC24).

Mix and match
```Typescript
import { test as base, expect } from '@playwright/test';
import { CheckoutPage } from './checkout-page';
import { userData, type UserData } from './user-data-fixture';
// Declare the types of your fixtures.
type MyFixtures = {
  checkoutPage: CheckoutPage;
  userData: UserData;
};
const checkoutPage = async ({ page }, use) => {
  const checkoutPage = new CheckoutPage(page);
  await use(checkoutPage);
  // Clean up if any
};
export const test = base.extend<MyFixtures>({
  checkoutPage,
  userData,
});
export { expect } from '@playwright/test';
```

Don’t worry about making your custom test file “too big” and impacting performance. Remember that fixtures are loaded as needed.

### Mix It with Third-Party
Another way to centralize fixtures is to merge tests. I find this particularly fitting with third-party libraries that already ship their own fixtures by exporting a `test` Object.

Merge different test
```Typescript
import { mergeTests } from '@playwright/test';
import { test as dbTest } from 'database-test-utils';
import { test as a11yTest } from 'a11y-test-utils';
export const test = mergeTests(dbTest, a11yTest);
```

### Organize Fixtures and Helpers
My first piece of advice for better organizing your code is to clearly separate fixtures and helper functions from the tests. Regroup them in a dedicated folder, e.g., a `fixtures` folder. If you use POM, each POM class should be in its own file.

Don’t make things more complex than they need to be. Often simpler folder structures are easier to navigate and maintain.

Flat structure
```
/fixtures/test.ts
/fixtures/checkout-page.ts
/fixtures/login-page.ts
```

Utils, with folders
```
/utils/test.ts
/utils/expects.ts
/utils/test-data/list.json
/utils/POM/checkout-page.ts
/utils/POM/login-page.ts
```

It’s simple to compose fixtures, mixing and matching them as needed in a single test. This is thanks to Playwright Test fixture declarative dependency mechanism. Just like a `page` uses the same `context` as the one you can add to your test, you don’t need to worry about what to add, in what order.

## DRY vs. WET
You may have heard of the programming principle known as “Don’t Repeat Yourself” (DRY). Avoiding code duplication is a popular practice. It makes sense: less duplicate code means fewer places to fix and maintain.

However, I’d argue that DRY can sometimes be counterproductive if not used sparingly. First, there are very low benefits if a function is only used in a few different places. Let’s say you have similar code in two components, that is not already part of another abstraction. In this case, making a new function, maybe in a new utils file, may be too much effort for the benefits. Second, there is a risk of premature abstraction. Like there are premature optimizations, I believe there are premature abstractions. You have a similar need at first, but then one of the components needs something slightly different. You start to add options, and if you don’t pay attention you’ll end up with a generic “does-everything” function that is harder to read and maintain. DRY can become an anti-pattern.

That’s why I recommend “Write Everything Twice,” also known as WET. If you write the code twice, that’s fine. If you need it a third time, then consider extracting it. Or if after a while the code doesn’t change and is stable (i.e., you didn’t make a premature abstraction), then you can extract it.

Keep in mind that the code you write for tests is not the code of your application. It has very different requirements in terms of architecture, performance, and reusability. If some test code is duplicated, it is not necessarily a problem. Not everything needs to be a Page Object, or a fixture.

## Summary
Fixtures are a core notion and an important part of how Playwright Test works internally. Think of built-in fixtures like `context` or `page`; they are used everywhere. If you are new to test fixtures (like I was), give yourself some time. It is a rather complex and large topic.

Common usages of test fixtures are

- Preparing and injecting test data
- Testing options
- Passing along utility functions and helpers
- Grouping tests by meaning, regardless of the setup
- Having global setup and teardown
- Page Object Model

Playwright Test fixtures have many benefits that make it worth investing some time learning and practicing. It makes your tests more concise, focused on what is important. It does not have the constraints of test hooks (beforeEach, afterEach, etc.) as it will not dictate your test structure and organization. Fixtures are composable and on-demand. They are only initialized when you actually need them. Finally, and I can’t emphasize this enough, you can adopt fixtures progressively. You can add them to your tests gradually and when it makes sense.

The next chapter is about mocking and emulation; both give you more control over the testing environment.