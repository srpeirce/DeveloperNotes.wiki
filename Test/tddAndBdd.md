# Test Driven Development (TDD) and Behavior Driven Development

## TDD

TDD is so called because you write your tests before writing any functional code.

Your tests drive the development of your application...this helps you to focus on driving the business value (making the tests pass), as opposed to adding all sorts of complication that may not be needed (at least not yet).

- It helps you think about how your code is going to be used, and can lead to better design.
- I am guilty of writing code before any tests, to then find it super difficult to write the tests.

We follow the [Red, Green, Refactor](redGreenRefactor) steps to write our tests (see below).

## How does BDD compare to TDD

I have heard people say that "BDD is TDD done right".

### TDD Fail :/

A dev follows TDD, they write some beautiful code...all is good! Unfortunately the dev misunderstood the requirements and has actually built the wrong thing.

If the tests you are writing aren't 

### So how does BDD help

Instead of requirements documents or lengthy acceptance criteria, the business (BA/Product owner?) works with the devs and QAs to come up with some acceptance criteria that follows the "Given, When, Then" syntax (aka gherkin syntax).

The developers then use these tests as the basis of their automation tests, and the QAs use these as the basis of their test cases or exploratory testing.

Because they were written by the different disciplines together, everybody has the same understanding.

### Outside-in testing

Todo.

## Types of tests

### Unit tests

### Intergration tests

### Service tests

## Useful resources
