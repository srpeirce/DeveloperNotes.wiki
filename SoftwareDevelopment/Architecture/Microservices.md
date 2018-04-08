# Microservices

Microservices is an architectural style that addresses some of the problems with a [monolith](monolith.md).

Instead of componentising via libraries, they primarily componenentise by being split into separate apps.

They should be:

- Small
- Modular
- Independently deployable app
- Communicate through some mechanism to achieve business goal (e.g. a service bus or over HTTP)
- Minimal amount of centralised management of services

## Organisation and teams

- Microservices should be organised around business, not technology stack.
  - We want to own full verticals, not have specialised database team, etc.
- Teams should own the apps for their lifetime...not just for a project.

## Benefits of microservices

### Performance

- Microservices can be scaled out independently of one another
  - If you have a specific bottleneck (such as image preparation) you can scale that independently of your other microservices.
- You could theoretically scale out infinitely to meet any demand
- There are a number of ways to configure auto-scaling, dependent on hosting, if you are using containers, etc.

### Reliability

By having more instances, and the ability to create/delete new instances of your app quickly you have much better reliability and robustness in your application.

### Independently deployable

Microservices can be deployed independently, meaning we can much more easily understand the scope and remove large regression cycles. Continuous Delivery or Continuous Deployment are much easier in the microservice world.

### Decoupled - Parallelize development

Microservices should be decoupled from one another, this means that different teams should be able to work on them independently without issue.

### Simple

Each microservice should be relatively simple. This means it's a lot easier to pick-up and start working on something, without having to understand a huge monolith.

### Decentralised Governance

> Use the right tool for the right job
Don't have to use the same language for each microservice. Maybe some parts make more sense in node or Python than Dotnet.

### Decentralised Data
=======

## Organisation and teams

- Microservices should be organised around business, not technology stack.
  - We want to own full verticals, not have specialised database team, etc.
- Teams should own the apps for their lifetime...not just for a project.

## Benefits of microservices

### Performance

- Microservices can be scaled out independently of one another
  - If you have a specific bottleneck (such as image preparation) you can scale that independently of your other microservices.
- You could theoretically scale out infinitely to meet any demand
- There are a number of ways to configure auto-scaling, dependent on hosting, if you are using containers, etc.

### Reliability

By having more instances, and the ability to create/delete new instances of your app quickly you have much better reliability and robustness in your application.

### Independently deployable

Microservices can be deployed independently, meaning we can much more easily understand the scope and remove large regression cycles. Continuous Delivery or Continuous Deployment are much easier in the microservice world.

### Decoupled - Parallelize development

Microservices should be decoupled from one another, this means that different teams should be able to work on them independently without issue.

### Simple

Each microservice should be relatively simple. This means it's a lot easier to pick-up and start working on something, without having to understand a huge monolith.

### Decentralised Governance

> Use the right tool for the right job
Don't have to use the same language for each microservice. Maybe some parts make more sense in node or Python than Dotnet.

### Decentralised Data

Instead of a single database, each microservice is responsible for it's own data store. This means it can select an appropriate store (whether it's a SQL or NoSQL...or something else).

## The drawbacks

By introducing microservices, you are inherently introducing additional complexity.

- Calls are more expensive in the sense that everything relies on calls over network.
- More maintenance, more things to keep up to date
  - e.g updating all microservices to latest dotnet core will take more effort than in a monolith
- More complicated Continuous Integration (CI) - there will be more build pipelines, deployments pipelines, etc.
- More complexity orchestrating the services, e.g. you may end up with 100s or 1000s of services that you need to scale.
  - Do you use Docker containers and something like Kubernetes?
- Just because a microservice can be deployed independently, you may still have to give consideration as to the order that services are deployed.
  - Ideally use versioning of events/apis to ensure backwards compatibility
- Be careful of introducing dependency hell
  - If microservices call each other directly, then they are now coupled. Avoid this where possible, instead use service bus and events.
- Can be more complicated to test automatically...need to test features across multiple applications.
- Some changes will require changes to multiple microservices to provide business benefit. This may take longer if it was a monolith
  - e.g. you may have to change 5 microservices to provide business value

## Useful references

- https://martinfowler.com/articles/microservices.html
