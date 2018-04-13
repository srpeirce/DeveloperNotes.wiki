# Patterns

Patterns are ways of describing a way of writing code, without having to describe the detail. Effectively you can talk at a higher level.

e.g. I can say that  "I'm using the builder pattern in my unit tests" instead of "I've got an object that blah blah blah blah describing a load of implementation details". 

It's akin to something like "Fold in the flour" in cooking...where *folding* would be the pattern.

## Builder pattern

A class who is responsible for building other classes.
StringBuilder is common example.

Builder pattern is quite often used in unit tests. There will be some default values that can then be overridden. e.g.

```csharp
carBuilder
.WithDieselEngine()
.WithAlloys()
.Build();
```

## Factory pattern

...

## Repository pattern

...

## Strategy pattern

...

## Decorator pattern

Can decorate existing behaviour. 
Via inheritence or by using IOC container. 

For things like adding a cache to a repository I would prefer using IOC. Not sure I would use decorator pattern for business logic...maybe I would in the right situation.

## Chain of responsibility Pattern

Something needs processing, each link in chain decides whether it is responsible for processing this. If not, it carrys on.

