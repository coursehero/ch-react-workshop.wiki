Welcome to the Frontend Testing Workshop wiki!


# Prerequisites
[HTML5](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5), modern [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript). No experience with testing required. Knowledge of [TypeScript](https://www.typescriptlang.org/) welcome but optional.

For [Cypress](https://www.cypress.io/), knowledge of [jQuery](https://jquery.com/) is highly recommended.

# Introduction

## What is Course Hero?
Course Hero (CH) is a crowdsourced learning platform that contains class notes, study guides, practice problems, user submitted questions with answers from our tutors and original materials uploaded by educators. Users can either buy a subscription or upload their original documents to receive unlocks that can be used to download full CH documents. 

## CH App
For our workshop we have implemented a simplified version of our document library that contains several fake documents. The front page features a search box with an autocomplete dropdown that lets you select a document and redirects to a page we call a Document Landing. On this page you can see information about document you found such as the school and course it belongs to on the top, a list of related documents on the left and a partially shown document in the middle of the page - if you want to unlock the full version, you will have to sign up for our service.

From a technical standpoint this website is a mix of legacy and modern technologies, resembling the non-ideal situation of most codebases that have been around for a while. On the backend we have a Python/Flask server responsible for the few endpoints our frontend needs (`/search` and `/docInfo`). The only page that the backend renders is the _FrontPage_ with the search box that uses a mix of static HTML and jQuery. The frontend uses React and TypeScript. The only page we have implemented for this workshop is the _DocumentLanding_ page responsible for rendering a blurred document and navigating users to a paid section.

The goal for this workshop is to take this legacy website that often breaks in production and to add tests to it.

# Automated Testing
* [Testing Principles](../Testing-Principles)
* [Introduction to Testing](../Introduction-to-Jest)
* [Introduction to Testing Library](../Introduction-to-the-Testing-Library)


