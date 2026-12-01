# Playwright Demos 🧪

Automated browser testing projects using JavaScript and Playwright.

[![Playwright Tests](https://github.com/Don-Doricent/playwright-demos/actions/workflows/playwright.yml/badge.svg)](https://github.com/Don-Doricent/playwright-demos/actions/workflows/playwright.yml)

I created this repository to practice writing automated tests for real websites.

My background includes both web development and software testing, so I wanted to apply those skills to projects I've actually worked on.

## Current Test Suite

### Bill Harris Art

Automated smoke tests for [BillHarrisArt.com](https://billharrisart.com/), an artist portfolio website.

The suite covers four scenarios:

| Test | What It Checks |
|---|---|
| Home Page | The homepage loads and displays its main heading. |
| Studio | The Studio link navigates to the correct page and displays the expected heading. |
| Paintings | The Paintings page opens and contains images. |
| Get Started | The Get Started interaction reveals the class signup section. |

These tests focus on important user-facing interactions rather than trying to test every part of the website.

## Built With

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Running the Tests

Clone the repository:

`git clone https://github.com/Don-Doricent/playwright-demos.git`

Navigate into the project:

`cd playwright-demos`

Install dependencies:

`npm install`

Install Playwright browsers:

`npx playwright install`

Run the test suite:

`npm test`

Playwright runs the tests in headless mode by default.

## Continuous Integration

The repository includes a GitHub Actions workflow configured to:

1. Run when code is pushed or a pull request is opened.
2. Set up Node.js and install dependencies.
3. Install Playwright browsers.
4. Execute the automated tests.

This provides a way to check important website behavior as the project changes.

## What I'm Learning

This repository has helped me practice:

- Writing automated tests in JavaScript.
- Locating elements using selectors and accessible roles.
- Testing navigation and page content.
- Using assertions to verify expected behavior.
- Running tests through GitHub Actions.
- Thinking about software quality from both a developer's and a tester's perspective.

## Next Steps

I'd like to expand these tests over time by adding more coverage, improving test reliability, and exploring additional testing scenarios.

---

**[My Portfolio](https://dondoricent.netlify.app/)** · **[LinkedIn](https://www.linkedin.com/in/donald-doricent/)**
