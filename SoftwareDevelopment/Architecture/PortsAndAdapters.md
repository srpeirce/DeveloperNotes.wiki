# Ports and Adapters

Also known as Onion or Heaxagonal Architecture.

This is an architectureal pattern. Instead of thinking of the application in layers, instead think of it as a hexagon with the domain in the middle.

Everything points in.

At the edges we have adaptors for input and output. E.g. we might have a WebAPI and Service bus adaptors for entry, then email, service bus, SQL, NoSQL adaptors on the other side.

![Ports And Adapters](PortsAndAdapters.png)

## References 

Implementing Domain Driven Design - Vince Vaughn    