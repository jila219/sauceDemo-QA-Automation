# sauceDemo-QA-Automation
A personal QA automation project for practising software testing with an Agile workflow. The project tests [SauceDemo](https://www.saucedemo.com/), a demo e-commerce application, combining manual testing with automated test cases written in Java.

> **Status:** In Progress

## Project overview

This project was created to practise the full testing workflow on a real web application: planning work in sprints, writing user stories and acceptance criteria, designing test scenarios, executing manual tests, and then automating selected cases.

SauceDemo is used as the application under test because it covers the core flows of an online store, including login, product browsing, the shopping cart, and checkout.

## Objectives

- Apply Agile and Scrum principles to organise the testing work
- Write user stories and acceptance criteria
- Create test scenarios using Gherkin
- Perform manual testing of the application
- Automate test cases using Java, Selenium WebDriver, and Cucumber

## Tools and technologies

| Area | Tool |
| --- | --- |
| Programming language | Java |
| Browser automation | Selenium WebDriver |
| Test framework | Cucumber / Gherkin |
| Version control | Git & GitHub |

## Project structure

```text
saucedemo-qa-automation/
├── docs/           # Agile documentation and test cases
├── features/       # Cucumber feature files written in Gherkin
├── src/            # Automation source code
└── test-results/   # Test execution reports
```

## Project methodology

The project is organised into multiple sprints following an Agile-inspired workflow. Each sprint follows the same cycle:

1. Select user stories from the backlog
2. Write acceptance criteria for each story
3. Design test scenarios in Gherkin
4. Execute manual tests and record the results
5. Automate stable, repeatable test cases
6. Review the sprint and update the documentation

## Test coverage

Testing focuses on the main user flows of the SauceDemo store:

- **Login** — valid and invalid credentials, and locked-out users
- **Products** — viewing the product list and sorting products
- **Cart** — adding and removing items, and checking cart contents
- **Checkout** — completing the checkout form and finishing an order

### Example Gherkin scenario

```gherkin
Feature: Login

  Scenario: Successful login with valid credentials
    Given the user is on the SauceDemo login page
    When the user enters a valid username and password
    And the user clicks the login button
    Then the products page is displayed
```

## Getting started

### Prerequisites

- Java Development Kit (JDK)
- Git
- A web browser, such as Google Chrome
- An IDE, such as IntelliJ IDEA or Eclipse

### Clone the repository

```bash
git clone https://github.com/<your-github-username>/saucedemo-qa-automation.git
cd saucedemo-qa-automation
```

Replace `<your-github-username>` with your own GitHub username after you publish the repository.

### Run the tests

Open the project in your IDE, let the project dependencies load, and run the Cucumber test runner class. Test execution reports are saved under `test-results/`.

> If you add a build tool such as Maven or Gradle to the project, add the exact run command for it in this section.

## What I am learning

- Writing clear, testable user stories and acceptance criteria
- Designing behaviour-driven test scenarios in Gherkin
- Locating web elements and automating browser actions with Selenium WebDriver
- Structuring an automation project so tests are readable and maintainable
- Using Git and GitHub to track changes and document progress

## Project status

**In Progress** — new sprints, test scenarios, and automated cases are added as the project develops.

## Disclaimer

This is a personal learning project. It does not represent professional work experience.
