# Web API

There is no longer a distinction between MVC and Web API frameworks, they are 1 and the same.

Since 2.1 can add the `[ApiController]` attribute to API controllers - they will then follow standard API conventions. (e.g. Post() method will expect POST verb)

Also, they have added return type `IActionResult<T>` that helps/simplifies the `OpenAPI` (Swagger).