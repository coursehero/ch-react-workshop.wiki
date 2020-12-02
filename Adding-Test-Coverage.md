# Preparation

Clone the git repo https://github.com/coursehero/ch-react-workshop and follow the instructions in README.

The recommended IDE is Visual Studio Code but you can use any IDE or editor you like.

In your terminal window start the Python server with `./server.sh`. Open another terminal and start the React development server with `./client.sh`. This will also install any necessary local prerequisites.

If everything is set up correctly, a browser window should open up with a _Document Landing_ page (http://localhost:3000/APP).
# Installing dependencies

Let's install Cypress, Cypress Testing Library and aXe.

<table><tr><td>
💡 Tip: We recommend installing specific versions to make sure CI doesn't break when package maintainers release new and incompatible versions.
</td></tr></table>

`cd js/doc-landing`

`npm install -D cypress@6.0.1 @testing-library/cypress@7.0.2 cypress-axe@0.12.0`

`npx cypress open`

The Cypress Electron app should open up with the official list of examples. Feel free to run and study them on your own.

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
  "backendBaseUrl": "http://localhost:3000",
  "chromeWebSecurity": false
}
```
<table><tr><td>

🗒️ Note: disabling `chromeWebSecurity` is NOT recommended for production applications. We are enabling [[CORS|https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS]] requests on localhost _only_ so that we can pass requests between apps running on different ports. 
</td></tr></table>

Now you're ready to write some tests!

# Next steps
* [[Testing Principles|Testing-Principles]]
* [[Introduction to Accessibility|Accessibility-Testing]]
* [[Introduction to Cypress|Introduction-to-Cypress]]
* [[Introduction to Testing Library|Introduction-to-the-Testing-Library]]
* [[Guide to Mocking|Comprehensive-guide-to-mocking]]

