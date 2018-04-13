# Code Smells

When the code doesn't feel quite right, it might not necessarily be wrong but there is just something a little *smelly* about it that might suggest there is a problem.

It's more of a feeling than any hard and fast rules.

Maybe likening to 

- somebody in a big coat acting shifty in a shop
- the milk smells funky when making a cuppa
- 

There are some common smells to keep an eye out for.

## Magic strings

This is where we are littering our code with `"magic strings"` - constants be better...or something else? 

## Hard to read code

If I can't understand the code, then it's a smell. Can we make it easier to understand?

I want to read the code and understand the behaviour very quickly, I don't want to have to read a load of implementation details to determine what it is trying to do.

## Confusing naming

Naming is difficult...try and name things to give meaning.
Don't shorten names of things...don't name things after patterns if they don't follow that pattern...e.g. don't call something "UserFactory" if it doesn't follow factory pattern.

## Comments

We want to use comments in code as little as possible. Occasionally there maybe some reason we need one, but normally we want the code to do the talking.

Why? Because people usually update the code and not the comments...then it is confusing!

I have seen so many examples with code

`// This is a botch, do it better in next release` that is years and years old.

`// Hack hack hack` Errr wtf...I have no idead the desired behaviour.

`// Delete this` but then the code isn't deleted. WTF.

- Only add code comments if avsolutely have to. Make sure they are meaningful. Maybe ask someone else if the code makes sense without telling them any context?
- Don't leave commented code - delete it...if it's commented then it's not needed. If it's code that did exist, then it will be in version control history.
- Don't commit code with `todo` comments. Better to create some technical debt items? These are never going to get done.

## Anemic models

The benefits of Object Orientated Programming is the combination of data and logic. See alot of instances where the models are just bags of getters and setters, and then behaviour is put on a service.

```
var orderTotal = order.CalculateTotal();
```

versus

```
var orderTotal = OrderService.CalculateTotal(order);
```

Is there any benefit to putting that in a service class instead of the object? What is more readable?

Also, better code re-use having the logic inside the order as reduces a dependency on OrderService.

Maybe order should be a value type, but that's another story.

## Long methods/functions

- The longer the method or function, the more cognitive power it takes to digest. It's easier to have small methods that are easily understood.

## Lots of nested curly braces

- When we get 2 or 3 levels deep of nesting, this should start ringing alarm bells. This code is going to be hard to read/understand.

## Layers of inheritence

Favour composition over inheritence. I have worked in places where there are layers and layer (and more layers) of inheritance and it's a bloody nightmare to make any change.

## Diamonding (one for the JavaScript)

Where code forms a diamond shape lol. Usually promises are involved.


## And so on

...


## References

- These are just my ramblings at the moment but previously read the following that definitely have some influence
  - Clean Code
  - Domain Driven Design