<table>
<tr><td>

  * [Motivation](#motivation)
  * [Goals](#goals)
  * [Enter Mock Service Worker](#enter-mock-service-worker)
  * [Mocking an endpoint for development](#mocking-an-endpoint-for-development)
  * [Request Handlers](#request-handlers)
  * [Testing a component with Jest and React Testing Library](#testing-a-component-with-jest-and-react-testing-library)
  * [Benefits](#benefits)
  * [In summary](#in-summary)
  * [Extras](#extras)
  * [Folder structure](#folder-structure)
  * [API](#api)
- [Next steps](#next-steps)

</td></tr></table>

## Motivation

**First**: when working on a new feature or simply prototyping, we want our UI components to get mock data that matches exactly what we expect from the server, and we want them to do so in the same way they would interface with a REST or GraphQL endpoint. 

**Second**: when running front end tests, we want to avoid making actual network requests and instead mock the response. Developers usually approach this problem by mocking the underlying library used to make HTTP requests, such as `axios` and `fetch`, mocking the client, supplying additional props to determine if the component is being called from a test, running an E2E test specifically for this, or not testing anything at all. In many cases, these approaches can lead to code repetition and brittle tests that ultimately lower how confident we are in the code we are shipping.

How can we accomplish both of these as easily and seamlessly as possible, without having to rely on multiple external libraries, JSON servers, or complicated set-ups? Let’s find out!


## Goals

In order to have a better development experience during development and testing, it would be great if we could:

* Test our components with real data and network operations exactly as we would with actual endpoint(s)

* Avoid having to mock `axios`, `fetch`, `swr`, `react-query`, `apollo-graphql`, etc

* Avoid changing the implementation details of our component(s) to accommodate some specific test case(s)

* Intercept the network requests our components make, provide a function to handle them, and return some mock data back to the component

* Easily handle testing both success and failure cases for each request (different error codes, error messages, etc)

* Reuse the same mock infrastructure and mock data for both development and testing 

* Reuse the same approach for both `REST` and `GraphQL` requests

* To achieve all of the above, ideally we could do so with a relatively minimal set-up and low-maintenance cost


## Enter Mock Service Worker

The utility functions and most snippets you’ll find in this document make use of the [msw](https://mswjs.io/) library under the hood. In essence, `msw` leverages [Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) to intercept network requests and respond with the mock data you provide for that particular route/scenario. It is also the approach [recommended](https://testing-library.com/docs/react-testing-library/example-intro) by `React Testing Library` for what we want to accomplish here. 

`msw` **makes it possible for UI components to make network requests just as they would in production, but instead receive mock data that at the same time can be reused for testing**. That being said, the additional helpers/set-up you’ll find below are small wrappers that make it a bit more convenient to achieve the above goals and require less boilerplate code to set things up in the monolith or even a monorepo architecture. 


## Mocking an endpoint for development

Imagine you’re ready to start working on the UI for this new feature/product you got assigned, and you run into one or more of the following situations: 

* The back end developers haven’t finished (or even started) working on one or more of the endpoints you need and thus you can’t use them in your component yet – a very common case. 

* You’re prototyping something quickly, something for which there’s no existing endpoint, and all you want is to start displaying content in your UI and get unblocked.

* You decided to take advantage of the company’s new benefit and are working from a cabin in the mountains for the next 6 months. It’s a really secluded place, real pretty and no need to worry about social distancing, but the catch is that the internet is almost dial-up slow or nonexistent at times.

* For any of the above cases, you would normally stub some data via JSON files, a separate JSON server, or something similar. But this can easily lead to maintainability issues and throw-away code.

Let’s see how we can do things more efficiently. Note that throughout the examples below, we’ll be working inside a module called `users` – think of it as the `expert` or `textbook-solutions` modules in the monolith. First, some set-up so that the examples make sense:

<details>
<summary>index.tsx</summary>

```javascript
// users/index.tsx, the entry point to our React app

import * as React from 'react'
import * as ReactDOM from 'react-dom'
import { Users } from './components/Users'

// How we typically get props injected in the twig file in the monolith
const props = (window as any)['_props']

// Import and initialize the mock Service Worker to mock whatever network requests
// we want. Comment these 3 lines when you don't need to mock the endpoints anymore.
import { setupWorker } from 'utils/test-utils/msw/setupWorker'
import { usersInitialRequestHandlers } from 'users/test-utils/users'
setupWorker(usersInitialRequestHandlers)

// Render the app
ReactDOM.render(<Users {...props} />, root)
```

</details>

<details>
<summary>Users.tsx</summary>

```javascript
// users/components/Users.tsx

// The component we'll be using for mocks during tests and development.
// All it does is fetch a list of random users and renders them in the UI.
import * as React from 'react'
import { useState, useEffect } from 'react'
import axios from 'axios'

export const Users = () => {
  const [users, setUsers] = useState([])

  useEffect(() => {
    const fetchData = async () => {
      const { data } = await axios.get('https://randomuser.me/api/?results=3')

      setUsers(data?.results ?? [])
    }

    fetchData()
  }, [])

  if (users.length === 0) {
    return <div>No users available!</div>
  }

  return (
    <ul>
      {users.map(({ name, location }: any) => (
        <li key={name.first}>
          {name.first} - {location.city}
        </li>
      ))}
    </ul>
  )
}
```

</details>

If you’re curious about what the `setupWorker` function we imported in `index.tsx` does, we’ll cover it in more detail later. For now, what’s important is that it allows to start our mock Service Worker to intercept requests. This Service Worker sits in `src/Control/mockServiceWorker.js`, is meant to only be run in development, never in production, and we should not have to edit this file unless msw pushes an updates that requires updating this as a result. 

So how do we intercept requests then? We use `Request Handlers` for that.


## Request Handlers
In our `index.tsx`, notice this line: 

`import { usersInitialRequestHandlers } from 'users/utils/test-utils/usersInitialRequestHandlers'`

And the contents of that file:

<details>
<summary>usersInitialRequestHandlers.ts</summary>

```javascript
import { rest } from 'msw'

export const usersInitialRequestHandlers = [
  rest.get('https://randomuser.me/api/', (req, res, ctx) => {
    return res(
      ctx.status(200),
      ctx.json({
        results: [
          {
            name: { first: 'Ayame' },
            location: { city: 'Tokyo' },
          },
          {
            name: { first: 'Marcus' },
            location: { city: 'Zürich' },
          },
        ],
      }),
    )
  }),
]
```

</details>

This is where most of the magic happens. We have an array containing one mocked request for the endpoint that we care about in this example, `https://randomuser.me/api/`, but there could be more for others we want to match based on URL, method, or other criteria. Because of the 3 lines of code we added to `index.tsx`, under the hood when `msw` sees a request matching a resource for which there’s a request handler defined, it will intercept it and respond with the mock data that we passed to the res function. So now if we take a look at our network panel in the browser, we’ll see something like this:

<div align="center">
  <img src="../images/msw-req-res.png"  width="40%" height="40%">
</div>

As you can see, the request never actually made it out – the mock Service Worker caught it and handled it with the mock data we provided, which the `Users` component used to render to the UI. Just as easily, we could also add additional request handlers with different data to ensure our component is accounting for when the response is a `500`, when the results array is empty, and so on.

It’s also worth mentioning that in the world of `msw`, there are two kinds of `Request Handlers`:

**Initial Handlers**: those passed to the `setupWorker` or `setupServer` functions initially, like the one we just saw in the above example. Think of them as: for a given module or app for which I have some endpoints that I want to mock, I’m going to have a set of initial request handlers watching those endpoints and responding with some default mock data.

**Runtime Handlers**: when working with Jest / RTL test files, runtime handlers are those that we define directly inside our individual test cases, which allow us to mock any endpoints we want and have those changes only run for the duration of that particular test. You’ll find an example below when we declare the `Users.test.tsx` file.

Speaking of tests, can we reuse everything that we’ve done until this point? Yes we can, let’s take a look at that in the next section.

## Testing a component with Jest and React Testing Library

In the React community, `React Testing Library` is the preferred technology for writing unit and integration tests. We also added it to the monolith at the end of last year, and so it’s what I’ll be using for the examples below. However, note that `msw` also supports E2E testing tools like `Cypress`. First, let’s bring up the `setupTests` file that is going to run automatically before every test:

<details>
<summary>setupTests.js</summary>

```javascript
// utils/test-utils/setupTests.js

/**
 * This file is passed to Jest's `setupFilesAfterEnv` option.
 * See: https://jestjs.io/docs/en/configuration#setupfilesafterenv-array
 * This allows us to run the code below immediately after the test
 * framework has been installed and before any tests are run.
 */
require('@testing-library/jest-dom/extend-expect')
require('./msw/setupServer')
```

</details>

In the monolith, I’ve added the `setupFilesAfterEnv` option to Jest’s config, which runs this file as explained in the above comment. Note that regardless of whether you are using `msw` or not, this file is a really handy place to run code that enhances your tests like we’re also doing here with `jest-dom/extend-expect`.

So in the above file, our `setupServer` import internally calls to `msw` to start a server (not a Service Worker like before) that will intercept network requests when we run our tests. **This enables our tests to reuse the same mocking set-up that we laid out in the previous section for mocking API calls**. This means there’s no need for us to have one set of logic for mocking network requests and a separate one for testing, an approach that would inevitably end up with overlaps and redundant code. We also don’t have to mock axios or fetch, our client, or run a specific E2E test for this either.

Now we’re going to add a test file for our `Users` component from the previous example:

<details>
<summary>Users.test.tsx</summary>

```javascript
// users/components/Users.test.tsx

import * as React from 'react'
import { render } from '@testing-library/react'
import { server, rest } from 'utils/test-utils/msw/setupServer'
import { Users } from './Users'

// When the Users component mounts and calls the endpoint, our Initial Request Handler
// will intercept it and respond with the mock data we set.
test('Renders a list with the correct number of users', async () => {
  const { findByRole } = render(<Users />)
  const usersList = await findByRole('list')

  expect(usersList.children).toHaveLength(2)
})

// In this case, we're defining a Runtime Request Handler, which means that Users
// will instead be getting the mock data we set right here.
test('Renders placeholder test when no results are returned by the API', async () => {
  server.use(
    rest.get('https://randomuser.me/api/', (_req, res, ctx) => {
      return res(
        ctx.status(200),
        ctx.json({
          results: [],
        }),
      )
    }),
  )
  
  const { findByRole } = render(<Users />)
  const usersList = await findByRole('list')

  expect(usersList.children).toHaveLength(2)
})
```

</details>

Before each test in this file runs, Jest is going to look at `setupTests.js` and execute the code in it, causing our mock server to start. In the case of the first test, the `Users` component will receive the mock data set in our initial request handler, while the second one defined its own runtime handler with the purpose of mocking this endpoint differently *only* for this test. 

Our tests above pass, and as expected if we make the following change to the first one, it will fail:

`expect(usersList.children).toHaveLength(3)`

<div align="center">
  <img src="../images/rtl-test.png"  width="40%" height="40%">
</div>

Remember this line inside the component’s `useEffect` function:

`axios.get('https://randomuser.me/api/?results=3')`

Notice that we asked for 3 results, and with the latest change we made to the test, we are asserting that we have 3 results. But the reason the test fails is because our msw test server saw that we had a request handler for this URL and responded with our mock data instead, which had 2 user objects in it. 


## Benefits

* Allows for rapid UI development and automated testing using the same underlying data and infrastructure.

* The wrapper functions and set-up added help us ensure that all of our teams are interfacing with this mocking functionality in a consistent manner. It also makes it that minimal work is required from a developer to use this in their app.

* Enables the developer to see how their components interact with the network just as they would with a real endpoint, and evaluate what their UIs look like and behave when there’s a success, error, or loading states just like the end-user would.

* Encourages best practices for automated testing, namely not having to mock the underlying fetch libraries and mess with implementation details.

* Flexible: it supports multiple fetch-like libraries, such as the native fetch, axios, swr, react-query, and others.

* Future proof: this is the recommended approach for mocking API data in the React Testing Library documentation. It also supports GraphQL, which is something we’re going to be investing more on in the future.

* In-production, includes documentation and how-to.


## In summary

The process for both mocking network requests on the client and writing tests powered by the same infrastructure and mock data is as follows:

* Write your React components' data-fetching logic as you normally would – use `fetch`, `axios`, `react-query`, `SWR`, take your pick.

* Create a file for your module / app / section with your `Initial Request Handlers`. Here’s where you define the endpoints you’re interested in mocking and the mock data they’re going to be responding with.

* If you want to mock client requests, add the 3 lines of setup code you saw in our example `index.tsx` file to your React app’s entry point in order to start the Service Worker (note that this is configured to only run in development and should never be run in production).

* If you want to test your components with Jest/RTL, just write your tests! If your Initial Request Handlers cover the cases you care about, there’s nothing else for you to do! But if you need to get specific, you can always define your own Runtime Request Handlers on a per-test-case basis – the `setupTests.js` file will automatically take care of cleaning those up for you after each run.


## Extras

The next sections contain other details that are worth mentioning.

## Folder structure

```
// The Service Worker generated by `msw`. This file is in production already and will
// only be started during development (never in production). It should not have to be modified unless
// an update to `msw` requires us to do so.
src/Control/mockServiceWorker.js

// The files below are inside src/js/src in the monolith.

// Automatically called by Jest in `setupFilesAfterEnv` (package.json -> Jest config)
utils/test-utils/setupTests.js

// Our `msw` set-up / utility wrappers
utils/test-utils/msw/
- setupWorker.ts <- for mocking network requests during development
- setupServer.ts <- for mocking network requests when running automated tests
- initialRequestHandlers.ts <- import your module's initial req handlers into this file

/****** SUGGESTED STRUCTURE FOR MOCKING REQUESTS & WRITING TESTS ******/

// Note that this is only a suggestion and it's what we're adopting for the Tutor Marketplace
// `expert` module. But go with the approach that you feel works best for your app.

// Example `expert` module with two separate sections to render: Profile and Answered Questions.
// This is a simplified version of our actual `expert` module in the monolith.

expert/components/
- Profile
  - Profile.tsx
  - Profile.text.tsx
- AnsweredQuestions
  - AnsweredQuestions.tsx
  - AnsweredQuestions.text.tsx

expert/test-utils/
- answered-questions/
  - initialRequestHandlers.ts
  - mockData.ts
- profile/
  - initialRequestHandlers.ts
  - mockData.ts
```

## API

Internally, our wrappers around `msw` sit in the global `utils` module in the monolith, here’s a [link](https://git.coursehero.com/coursehero/coursehero/-/tree/master/js/src/utils/test-utils/msw). Take a look at the library’s [documentation](https://mswjs.io/docs/getting-started/mocks/rest-api) and API (it’s small) where you can find recipes and other specifics.

# Next steps
1. [[Test Driven Development|Test-Driven-Development]]
1. [[Introduction to Testing Library|Introduction-to-the-Testing-Library]]
1. [[Testing Principles|Testing-Principles]]
