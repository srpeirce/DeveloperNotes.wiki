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

Imagine this scenario...

- A developer has adopted TDD and writes some awesome code
- They've done a great job, after all all the tests are now passing
- THey push the code to the repository, and it gets built and deployed...AWESOME!!!

Unfortunately the dev misunderstood the requirements and has actually built the wrong thing.

Your code is only as good as the tests you write, and if your tests don't test the correct thing then you are going to find yourself in some bother.

### So how does BDD help

Instead of requirements documents or lengthy acceptance criteria, the business (BA/Product owner?) works with the devs and QAs to come up with some acceptance criteria collaboratively.

The acceptance criteria is written in the ["Given, When, Then" gherkin syntax](Gherkin).

The developers use these tests as the basis of their automated tests, and the QAs use these as the basis of their test cases/exploratory testing.

Because the acceptance criteria was written collaboratively by the different disciplines, we are much more likely to build and test the correct thing.

### Outside-in testing

Todo.

## Types of tests

### Unit tests

### Intergration tests

### Service tests

## Useful resources