Web accessibility allows us to expand the number of users for our apps, helps companies gain trust, and makes apps more useable for everyone. It's also an essential part of every product development, and can be most easily included through integrating accessibility tests into your testing pipeline. Fortunately, Cypress has an official plugin for automated accessibility testing that is easy to set up: [cypress-axe](https://www.npmjs.com/package/cypress-axe), which uses the `axe-core` of Deque Labs. Axe is an accessibility testing engine for websites and HTML-based user interfaces that is both lightweight and fast.

`Cypress-axe` supports the following accessibility standards:
* WCAG 2.1
* WCAG 2.0
* Section 508

# Testing Library 

There are three variants of the Testing Library that we need to know:
1. [Dom Testing Library](https://testing-library.com/docs/dom-testing-library/intro)
1. [React Testing Library (RTL)](https://testing-library.com/docs/react-testing-library/intro)
1. [Cypress Testing Library](https://testing-library.com/docs/cypress-testing-library/intro)

The Testing Library provides several helpers for querying elements. Learn them all and use in order of [priority](https://testing-library.com/docs/guide-which-query).
The preferred queries are `getByRole` for small tests and `findByRole` + accessible name for Cypress tests.

<details>
<summary>Example:</summary>

```javascript
cy.findByRole('button', {name: /submit/i})
``` 

"submit" here is the **accessible name**: the name of a user interface element that may be derived from a _visible_ (e.g., the visible text on a button) or _invisible_ (e.g., the text alternative that describes an icon) property of the user interface element. If you'd rather not rely on the visible text (as that may [change](https://kentcdodds.com/blog/making-your-ui-tests-resilient-to-change), you could provide an `aria-label` instead).

If none of the preferred queries works for you, you can still use `data-testid` and `cy.getByTestId()`.

</details>

<table><tr><td>
💡 Tip: use the [[Testing Playground|https://testing-playground.com/]] to help debug your HTML for accessibility and to select the best query.
</td></tr></table>

# Cypress support
Proper accessibility is essential not only for our users but for SEO as well. 

To use the cypress-axe plugin, install cypress-axe and axe-core:

`npm install --save-dev cypress-axe axe-core`

Then, add the cypress-axe commands by importing the package into the Cypress/support/index.js file

```
// Cypress/support/index.js
import 'cypress-axe'
```

You're all set up! Here is how to test violations in a Cypress test (using the  [cypress-axe plugin](https://www.npmjs.com/package/cypress-axe)):

```typescript
    cy.visit(...)
    cy.injectAxe()
    cy.checkA11y() // or: cy.checkA11y(undefined, undefined, undefined, true) to temporarily skip failures
```

Some additional notes on these commands:
* `cy.injectAxe`injects the `axe-core` library into the current page, and needs to be used _after_ `cy.visit` and _before_ `cy.checkA11y`
* `cy.checkA11y` will run axe against the document at the point in which it is called. This means that you can call it _after_ interacting with the page to uncover issues introduced as a result of rendering in response to user actions.

The violations will be shown in the dev console as well as in the terminal logs (optional: follow this [[guide|https://www.npmjs.com/package/cypress-axe]] to set terminal logs up).

<table><tr><td>
💡 Tip: consider testing the whole page as well as the component where you're doing dynamic changes.
</td></tr></table>


# Other related topics

* Learn from [MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility) or [Google](https://developers.google.com/web/fundamentals/accessibility).
* Test your app using [WebAIM](https://webaim.org/). 
* Download the [axe browser extension](https://www.deque.com/axe/).

# Next steps
* [[Introduction to Testing Library|Introduction-to-the-Testing-Library]]
* [[Introduction to Cypress|Introduction-to-Cypress]]
* [[Guide to Mocking|Comprehensive-guide-to-mocking]]
