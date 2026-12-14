Before exploring different testing strategies, let’s talk about the different kinds of tests and testing activities. Obviously, that’s a vast domain where quality engineers are experts. Static analysis, code review, pair-programming, mob-programming, Continuous Integration, exploratory testing, three amigos… You don’t have to know it all, but as developers, we should take the responsibility of making well-crafted software. And for this, we need testing.

I personally tend to stick to the test dichotomy of Kent C. Dodds. If you don’t know Kent, he theorized the Testing Trophy, is an educator, playwright, ambassador, and creator of Testing Library.

Here are different kinds of tests:[1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_12_Chapter.xhtml#Fn1)

- Static: These are not tests per se, but rather basic checks that will make potential errors visible and more difficult to create.
- Unit: Checks a “Unit,” usually a function, a class, or a module.
- Integration: Test different components together, usually with some mocking. Narrow integration tests focus on a component and some of its dependencies, whereas broad integration tests may avoid mocks altogether.
- End-to-end: Well, I guess you know this one. This kind of test interacts with your application like your user would, with the entire system in place. It effectively means that it will test through every layer and component of your application, i.e., browser, REST API, cache, microservices, database, …

Now, what test should we write and what should be the strategy for our tests?

## The Test Pyramid Is a Wrong Model
The Test Pyramid is a way to organize automated tests that finds its origins around the year 2004. It was popularized by Mike Cohn who describes this way to distribute test effort in his book Succeeding with Agile. It basically states that you should have lots of unit tests, some integration tests, and a few end-to-end tests.

This recommendation is more than 20 years old, and while old doesn’t mean outdated, the Test Pyramid is definitely a product of its time. I believe that it was created while taking into account assumptions that are now false or at least less relevant than in the 2000s.

Assumption 1: Unit tests are fast and cheap.

I think now there is a general agreement that unit tests are invaluable for development practices like TDD. However, nobody seems to agree on how big a unit should be. A function, a class, a JavaScript module are the most common answers but it can definitely be bigger and I think it should. While narrow unit tests can verify business logic easily, that’s usually only one part of the problem. You must add integration test because the unit you are testing is not working in vacuum. Another default of unit tests is that they make you commit to the interface of what you are testing, i.e., you are testing a function with certain parameters. What happens when you refactor it and change the function signature, or move this function around, rename, and merge functions logic? Your unit tests cannot run as is during your refactoring if you change the interface. It means that you can’t use these tests as a safety net during your refactoring. Integration tests can help.

Assumption 2: Integration tests are slow and difficult to debug.

Now we have lots of efficient tooling and patterns for mocking. In frontend, we’ll often use component integration test, where we don’t test code in vacuum but rather component in its natural environment: mainly DOM and API. jsdom or happy-dom will mock some parts of a browser; Mock Service Worker allows you to mock an API; we can also easily make module mocking, partial mocks, and so on. Narrow integration tests are way cheaper than before.

Assumption 3: End-to-end tests are brittle, expensive to write, and slow.

I think end-to-end tests being brittle was a major issue with Selenium-WebDriver when the Test Pyramid was theorized. I also experienced overnight tests that failed because of timing issues, WebDriver crashes, and poor selectors. We are now in a much better position (with Playwright and other end-to-end testing frameworks). With fixtures, helper functions, Testing Library queries, and a better test recorder, end-to-end tests are no more expensive to write than other types of tests. However, they remain expensive to maintain because of their very nature: they are testing the entire system, so changes in different application layers may have an impact on end-to-end tests. It is true that end-to-end tests are much slower than other kinds of tests, even with Playwright that is really fast. But two things balance this: end-to-end tests cover way more perimeter than other kinds of tests; one end-to-end test can cover functionalities that may otherwise require dozens of other tests. Second, our machines, physical or virtual, are much faster than before and we can parallelize them. It is not only a question of fast vs. slow, but also cheap vs. expensive and simple vs. complex testing setup (with only-changed, projects, …).

What I personally find useful:

- Tests that are fast enough and relatively narrow to make **TDD**. Unit test or narrow Integration test fits this definition. I tend to prefer integration tests with few mocks to have more coverage and not commit to implementation details.
    
- Tests that give me **confidence**. Only end-to-end tests can make me confident that my users can log in to an app with OAuth, redirect to the main app, search content through the backend and its database, and check that their favorite content is available. If this doesn’t work, I know that users will not be happy.
    
- Tests that allow me to **refactor mercilessly**. An application code changes when we add new features, but we also improve it along the way. Tests are essential to be able to refactor without breaking things. Like a safety net.
    

Take some time to think about what kind of automated tests you want to write. Let’s take a look at the available testing tools that will help you.

---

## State of JavaScript Testing
Keeping up with the latest techniques, languages or tools is essential to our work as developers. Participating to meetups and conferences, exchanging with colleagues and peers are probably the most efficient and rewarding ways to keep up to date. Reading articles, developers surveys, research papers, and books allows you to deepen your knowledge.

I have mapped out the existing testing tooling based on the different projects’ GitHub repositories, my own experience, and the State of JavaScript 2024 developer survey. JetBrains’ Developer Ecosystem report and Stack Overflow are interesting too, but not as detailed.

![[Pasted image 20261214102747.png]]

The biggest items in Figure [12-1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_12_Chapter.xhtml#Fig1) are the most popular testing solutions: Jest, Mocha, Vitest, Testing Library, and Cypress.

Among the newcomers, a few are worth noting. Firstly, the meteoric rise of Vitest. Also, we can see that all JavaScript runtimes now offer an integrated testing solution (Node.js since version 20). Finally, Playwright has established itself as a leading end-to-end testing framework. It has had more downloads than Cypress for some time and continues to gain popularity. It is also increasingly used as an automation library for other solutions built on it.

### Frameworks

**Jest** remains the reference for unit testing: it is well-known, used massively, modular, actively maintained and it inspired modern test frameworks. Another advantage is the amount of plugins and reporters available for Jest.

The rise of **Vitest** is very impressive. It’s the testing framework with the most traction, even if its usage in professional environments is not big yet.

**Mocha** is still popular but it is not exactly a framework, as you need to add a mocking and an assertion library. Its popularity and usage are slowly decreasing.

**Japa** is interesting as it focuses on Node.js backend, with features like contract-based testing. If you have an OpenAPI definition (aka Swagger), Japa can use it to test your API.

Note that **Cucumber** is the most popular solution for Behavior-Driven Development. Its usage is limited, as not everyone follows this practice. We’ve seen in the previous chapter that approval testing can also be useful and that there are alternative frameworks like Playwright-BDD.

### JS Runtimes

**Node.js**, Deno, and Bun all offer an integrated testing solution. This is great if you don’t need code transformation, like in frontend.

Everything is new, fast, and shiny with **Bun**, but imperfect.

### End-to-End

There are two families of end-to-end testing solutions:

- Selenium WebDriver–based solutions like Selenium, Nightwatch, and WebdriverIO. WebDriver is a W3C recommendation that can drive pretty much any browser.
    
- Using the browser’s DevTools Protocol. That’s the approach of Cypress, Puppeteer, and Playwright. This has the reputation to be faster than WebDriver.

The most popular end-to-end test framework is still **Selenium**; it is widely used and has a ton of learning resources and tooling. However, **Cypress** is probably the most used solution among developers, with strong competition from **Playwright Test**.

Part of the **Puppeteer** team left Google to go build Playwright. While Puppeteer is actively maintained, I would advise migrating to Playwright as you will find similar APIs and many more functionalities. The first one being Playwright Test: Puppeteer does not have a test runner. It must be paired with Jest, for example. There is a guide in the official documentation to help you migrate from Puppeteer to Playwright.

### Mocking

Mocks, spies, and other testing doubles are often provided by your test framework (such as Jest and Vitest). Still, **Mock Service Worker** is notable because it allows you to mock network requests easily.

As seen in Chapter [6](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_6_Chapter.xhtml), you should use **Faker** with Playwright. It integrates without issue with any other testing framework and gives you the benefit of better and more realistic tests.

### And More

**Testing Library** is very popular for integration testing, or component testing. It allows checking the DOM easily. In this way, you can test the actual behavior of a front-end component, instead of testing its inner functions and implementation details.

**Storybook** is not a testing solution per se, but it is very interesting. Storybook allows you to create a catalog of isolated front-end components. This isolation makes it easy to test components in a browser, either manually or with browser automation. Check Chapter [11](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_11_Chapter.xhtml) on how to use Storybook with Playwright to perform in-browser component testing.

Now that we know what kind of tests we want to write and what tools are available to us, we can now put the pieces of the testing puzzle together.

## A Homogenous Testing Stack

Now that we’ve seen different types of tests and the current state of JavaScript testing, we have everything to make our technological choices for our tests. In the following part, I give my personal recommendations of testing tools, based on my own criteria.

> _**Reliable**_ _and_ _**battle-tested**_ _solutions_

> _Tools that are_ _**efficient**_

> _**Homogeneity**_ _to reduce cognitive load_

I am conservative about the tooling I use and prefer reliable solutions rather than all-new ones. This means using tools with lots of usage, good maintenance, and a community to rely on when you have a question.

I need fast tests for a shorter feedback loop. First, in Continuous Integration, I’d like my builds to be under 10 minutes (an eXtreme Programming practice). If it’s longer, I might switch to something else or go grab a coffee. This is inefficient because context-switching costs a lot in terms of focus. I also need fast tests to be able to make TDD, Test-Driven Development. TDD helps me a lot to develop. To be efficient, the (unit) tests should be as fast as possible.

I like having tools that share some similarities. Our job is complex enough as it is, that is why I propose a testing stack (shown in Figure [12-2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_12_Chapter.xhtml#Fig2)) with consistent syntax and principles:

- Assertions are all Jest Expect-inspired
    
- Two closely related test runners (Vitest and Playwright Test)
    
- Fixtures
    
- Testing Library queries

![[Pasted image 20261214102950.png]]


In the end, it’s all about Developer eXperience: having something that’s useful and efficient on a daily basis. Good DX makes the developers’ lives easier and makes them more prone to write tested, good-quality code.

### Static – Prettier, ESLint, Stylelint, TypeScript

Prettier is a code formatter for JavaScript, TypeScript, HTML, CSS… It will help you reduce your cognitive load by working behind the scenes. By enforcing formatting, it will make diffs and merges easier and stop endless discussions about semicolons or indentation type. Prettier will also verify that your code is well formatted. It lets you concentrate on more important stuff.

ESlint performs static code analysis to find potential problems and bugs. The great thing is that this tool can be used via a script, but also directly in your IDE. Displaying problems directly ensures a short feedback loop. I like to add Prettier to ESLint to check formatting at the same time. To put it differently, checks must fail when the formatting is incorrect.

Stylelint is somehow similar to ESLint, except that it’s for CSS and SASS/SCSS. It will check for syntax, rule precedence, formatting, but can also enforce concentric CSS or whatever good practice your team wants to use.

Biome is a great alternative to Prettier and ESLint. It can be set up with little to no configuration, will format and lint your code very quickly. It is not on par with ESLint, especially with TypeScript, but it’s a great alternative overall that I really enjoy using.

TypeScript is a real plus as it makes your code more expressive, powers auto-completion, and will make potential issues more obvious. The TypeScript compiler can spot issues at build instead of at runtime. If you are not using it already, you can migrate to TypeScript gradually. The great thing is: you probably already know some TypeScript thanks to Playwright Test.

I strongly suggest installing extensions on your IDE for Prettier, ESLint, Stylelint (or Biome). It will give you feedback as you write code, making the feedback loop shorter.


### Unit – Vitest

For unit tests, I advise Vitest. It’s a test framework created in 2020 by Anthony Fu, from the Vite community. You can see it as a clone of Jest based on Vite: it shares the same assertions, similar syntax, and test runner; the CLI options are also familiar for a Jest user. There is something really cool called fixtures. As a matter of fact, it is inspired by Playwright Test’s fixtures.

_Vite + Jest = Vitest_

The syntax is very familiar if you have ever written test in TypeScript or JavaScript, being with Jest, Playwright, or another test framework. It is very close to the Playwright syntax and usage, with similar principles. This makes it a great choice as it is a good testing solution by itself, but also you will feel at home when using Vitest.

```Typescript title=vitest.spec.ts
test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});
```

My main criterion to use Vitest instead of Jest is purely performance. It’s just fast. Jest is a great tool, so it’s a solid alternative in this proposed test stack. Keep in mind that most of the performance gap can be explained by the transformation process (i.e., preparing code to be tested). Babel will be slower than Vite, but esbuild can be on par.

### Integration – Testing Library

For component Integration tests, I use Vitest together with Testing Library. This solution was created by Kent C. Dodds in 2018 and is particularly popular among React developers. Testing Library will help you to have tests that are less relying on the implementation details, but rather on the results in the DOM. This is great to test not only functions but whole components, or set of components, based on what they do. Testing Library works with anything: React, Vue, Angular, and so on with Jest, Vitest, Cypress…

Here are examples of the queries syntax, which Playwright Test shares.
```Typescript title=vitest+testing-library.spec.ts
screen.getByLabel('User Name');
screen.getByLabel('Password');
screen.getByRole('button', { name: 'Sign in' });
screen.getByText('Welcome, John!');

```

Using Testing Library encourages you to build more accessible and testable components. This works well with Playwright Test best practices, pushing good habits on both integration and end-to-end testing.

### End-to-End – Playwright Test

This feels like the final piece of a puzzle. Playwright Test complements and fits the previous listed tooling, with the goal of testing applications as the user experiences it in a browser.

Playwright Test shares a lot with the previous recommendations we’ve seen: the assertions are like Jest expect and Vitest; the queries are like Testing Library. There is something really cool called fixtures, just like in Vitest!

Consider Playwright Test’s syntax and how it shares similarities with the other recommended tools.

```Typescript title=playwright.spec.ts
test('login', async ({ page }) => {
  await page.getByLabel('User Name').fill('John');
  await page.getByLabel('Password').fill('secret-password');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(
    page.getByText('Welcome, John!')
  ).toBeVisible();
});
```

Notice how

- `getByLabel()` is similar to Testing Library queries
- Assertions like `expect().toBeVisible()` are familiar if you already know Vitest or Jest
- The `test`, `describe`, test structure, and the Command Line Interface are similar to Jest.

All of this makes Playwright Test learning curve rather low. However, because Playwright Test focuses on web testing on the main browser engines, you might consider other solutions in limit cases. For example, if you run tests on a real mobile device, an older browser, or a browser that is not based on Chromium, Firefox or WebKit.2 In these cases, you’ll need to look at Selenium WebDriver.

## Conclusion

I believe that if you read this book thoroughly, you are serious about testing and Playwright Test. Still, let me warn you about Hype-Driven Development. No tool should be chosen solely because of its popularity, or because of its Developer eXperience, or because you read a book. Select a tool because it fits your needs and context.

If you are a professional developer, it’s not only your choice but the team’s. Show Playwright to your colleagues. Let them challenge it, try it, and discuss it. Write and automate a test on your application happy path, then make a live demo of it. Then finally, make an informed choice as a team.

We’ve seen how Playwright can easily be integrated into a consistent testing stack. My hope through this book is to help you set up, use, and customize Playwright Test so that it can fit your testing needs.

Start small but start now. A minimal setup with just one smoke test, in Continuous Integration, can provide a lot of value. Even a single test running regularly gives you more confidence, which I believe is the main goal of tests. You can later explore sharding, POM, and fancy mocking.

If you think about it, there were no Unit Tests before tooling. Or at least no widespread adoption of Unit Tests without xUnit. Test-Driven Development is only possible because of fast, reliable unit test framework. Automated end-to-end testing is only possible because there are technical solutions to achieve it. Moreover, testing so largely and often is only economically viable thanks to test automation. In this case, the usages change thanks to the progress in techniques and tooling. Not only does tooling make practices possible and viable: I believe that a breakthrough in tooling fosters practice changes.

By making end-to-end testing faster and more affordable, Playwright Test challenges the traditional test pyramid. I believe that it’s more than a great tool. I think Playwright Test is about to create a major paradigm shift in software testing.

Footnotes

[1](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_12_Chapter.xhtml#Fn1_source)

[https://kentcdodds.com/blog/static-vs-unit-vs-integration-vs-e2e-tests](https://kentcdodds.com/blog/static-vs-unit-vs-integration-vs-e2e-tests) has great definitions and examples focused on frontend.

[2](https://learning.oreilly.com/library/view/practical-playwright-test/9798868821608/html/663122_1_En_12_Chapter.xhtml#Fn2_source)

This is probably very rare, except for IE and Ladybird. If you know another browser, let me know
