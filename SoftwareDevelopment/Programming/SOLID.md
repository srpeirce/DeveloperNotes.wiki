# SOLID Principles

These are common principles that you will be asked about at pretty much any job interview. 

- Single Responsibility
- Open for extension, closed for change
- Liskov Substitution Principle
- Interface Segregation
- Dependency Inversion Principle

## Single Responsibility Principle

In my experience a responsibility boils down to **one reason to change**.

I think it can be applied to contextually to many things, including classes, methods, even microservices.

Example: If we have a `CarService` that is responsible for creating a car and saving a car to database, it sounds like we are mixing 2 responsibilities. 

This might be better split into 2:
- `CarFactory` - Responsible to create/initialise the car.
- `CarRepository` - Responsible to save the car to a data store.

Each of these classes only have 1 reason to change, that makes the code easier to understand.

## Open for Extension - Closed for change Principle

This means we can add new functionality or behaviour without changing/breaking existing code.

A traditional example would be to use inheritence, to inherit from a class and add additional functionality. Generally these days we try to avoid inheritence as the `goto` way of re-using code.

We can instead extend functionality by composition and strategy pattern.
e.g. `ShoppingCartService` might have an `IPayment` property. 
IPayment might initially only be `CardPayment`...but later we might add `PaypalPayment` or `BitcoinPayment` - so long as they implement the `IPayment` interface then we have extended the functionaluty without changing the `ShoppingCartService`.

We could also use decorator pattern.
e.g we have an interface `IUserRepository` with a concrete implementation `UserRepository`.
We could decorate `UserRepository` with a `UserRepositoryCacheDecorator` and add some cache. This would be configured in the IOC config for your application. You could then add in a `UserRepositoryStatsDecorator` and record some `StatsD` stats. This can be quite a neat way of adding behaviour to an exisitng class with an interface without changing it or having to add multiple layers of inheritence.

## Liskov Substitution Principle

Does it make sense for classes to be used interchangeably?

e.g. You have a vets application. 
`Vet` has a `Name`.
`Nurse` has a `Name`.
`Customer` has a `Name`.

These all inherit from a base class `Person`. 

Now we have `Pet` that also has a `Name`. 

This does not make sense for `Pet` to inherit from `Person` even though it has the same properties/charecteristics....it's just confusing and doesn't make sense!!!
We shouldn't be able to substiture a `Person` for a `Pet` *as much as we might want to lol ;-P*

## Interface Segregation Principle

Interfaces should be quite specific, it's okay for a class to inherit from multiple interfaces.

Example: We have an interface called `ITetrisBlock` that all the different shaped tetris blocks implement.

Now we have a cool new feature that the `LineTetrisBlock` and the `SquareTetrisBlock` can magically pause for 3 seconds. We add the `Pause()` method to `ITetrisBlock` and implement it on the 2 that we care about. The other tetris blocks have a `throw new NotImplementedException()` for the new method.

This is s a code smell...you should think about splitting the interfaces. Here all of the TetrisBlocks could implement `ITetrisBlock` and then the Line and Square could also implement `ITetrisBlockPauseBehaviour` or whatever awesome name you want to give that makes sense.

## Dependency Inversion Principle (DIP)

Instead of our high level classes depending on the low level, they should instead depend upon abstractions...low level then depend ong the higher levels (hence the use of the word *inversion*).

E.g. we have domain level service called `OrderService`. This needs to save data to the database...instead of referencing the `Data Access Layer` directly, it will instead reference a `IOrderRepository` that is at the domain level.

The concrete implementation `OrderRepository` in the `Data Acecss Layer` references the `IOrderRepository` in the domain level...so the dependencies have now been reversed.

Basically, everything should hang off the domain level.

We usually use an IOC container to stitch everything together.

## References

- Just rambling notes from top of my head.
- Over the years I have read various books and articles including the `Gang of four`, `Head First design patterns` that will have talked about SOLID.