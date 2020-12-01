# The simplest example

 A test is code that throws an error when the actual result of something does not match the expected output.

Here is an example of a **pure function** (functions which will always return the same output for a given input and not change the state of the world around them):
```javascript
function sum(a, b) {
  return a + b;
}
module.exports = sum;
```

<details>
<summary>To test this function we would write a following <i>small</i> (or unit) test:</summary>

```javascript
const sum = require('./sum');

test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});
```

If you run `npx jest` you should see the following output:
```
PASS  ./sum.test.js
✓ adds 1 + 2 to equal 3 (5ms)
```

</details>

Most tests are going to be more complicated than this, especially when rendering complex components and UI interactions with forms.

A common practice is to define a section in `package.json` such as this:
```json
{
  "scripts": {
    "test": "jest"
  }
}
```

This allows you to use commands such as `yarn run test`. See the scripts section in the official documentation for
[package.json](https://docs.npmjs.com/creating-a-package-json-file).


# Other Related Topics
* Jest has excellent [documentation](https://jestjs.io/docs/en/getting-started). Read the sections on [matchers](https://jestjs.io/docs/en/using-matchers), [asynchronous code](https://jestjs.io/docs/en/asynchronous) and [mocking](https://jestjs.io/docs/en/mock-functions).

# Next steps
* Learn about [Testing Library](../Introduction-to-the-Testing-Library).
* Learn about [Cypress](../Introduction-to-Cypress).
* [[Introduction to Accessibility|Accessibility-Testing]]

