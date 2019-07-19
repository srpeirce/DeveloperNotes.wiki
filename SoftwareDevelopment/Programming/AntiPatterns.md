# Anti-Patterns

Anti patterns are "patterns" that aren't actually good practice, and may in-fact be detrimental to your code or make it difficult to change code in the future.

## Lava Pattern
Good explanation here:
https://lostechies.com/jimmybogard/2015/01/15/combating-the-lava-layer-anti-pattern-with-rolling-refactoring/

## Service Locator Anti-Pattern

This is where we have some code, that calls a service locator to get the service it needs.

It makes testing very difficult.

e.g. 

```
public class CustomerService()
{
    public void DoSomethingMeaningul(Customer customer) 
    {
        var orders = ServiceLocator.OrderService.GetOrders();
        customer.UpdateOrdersBlahBlah(orders);
    }
}
```

> Better to inject our dependencies.

## Singleton anti-pattern

Singletons are okay where it makes sense, but would rather these are configured by IOC container. E.g. It's best practice to use singleton for CosmosDB client.

We want to avoid using static singletons...e.g.

```
public class CustomerService()
{
    public void DoSomethingMeaningul(Customer customer) 
    {
        var orders = ServiceLocator.OrderService.GetOrders();
        customer.UpdateOrdersBlahBlah(orders);
    }
}
```

It makes it hard to test, we are dependent on the concrete implementation and not an interface, we cannot inherit, etc. etc.

> Better to configure in IOC container and inject dependencies.

## God Object Pattern

An omnipotent object in your application that does everything, and everything depends upon it.

