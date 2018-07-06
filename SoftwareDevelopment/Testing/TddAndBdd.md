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

## TDD Skepticism

### "It's going to slow us down"

It will take time, but how else are we going to check our work? Run the application, make a change, run the application? THen there will be the manual QA ontop of that.

Also, how can we be sure that we haven't broken anything if we don't have all these tests.

### "It's going to double our effort"

We have all seen TDD done badly, 1 test to 1 class...every change to a class means we have to fix multiple tests. This is not how it should be done!

** Confidence in the code we are writing and confidence to refactor **

We are more likely to catch issues sooner, stopping wasted effort.

This approach will minimise wasted effort of building the wrong thing, and our apis will be designed to how we want them to be used rather than as an afterthought.

A bi-product of TDD is having a suite of tests that will prove that we haven't broken anything (regression).

We will unlikely have repeat bugs for the same reason, sa we will have a test when they are discovered.

It should also stop us over complicating designs and focus on business value.

### "Do we really need to write tests first? Even for trivial things?"

It's useful to practice, over time it will become muscle memory. I'm not saying test auto-properties etc.

If we have tests for simple scenarios then it is much easier to add/amend in the future. It's easy to ommit tests for a few simple changes, but these simple changes can build up over time into a complex mess.

### "Writing the 'minimal code' to make the test pass is a waste of time.

We will initially keep our solutions simple.

Pain Driven Development is the art of not fixing something until it becomes a pain. This is where the refactor step comes in.

Deferring decisions until we have more information rather than speculating for future changes means we are more likely to make the correct decisions.

### "Why are we jumping through all these hoops?"

We are professionals. We want to keep a claen codebase where we are confident to make changes in timely manner without introducing regression defects.

We have worked in projects with brittle tests
Every small change, we need to change 50 broken unit tests

It’s not intuitive – it feels very backwards
It is difficult and will take practice

The benefits of TDD is from writing the tests first. All the things we have mentioned…
 - Desigining API
 - KISS
Stopping false positives
Time saved running app
Writing tests after the production code is written is generally more difficult and time consuming. 
- Make changes to code to make it testable
Tests more likely to test implementation than the desired behaviours

By ommitting the `Red` step you risk writing tests that don't prove anything.


## Unit test to test 1 concept - fail for 1 reason

> "[...] you test one logical CONCEPT per test. you can have multiple asserts on the same *object*. they will usually be the same concept being tested."
Roy Osherove
https://softwareengineering.stackexchange.com/questions/7823/is-it-ok-to-have-multiple-asserts-in-a-single-unit-test

## Test for the negative first

Make sure we test for negative scenarios first. Things like exception checking, before writing the good code.

## How to test...what level?

### Back to front testing (bottom up)

Test at data access layers and work your way back up to user interface layers. 
This might be most comfortable for those who think in a database first way - I don't like this approach personally.

### Front to back testing (ourside in)

Start at the UI layers and work way down to data access layers

### Inside out testing

Start testing in the business layers, working way out to boundaries of the system.

## Useful resources
Practical Test-Driven Development using C# 7