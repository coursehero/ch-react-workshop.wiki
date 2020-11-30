
[Cypress](https://cypress.io) is a tool for testing anything that runs in the browser. At Course Hero we use it mainly to write medium tests.

# Installation

You can find existing Cypress tests in the mono repo in [js/cypress/integration](https://git.coursehero.com/coursehero/coursehero/-/tree/master/js/cypress/integration). To install local packages run `yarn install` from the `js` directory.

To get started run `yarn run cy:dev` (or `npx cypress open`). This should open the Electron GUI from which you can launch a browser of your choice and run any of the available tests against dev.coursehero.com. To run against your (or somebody elses) local remote run `yarn run cy:local-remote`. For more detailed information and troubleshooting follow the instructions in [js/cypress/README.md](https://git.coursehero.com/coursehero/coursehero/-/blob/master/js/cypress/README.md)).

# First test

```javascript
describe('My First Test', () => {
  it('Does not do much!', () => {
    expect(true).to.equal(true)
  })
})
```
All of these functions come from [Bundled Tools](https://docs.cypress.io/guides/references/bundled-tools.html) that Cypress bakes in.

`describe` and `it` come from [Mocha](https://mochajs.org/) while `expect` comes from [Chai](http://www.chaijs.com/).

# First real test

```javascript
describe('My Second Test', () => {
  it('finds the "Study Resources" text', () => {
    cy.visit('https://dev.coursehero.com') // visit as a logged out user

    cy.contains('Study Resources') // find a text on the page
  })
})
```

# Visiting a URL

To avoid hardcoding the URL we have configured the default baseUrl in [cypress.json](https://git.coursehero.com/coursehero/coursehero/-/blob/master/js/cypress.json) to dev.coursehero.com. Therefore you can replace `cy.visit('https://dev.coursehero.com')` with just `cy.visit('/')`. This allows us to dynamically point to any other location (e.g. local remote).

To visit as a logged in user we use the `/test-user` (also known as the newer `/shortcuts`) URL. This allows you to log in as a specific user type with or without unlocks.

Both `cy.visit()` and `utils.visitWith*User()` support an additional argument `headers`. 

<details>
<summary>Example:</summary>

```javascript
const headers = { 
    'WebpackBundle': 'document/express-unlock/app', // required if the page contains multiple bundles
    'CH-Force-Bucket-awesome-ab-test': '2', // force a bucket
    "user-agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 13_2_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.3 Mobile/15E148 Safari/604.1", // iPhone
}
...
cy.viewport('iphone-5') // visit as a mobile user
cy.visit(url, { headers }) // or: utils.visitWithBasicUser(url, { headers })
```  

</details>

# Locating elements

[`cy.get()`](https://docs.cypress.io/api/commands/get.html#Syntax) finds one or more HTML elements by [selector](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) or [alias](https://docs.cypress.io/guides/core-concepts/variables-and-aliases.html#Return-Values).

<details>
<summary>Examples:</summary>

```javascript
cy.get('input') // finds an input element

cy.get('form').within(() => {
  cy.get('textarea').type('What is the process of meiosis?') // Type a question
  cy.get('input').type('biology') // Type a subject

cy.get('ul li:first').should('have.class', 'active') // Tests css
```

</details>

[`cy.contains()`](https://docs.cypress.io/api/commands/contains.html#Syntax) verifies that there is a text on the page.

<details>
<summary>Examples:</summary>

```html
  <form>
    <div>
      <label>name</label>
      <input name="question" />
    </div>
    <div>
      <label>age</label>
      <input name="subject" />
    </div>
    <input type="submit" value="Enter your question" />
  </form>
```
```javascript
cy.get('form').contains(/enter your question/i).click()
```

</details>

Tip: to make sure your tests are resilient (a simple change to text should not break your test) and [accessible](accessibility.md) consider using the built-in [Cypress Testing Library](https://testing-library.com/docs/cypress-testing-library/intro) plugin. 

<details>
<summary>Examples:</summary>

Note: Cypress Testing Library uses `.findBy*` and not `.getBy*` version of the queries.

```typescript
cy.findByRole('button', { name: /Desktop/i }).click() // the upload from Desktop button
cy.findByRole('button', { name: /Desktop/i }).should('exist') // an explicit test
cy.findByRole('button', { name: /Non-existing Button Text/i }).should(
  'not.exist'
)
cy.findByLabelText(/Enter school/i, { timeout: 7000 }).should('exist') // read the official documentation for .findByLabelText() first!

// findAllByText _inside_ a form element
cy.get('form')
  .findByText('button', { name: /subscribe to unlock/i })
  .should('exist')
cy.findByRole('dialog').within(() => {
  cy.findByRole('button', { name: /confirm/i })
})
```
</details>

# Cypress Driven Development

Cypress allows you to get to a specific state really **quickly** and **repetitively**. This pairs really nicely with the Cypress version of _test-driven development_.  

If you've ever developed an experience where a user has to enter in multiple pages of forms and then you get to the success page, developing the success page is a total nightmare because you have to type in all those form inputs. Now you can just use Cypress to type in all type in those form inputs automatically for you, so you can get to that last page quickly.

Anything you can access from the console is also accessible from Cypress: elements, console resources, Chrome extensions etc. For more advanced usage read the [Stop using page objects](https://www.cypress.io/blog/2019/01/03/stop-using-page-objects-and-start-using-app-actions/) blog post.

# Next steps

## Test yourself
```javascript
const $cyElement = cy.get('.element') // what is wrong with this line? (answer somewhere below)
```

## Recommended reading
* What is Cypress: https://docs.cypress.io/guides/overview/why-cypress.html#Features
* Introduction to Cypress (the most important document. **DO NOT SKIP!**): https://docs.cypress.io/guides/core-concepts/introduction-to-cypress.html#Cypress-Can-Be-Simple-Sometimes
* Cypress Dashboard (optional): https://docs.cypress.io/guides/dashboard/introduction.html#Features
* Stubbing network requests: https://docs.cypress.io/guides/guides/network-requests.html#Requests
* Environment variables (optional): https://docs.cypress.io/guides/guides/environment-variables.html#Setting
* Stubs, spies & clocks (**highly recommended**): https://docs.cypress.io/guides/guides/stubs-spies-and-clocks.html#Capabilities
* Web Security (**highly recommended**): https://docs.cypress.io/guides/guides/web-security.html
* Best Practices (**REQUIRED**): https://docs.cypress.io/guides/references/best-practices.html
* Example application: https://www.cypress.io/blog/2020/06/11/introducing-the-cypress-real-world-app/


## Suggested extensions for VS code
* https://marketplace.visualstudio.com/items?itemName=andrew-codes.cypress-snippets
* https://marketplace.visualstudio.com/items?itemName=tnrich.vscode-extension-open-cypress
