# Routing

There are 2 types of routing

 - Conventional Routing - Configured in Startup.cs. This is most appropriate for an MVC application.
 - Attribute Routing. This is routing on the Controllers directly with attributes. This is most appropriate for Web API to allow fine grained control.


 Example pattern:
`api/{controller}/{action=Get}/{id?}`

- Literal `api`
- Routing parameter `{controller}`
- Default routing parameter `{action=Get}`
- Optional routing parameter `{id?}`