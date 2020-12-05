<table><tr><td>

- [What is the Testing Library](#what-is-the-testing-library)
- [Testing Library Frameworks](#testing-library-frameworks)
  * [DOM Testing Library](#dom-testing-library)
  * [React Testing Library](#react-testing-library)
  * [Cypress Testing Library](#cypress-testing-library)
- [Simple React component](#simple-react-component)
- [Thinking about testing](#thinking-about-testing)
  * [A simple small or unit test using RTL](#a-simple-small-or-unit-test-using-rtl)
- [Mocking API requests](#mocking-api-requests)
- [Other related topics](#other-related-topics)
  * [Next steps](#next-steps)

</td></tr></table>

# What is the Testing Library
The [@testing-library](https://www.npmjs.com/org/testing-library) family of packages helps you test UI components in a _user-centric way_.

> The more your tests resemble the way your software is used, the more confidence they can give you.

--- from https://testing-library.com/docs/ and https://kentcdodds.com/about/

# Testing Library Frameworks
The Testing Library comes in many flavors. The following three are relevant for our workshop:
## DOM Testing Library

* provides utilities for querying the DOM the same way a user would: `getBy*`, `getAllBy*`, `queryBy*`, `queryAllBy*`, `findBy*`, `findAllBy*`

<table><tr><td>
💡 Tip: use the [[Testing Playground|https://testing-playground.com/]] to help debug your HTML for accessibility and to select the best query.
</td></tr></table>

## React Testing Library
* adds API on top of DOM Testing Library: `render`, `cleanup`, `act`

## Cypress Testing Library
* adds the familiar API to the `cy.` command of Cypress

# Simple React component
Let's assume you want to test the following React component:

```javascript
import React from 'react'

function FavoriteNumber({min = 1, max = 9}) {
  const [number, setNumber] = React.useState(0)
  const [numberEntered, setNumberEntered] = React.useState(false)
  function handleChange(event) {
    setNumber(Number(event.target.value))
    setNumberEntered(true)
  }
  const isValid = !numberEntered || (number >= min && number <= max)
  return (
    <div>
      <label htmlFor="favorite-number">Favorite Number</label>
      <input
        id="favorite-number"
        type="number"
        value={number}
        onChange={handleChange}
      />
      {isValid ? null : <div role="alert">The number is invalid</div>}
    </div>
  )
}

export {FavoriteNumber}
```

Here is what it would render:
```html
  <div>
    <label for="favorite-number">Favorite Number</label>
    <input id="favorite-number" type="number" value="0">
  </div>
```

# Thinking about testing
## A simple small or unit test using RTL

<details>
<summary>Try to write the test yourself!</summary>

```typescript
import React from 'react'
import {render} from '@testing-library/react'
import {FavoriteNumber} from '../favorite-number'

test('renders a number input with a label "Favorite Number"', () => {
  const {getByLabelText} = render(<FavoriteNumber />)
  const input = getByLabelText(/favorite number/i)
  expect(input).toHaveAttribute('type', 'number')
})
```

To test the dynamic behavior you can use `fireEvent`:
```typescript
  import {render, fireEvent} from '@testing-library/react'

  ...
  fireEvent.change(input, {target: {value: '10'}}) 
  expect(getByRole('alert')).toHaveTextContent(/the number is invalid/i)
```

Or consider using the newer [`@testing-library/user-event`](https://github.com/testing-library/user-event) library:
```typescript
import * as userEvent from '@testing-library/user-event'
...
userEvent.type(input, 'hello world')
```

Check for accessibility violations:

```javascript
import {axe, toHaveNoViolations} from 'jest-axe'
import 'jest-axe/extend-expect'

...
const {container} = render(<FavoriteNumber />)
const results = await axe(container)
expect(results).toHaveNoViolations() // or expect(results.violations).toHaveLength(0)
```

</details>

# Mocking API requests

Mosts components will be more complicated and some will render data coming from API endpoints. Here is an example of mocking the data:

```javascript
import {loadGreeting as mockLoadGreeting} from '../api'


test('loads greetings on click', () => {
  mockLoadGreeting.mockResolvedValueOnce({data: {greeting: 'TEST_GREETING'}})
  const {getByLabelText, getByText} = render(<GreetingLoader />)
  const nameInput = getByLabelText(/name/i)
  const loadButton = getByText(/load/i)
  nameInput.value = 'Mary'
  fireEvent.click(loadButton)
})
```

<table><tr><td>
💡 Tip: while you can always use the basic mocking or stubbing functionality provided by jest, we recommend a more sophisticated approach to mocking described in our [[Guide to Mocking|Comprehensive-guide-to-mocking]].
</td></tr></table>

# Other related topics
* Learn the differences between the [DOM](https://testing-library.com/docs/dom-testing-library/intro), [React](https://testing-library.com/docs/react-testing-library/intro) and [Cypress Testing Library](https://testing-library.com/docs/cypress-testing-library/intro)
* See a more complete [example from the RTL documentation](https://testing-library.com/docs/react-testing-library/example-intro)
* Learn [which query to use](https://testing-library.com/docs/guide-which-query)
* Avoid the [most common mistakes with RTL](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library)

## Next steps
* [[Introduction to Accessibility|Accessibility-Testing]]
* [[Introduction to Cypress|Introduction-to-Cypress]]
* [[Guide to Mocking|Comprehensive-guide-to-mocking]]
* [[Test Driven Development|Test-Driven-Development]]
