# Gherkin language (Given, When, Then)

Gherkin is a language originally written for the Cucumber BDD framework.

Over in dotnet land we can use Specflow with gherkin files.

It's a way of writing acceptance criteria that everybody can understand...that includes

- The business
- Developers
- QA

It follows syntax:

```
Feature: Some terse yet descriptive text of what is desired
    Textual description of the business value of this feature
    Business rules that govern the scope of the feature
    Any additional information that will make the feature easier to understand

    Scenario: Some determinable business situation
        Given some precondition
            And some other precondition
        When some action by the actor
            And some other action
            And yet another action
        Then some testable outcome is achieved
            And something else we can check happens too

    Scenario: A different situation
        ...
```

## Links

[Gherkin on Github](https://github.com/cucumber/cucumber/wiki/Gherkin)