# Middleware pipeline

![Middleware](middleware.png)


## Configuring middleware

- Configured in Startup.cs (class is passed in Program.cs)
- `ConfigureServices()` to configure IOC.
- Pipeline is configured in `Configure()` 
  - Can add any services configured in `ConfigureServices()` as arguments.
  - Class doesn't implement an interface, use reflection. Makes it much more flexible for injecting classes.
  - All middleware configured with extension methods startnig with `Use` for discoverability.

## Features

ToDO: Used to disable middleware etc.

## Writing own middleware

Todo.