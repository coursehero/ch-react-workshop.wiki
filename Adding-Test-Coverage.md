<table><tr><td>

- [Preparation](#preparation)
- [Installing dependencies](#installing-dependencies)
- [Configuration](#configuration)
- [Sample data for mocking](#sample-data-for-mocking)
- [Next steps](#next-steps)
</td></tr></table>

# Preparation 

## Do this BEFORE the workshop
Clone the git repo https://github.com/coursehero/ch-react-workshop and follow the instructions in README.

The recommended IDE is Visual Studio Code but you can use any IDE or editor you like.

In your terminal window start the Express server with `./server.sh`. Open another terminal and start the React development server with `./client.sh`. This will also install any necessary local prerequisites. (If you're using Windows you may need to copy and paste the contents of these two files into your terminal window).

If everything is set up correctly, a browser window should open up with a _Document Landing_ page (http://localhost:3000/APP).

## We will follow the rest of the instructions below DURING the workshop
# Installing dependencies

Let's install Cypress, Cypress Testing Library and aXe:

```shell
cd js/doc-landing
npm install -D cypress@6.0.1 @testing-library/cypress@7.0.2 cypress-axe@0.12.0
npx cypress open
```

<table><tr><td>
💡 Tip: We recommend installing specific versions to make sure your CI doesn't break when package maintainers release new and incompatible versions.
</td></tr></table>

The Cypress Electron app should open up with the official list of examples. Feel free to run and study them on your own.

# Configuration
Next, open `cypress/support/commands.js` and add the following line:

```typescript
import '@testing-library/cypress/add-commands'
import 'cypress-axe'
```

Finally, open `js/doc-landing/tsconfig.json` and add this line to `compilerOptions`:
```
    "jsx": "react",
    "types": ["cypress",  "@testing-library/cypress", "cypress-axe"],
    "baseUrl": "./"
```
Then, in the same file make sure you have this configured
```
  "include": [
    "src",
    "**/*.ts"
  ]
```

Finally, paste the following content into `cypress.json`:
```json
{
  "baseUrl": "http://localhost:5005",
  "chromeWebSecurity": false
}
```
<table><tr><td>
⚠️ Warning: disabling `chromeWebSecurity` is NOT recommended for production applications. We are enabling [[CORS|https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS]] requests on localhost _only_ so that we can pass requests between apps running on different ports. 
</td></tr></table>

Now you're ready to write some tests!

# Sample data for mocking

<details>
<summary><b>/search</b>
</summary>

```typescript
    const searchData = [
      { value: 'DADA-101', label: 'Defence against Dark Arts' },
      { value: 'MSC 102', label: 'Muddle Studies' },
    ]
```
</details>

<details>
<summary>
<b>/docInfo</b>
</summary>

```typescript
    const docInfoData = {
      department: 'DADA-101',
      name: 'Defence against Dark Arts',
      related: ['APP', 'HOW'],
      school: 'Hogwarts School of Witchcraft and Wizardry',
      text:
        'Phasellus ultrices elit eget condimentum blandit. Suspendisse facilisis gravida laoreet. Sed sodales lorem eget odio vehicula suscipit. Vestibulum sit amet est in ligula blandit pulvinar ac a leo. Donec eu ante vitae neque laoreet rhoncus sed non dolor. Donec tempor, ex bibendum ultrices eleifend, risus lectus placerat nulla, at aliquam nulla nulla a nisl. Mauris vitae maximus augue. Sed convallis porta leo, non suscipit est iaculis sit amet. Curabitur accumsan tincidunt pretium. Ut dictum, metus sed lobortis interdum, enim lorem aliquam neque, eu convallis lectus turpis ut ante. Mauris odio est, posuere a nulla a, sagittis luctus felis. In semper leo vel commodo fringilla. Integer porta purus odio. Fusce mattis eget tellus at porta.',
    }
```
</details>

# Next steps
* [[Testing Principles|Testing-Principles]]
* [[Introduction to Accessibility|Accessibility-Testing]]
* [[Introduction to Cypress|Introduction-to-Cypress]]
* [[Introduction to Testing Library|Introduction-to-the-Testing-Library]]
* [[Guide to Mocking|Comprehensive-guide-to-mocking]]

