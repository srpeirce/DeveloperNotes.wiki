# Routing

There are 2 types of routing

 - Conventional Routing - Configured in Startup.cs. This is most appropriate for an MVC application.
 - Attribute Routing. This is routing on the Controllers directly with attributes. This is most appropriate for Web API to allow fine grained control.
   - Can add attributes to classes or methods. Classes can inherit from each other, e.g. if added `[Route("api")]` to base controller then inherited from that and added `[Route("customer")]` would match route `/api/customer`.

> If you add attribute routing to a controller then it will not be reachable via the conventional routin.


 Example pattern:
`api/{controller}/{action=Get}/{id?}`

- Literal `api`
- Routing parameter `{controller}`
- Default routing parameter `{action=Get}`
- Optional routing parameter `{id?}`


Can add contraints...e.g.  `{id:guid}` would only match if id is a guid. Can check for other primitive types, etc. 

`{qty:int:max(1000)}?` Can combine things.
`{country=en_UK:length(5)}`


Can define contraints in code if want to.