# Architecture

Uncle Bob says that architecture and design are the same thing in his `Clean Architecture` book :-)

## The concerns of architecture

- Function - software doing stuff
- Separation of components - how different parts of software and teams work together
- Data management - How applications save/return/transfer data

## What is good architecture

The measure of good architecture is the how much effort is required to meet the business requirements over time.

- If the effort is low and stays low overtime, then the architecture is good.
- If the effort grows with each new release, then the architecture is bad!

> Goal of good architecture is to build a system that minimises effort, and maximises productivity.

## Don't fall into the trap

We are often pressured into rushing and taking shortcuts by the business.

> "We will clean it up later"

We rarely cleanup rushed code, instead we move onto the next feature.

We leave technical debt in our wake as the bad code and shortcuts pile up. Eventually we hit the point where it's difficult to deliver even the simplest features.

> An analogy I though of...it's much easier to wash up the dishes as you go along. The longer you leave them the more stuck on the dirt gets and the amount of effort massively increases.

## Work smart to work fast

In `Clean Architecture`, Uncle Bob references a study that shows you work quicker following [TDD](TddAndBdd). From my experience this is true...there are less mistakes, more confidence, less back and fourth churn with QA, etc.

Don't be over confident and try to be a hero, this leads to mistakes and poor code/architecture. **Follow good practice!**

**Take the quality of the architecture seriously!!!!**

## What if we're already in a mess

Developers often want to re-write the app...

> "This time we'll do it right"

This is rarely the case, we usually end up repeating the same mistakes. Seriously consider if re-write is correct, or if we can refactor our application over time to be better.

- Where are we at the mo? *Big ball of mud*.
- Where do we want to be? *Shiny microservices*.
- How are we going to get there? *Let's pull pieces of functionality out of the ball of mud as we go along instead of huge re-write. Much less risk involved, and we can continue to deliver business value as we go*.

## The value of software

Software provides 2 values to stakeholders:

1. Behaviour
2. Structure

We developers are responsible to both of these values. Too often we only focus on the behaviour and not the structure.

> We must not neglect 1 for the other!!!

If we neglect the structure then we will eventually render the software useless.

### Behaviour

We provide *value* by delivering software that makes or saves stakeholders money.

Many programmers think there job is only to deliver features and fix bugs...**they are wrong!!!**

### Structure

We provide *value* by making sure our software is actually soft...it should be easy to change when stakeholders add new requirements or change their mind.

The difficulty to implement the change should be of proportion to the *scope* of the change, and not to the *shape* of the change.

The difference between *scope* and *shape* that drives up the cost of development.

> Costs spiral out of control when a small *scoped* change requires ever increasing amounts of effort because of the *shape* of the architecture.

We have to strike a balance between:

- Working software that is hard to change
- Easy to change software that doesn't work

> At one of my previous jobs, the architecture was so complex that it took weeks of dev effort to show a couple of extra boxes on the UI...It wasn't pretty! Unfortunately this is the norm for some developers...as a developer who had come in to work on the software it is very de-moralising and makes you question if you are actually a decent dev! not a great place to be...it's hard to explain to the business how a seemingly minor change will take so long to make!

## Fight for the architecture

We commonly fail by concentrating on unimportant features of the system instead of architecture.

> Business managers aren't equipped to evaluate the importance of architecture, that's what we are for! We need to assert it's importance over the importance of features.

### Fight

We sometimes have to go into a fight with the business to get the time to work on architecture.

All parts of the business are fighting for what they think is best for the company, we have to face this head on.

> This is especially important for architects as that's their job :P

If architecture comes last, changes will become horrendous, this means we have failed! :-(

## Useful Resources

- [Clean Architecture - Robert C Martin](https://www.safaribooksonline.com/library/view/clean-architecture-a/9780134494272/)