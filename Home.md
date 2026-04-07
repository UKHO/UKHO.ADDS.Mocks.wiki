# What is ADDS Mock?

Historically, each of the ADDS services has developed its own stubs or mock services, leading to a profusion of 'test' projects, each of which have to be separately managed, deployed and maintained.

ADDS Mock was created with the desire to provide a centralised set of mock services that can be quickly integrated with new or existing services. This helps save development time while improving test discoverability and overall quality.

It is focused solely on providing robust mock support for ADDS services.

This documentation guides you through the process of creating and using mock services with ADDS Mock.

Version 2.0 represents a shift from the earlier configuration-driven approach to a code-first model using .NET Minimal APIs. The reasoning behind this change is explained [here.](Why-we're-moving-to-Minimal-API-mocks)

ADDS Mock 2.0 is implemented using .NET Minimal APIs and is distributed as a NuGet package, making it simple to integrate and run mock services with minimal setup.

1. [Getting started](Getting-started)
2. [Mock states](Mock-states)
3. [Overriding mock behaviour](Overriding-mock-behaviour)

## How do I use it?

Consumers can integrate ADDS Mock by creating a new ASP.NET Core Web API project targeting .NET 9 or later and installing the ADDS Mock NuGet package.

Once the package is added, the mock services can be started by invoking MockServer from the application entry point.

<b>Example</b>

``` csharp
public static async Task Main(string[] args)
{
    await MockServer.RunAsync(args);
}
```

This call bootstraps the application and hosts all mocked services and their corresponding endpoints provided by the package.

## Running the Mock Service

The mock service can be used in multiple ways depending on your needs:

- <b>Run locally</b> for development and debugging
- <b>Deploy via a pipeline</b> to a shared or hosted environment for integration testing
  
## Benefits

This approach:

- Eliminates the need to maintain multiple independent mock implementations
- Provides a consistent testing experience across teams
- Enables faster development and more reliable integration testing