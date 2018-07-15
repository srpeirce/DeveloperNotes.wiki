# Model Binding

Taking the raw HTTP request and turning it into a C# object (POCO).

![MVC](Mvc.png)

Model binding extracts the values from an HTTP request and creates an object.

Default binding by checking:
- The body of a form POST
- Route values from URL segments
- Query string values


## Custom Modelbinders

It's rare to need one, but it is possible.

## Binding Source

Can choose where different arguments are bound from.

e.g. 
```
public void Post([FromHeader] string id, [FromBody] Details) 
{
}
```

> Update: Latest version (2.1) allows adding `[ApiController]` to controller and will automaticallt.
 https://blogs.msdn.microsoft.com/webdev/2018/02/27/asp-net-core-2-1-web-apis/
"[FromBody] for complex types, [FromRoute] when possible, otherwise [FromQuery]ly infer smarter defaults."

Model binding Attributes:
- [FromHeader]
- [FromQuery]
- [FromRoute]
- [FromForm]
- [FromBody]
- [FromServices] - Get value from dependency injection
- [BindRequired] - If parameter not provided or empty then give a validation error
- [ModelBinder] - Super powerful, but rare will need it. Allow you to override or exactly specify where to bind from.