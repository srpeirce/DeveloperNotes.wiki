# Dotnet CLI — New Solution with WebAPI and XUnit

This is a note/cheatsheet to my future self (and anybody who stumbles across this) on how to create a solution in dotnet core, and reference projects correctly.

This is the complete set of commands to
  - Create a solution
  - Create a web api project
  - Create an xunit test project, and add reference to the web api project
  - Update the solution with references to all projects
  - Run the tests

> Example using bash shell on windows 10


Create a solution:
```
Srpei@DESKTOP-N2B8ALM MINGW64 /c/code/Learning
$ dotnet new sln -o MyProject
```
```
The template "Solution File" was created successfully.
```

Navigate to solution directory:
```
Srpei@DESKTOP-N2B8ALM MINGW64 /c/code/Learning
$ cd MyProject/
```

Create webapi project:

```
Srpei@DESKTOP-N2B8ALM MINGW64 /c/code/Learning/MyProject
$ dotnet new webapi -o src/MyProject.Api
```

```
The template "ASP.NET Core Web API" was created successfully.
This template contains technologies from parties other than Microsoft, see https://aka.ms/template-3pn for details.

Processing post-creation actions...
Running 'dotnet restore' on MyProject.Api\MyProject.Api.csproj...
  Restoring packages for C:\code\Learning\MyProject\src\MyProject.Api\MyProject.Api.csproj...
  Restore completed in 78.6 ms for C:\code\Learning\MyProject\src\MyProject.Api\MyProject.Api.csproj.
  Generating MSBuild file C:\code\Learning\MyProject\src\MyProject.Api\obj\MyProject.Api.csproj.nuget.g.props.
  Generating MSBuild file C:\code\Learning\MyProject\src\MyProject.Api\obj\MyProject.Api.csproj.nuget.g.targets.
  Restore completed in 2.16 sec for C:\code\Learning\MyProject\src\MyProject.Api\MyProject.Api.csproj.

Restore succeeded.
```

Create a test project:
```
Srpei@DESKTOP-N2B8ALM MINGW64 /c/code/Learning/MyProject
$ dotnet new xunit -o test/MyProject.Api.Tests
```

```
The template "xUnit Test Project" was created successfully.

Processing post-creation actions...
Running 'dotnet restore' on MyProject.Api.Tests\MyProject.Api.Tests.csproj...
  Restoring packages for C:\code\Learning\MyProject\test\MyProject.Api.Tests\MyProject.Api.Tests.csproj...
  Restore completed in 73.84 ms for C:\code\Learning\MyProject\test\MyProject.Api.Tests\MyProject.Api.Tests.csproj.
  Generating MSBuild file C:\code\Learning\MyProject\test\MyProject.Api.Tests\obj\MyProject.Api.Tests.csproj.nuget.g.props.
  Generating MSBuild file C:\code\Learning\MyProject\test\MyProject.Api.Tests\obj\MyProject.Api.Tests.csproj.nuget.g.targets.
  Restore completed in 1.18 sec for C:\code\Learning\MyProject\test\MyProject.Api.Tests\MyProject.Api.Tests.csproj.

Restore succeeded.
```

Add reference from MyProject.Api.Tests to MyProject.Api:
```
Srpei@DESKTOP-N2B8ALM MINGW64 /c/code/Learning/MyProject
$ dotnet add 
```

```
test/MyProject.Api.Tests/MyProject.Api.Tests.csproj reference src/MyProject.Api/MyProject.Api.csproj

Reference `..\..\src\MyProject.Api\MyProject.Api.csproj` added to the project.
```

Add project references to the solution
```
Srpei@DESKTOP-N2B8ALM MINGW64 /c/code/Learning/MyProject
$ dotnet sln add **/*/*.csproj
```

```
Project `src\MyProject.Api\MyProject.Api.csproj` added to the solution.
Project `test\MyProject.Api.Tests\MyProject.Api.Tests.csproj` added to the solution.
```

Run tests:
```
Srpei@DESKTOP-N2B8ALM MINGW64 /c/code/Learning/MyProject
$ dotnet test test/**
```

```
Build started, please wait...
Build completed.

Test run for C:\code\Learning\MyProject\test\MyProject.Api.Tests\bin\Debug\netcoreapp2.0\MyProject.Api.Tests.dll(.NETCoreApp,Version=v2.0)
Microsoft (R) Test Execution Command Line Tool Version 15.7.0
Copyright (c) Microsoft Corporation.  All rights reserved.

Starting test execution, please wait...

Total tests: 1. Passed: 1. Failed: 0. Skipped: 0.
Test Run Successful.
Test execution time: 2.2124 Seconds

```