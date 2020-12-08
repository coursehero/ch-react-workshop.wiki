>
> 🔥 Oh no! Our website is broken again! 🔥
>
 
We wanted confidence that our software is reliable. Come to our workshop to learn how we added test coverage to the legacy as well as modern parts of our website.

# Prerequisites
[HTML5](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5), modern [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript). No experience with testing required. Knowledge of [TypeScript](https://www.typescriptlang.org/) welcome but optional.

For [Cypress](https://www.cypress.io/), knowledge of [jQuery](https://jquery.com/) is highly recommended.

# Introduction

<details>
<summary>What is Course Hero?</summary>

<table><tr><td>
<br>

[Course Hero](http://coursehero.com) (CH) is a crowdsourced learning platform that contains class notes, study guides, practice problems, user submitted questions with answers from our tutors and original materials uploaded by educators. Users can either buy a subscription or upload their original documents to receive unlocks that can be used to download full CH documents. 
</td></tr></table>
</details>

<details>
<summary>CH App</summary>
<table><tr><td>

 For our workshop we have implemented a simplified version of our document library that contains several fake documents. The front page features a search box with an autocomplete dropdown that lets you select a document and redirects to a page we call a _DocumentLanding_. On this page you can see information about document you found such as the school and course it belongs to on the top, a list of related documents on the left and a partially shown document in the middle of the page - if you want to unlock the full version, you will have to sign up for our service.
</td></tr>
<tr><td>
</td></tr>
<tr><td>

From a technical standpoint this website is a mix of legacy and modern technologies, resembling the non-ideal situation of most codebases that have been around for a while. On the backend we have a legacy Node/Express (alternatively also a Python/Flask) server responsible for the few endpoints our frontend needs (`/search` and `/doc_info`). The only page that the backend renders is the _FrontPage_ with the search box that uses a mix of static HTML and jQuery. The frontend uses React and TypeScript. The only page we have implemented for this workshop is the _DocumentLanding_ page responsible for rendering a blurred document and navigating users to a paid section.
</td></tr></table>
</details>

<details>
<summary>Learning outcomes</summary>
<table><tr><td>
<br>
Our goal for this workshop is to take this legacy website that often breaks in production and to add tests to it.

Some of the technologies we will use are Testing Library (DOM, React and Cypress Testing Library), Cypress, TypeScript, msw and aXe. 
</td></tr></table>

</details>

# How are we going to do it?

<details>
<summary>
There are different schools of thought. Here is some recommended reading.
</summary>

<table><tr><td>
<br>

* [Testing pyramid](https://www.browserstack.com/guide/testing-pyramid-for-test-automation)
* [Testing trophy](https://kentcdodds.com/blog/write-tests)
* [Adding Testing to an Existing Project](https://kentcdodds.com/blog/how-to-add-testing-to-an-existing-project)

</td></tr></table>
</details>

<details>
<summary>
Let's focus on the things that provide best return on investment. Here are the steps we recommend to add test coverage to a project.
</summary>

<table><tr><td>
<br>

 1. **Turn on [[static analysis|Static-Analysis]]**: ESLint + Prettier + TypeScript

TypeScript does have a steep learning curve but it is well worth it as it will eliminate an entire category of bugs.

RTL tests are amazingly fast so you can run them automatically on every `git push`.

<table><tr><td>
💡 Tip: The conversion to TypeScript doesn't have to happen overnight. 
<br><br>
You can convert your project little by little: read how we did [[Incremental migration at Course Hero|https://kevinwil.de/incremental-migration/]].
</td></tr></table>


 2. **Implement an E2E test**. 

This will cover the most important user flow of your app. In our workshop we will create a [[Cypress test|Introduction-to-Cypress]] that visits the frontpage, searches for a document, gets redirected to the _DocumentLanding_ page and checks out a few related documents.

<table><tr><td>
💡 Tip: You can use Cypress regardless of the framework or library you are using.
</td></tr></table>

 3. **Write [[more tests|Introduction-to-the-Testing-Library]]** using jest and React Testing Library (RTL).

<table><tr><td>
💡 Tip: RTL tests are amazingly fast so you can run them automatically on every `git push`.
</td></tr></table>

Additionally, we will consider other topics such as accessibility, mocking, test driven development and so on.
</td></tr></table>
</details>

# Journey through Automated Testing
1. [[Testing Principles|Testing-Principles]]
1. [[Introduction to Testing|Introduction-to-Jest]]
1. [[Introduction to Accessibility|Accessibility-Testing]]
1. [[Introduction to Testing Library|Introduction-to-the-Testing-Library]]
1. [[Introduction to Cypress|Introduction-to-Cypress]]
1. [[Guide to Mocking|Comprehensive-guide-to-mocking]]
1. [[Test Driven Development|Test-Driven-Development]]

# Next Steps
* Add a [[comprehensive test coverage|Adding-Test-Coverage]] for the CH App.
* Master the [TypeScript](https://www.typescriptlang.org/) language.
* Take the [Testing JavaScript](https://testingjavascript.com/) class for a deeper dive into the world of automated testing!