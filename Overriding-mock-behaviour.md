# Overriding Mocks

So far, we have implemented a mock service that will be deployed for anyone using ADDS Mock 2.0. What if we wanted to override parts of that mock functionality for some purpose, or supply some extra endpoints that aren't generally available. ADDS Mock will allow us to override any of the endpoints or files that are already defined.

ADDS Mock is delivered by Git submodule. While it feels, to all intents and purposes, like a part of your project, it lives in its own Git repository. When it comes to adding overrides and customisations, we want those to live in your own repository, not the ADDS Mock one!

## Project setup

In your own repository, create a new `ASP.NET Core Web API` project. We will call it `UKHO.ADDS.Mocks.SampleService`. 

> [!IMPORTANT]
> You'll notice that there is already a project of this name in the ADDS Mock repo! We've put that there simply as a reference - you should create your own, in your own Git repo.

Now that we have a new mock project, we need to set it up for ADDS Mock.
* Add a Project Reference to `UKHO.ADDS.Mocks`
* Delete any ".http" files and other things we don't need, including the default `WeatherForecast.cs`!
* Open Program.cs, and replace its content with the following:

```csharp
internal class Program
{
    public static async Task Main(string[] args)
    {
        MockServices.AddServices();
        ServiceRegistry.AddDefinitionState("sample", "get-jpeg");

        await MockServer.RunAsync(args);
    }
}
```

That's all there is to it. You can see that we have defined an extra state too - ```get-jpeg```. We could, of course, also add an extra mock service in here that is private to our repo.

If you're using Aspire, change the project reference in the Aspire orchestrator project to reference your new mock project, and start it up. You'll see that it runs as before.

## Overriding files

You can now override any files provided by the core ADDS Mock implementation, add your own new ones, or both.

* Create a folder in the project root called `Override`, and a subfolder called `Files` (be careful with the case!)
* Now create a subfolder in `Files` called `sample` (again, be careful with the case!). This matches the `sample` folder defined in the ADDS Mock core project.

You can now copy any additional files you like in here, and you will be able to access them using the `GetFiles()` method as before. In addition, if you want to override any of the existing files with new content, just give them the same name as in the core project. In our case, we'll override the `readme.txt` file we created earlier by dropping in a new file with the same name.

## Overriding endpoints

Overriding endpoints works in exactly the same way.
* Create a subfolder in `Override` called `Mocks`
* Create a subfolder in `Mocks` called `sample`

You can now override any endpoint in the ADDS Mock core implementation by providing a class with **exactly** the same name. **The namespace is irrelevant.**


```csharp
public class GetFilesEndpoint : ServiceEndpointMock
{
    public override void RegisterSingleEndpoint(IEndpointMock endpoint)
    {
        endpoint.MapGet("/files", (HttpRequest request) =>
        {
            var state = GetState(request);

            switch (state)
            {
                case WellKnownState.Default:
                    // ADDS Mock will have the 'default' state unless we have told it otherwise
                    return Results.Ok("This is a result, just needed this text with the 200 response");

                case "get-file":

                    var pathResult = endpoint.GetFile("readme.txt");

                    if (pathResult.IsSuccess(out var file))
                    {
                        return Results.File(file.Path, contentType: MimeType.Text.Plain);
                    }

                    return Results.NotFound("Could not find the path in the /files GET method");

                case "get-jpeg":

                    var jpegPathResult = endpoint.GetFile("messier-78.jpg");

                    if (jpegPathResult.IsSuccess(out var jpegFile))
                    {
                        return Results.File(jpegFile.Path, contentType: MimeType.Image.Jpeg);
                    }

                    return Results.NotFound("Could not find the JPEG path in the /files GET method");


                default:
                    // Just send default responses
                    return DefaultStateHandler.HandleDefaultState(state);
            }
        })
        .WithEndpointMetadata(endpoint, d =>
        {
            d.Bold("Gets a file, with some extra states")
                .AppendNewLine()
                .Italic("Just a demo method, nothing too exciting")
                .AppendNewLine()
                .Append("This is a description")
                .AppendNewLine()
                .Append("Please go [here](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/overview?view=aspnetcore-9.0) if you want to know more about minimal APIs")
                .AppendNewLine()
                .Append("This is a list of things:")
                .Append("- Thing 1")
                .Append("- Thing 2")
                .Append("- Thing 3");
        });
    }
}
```

If you now run your project and go to the Scalar UI, you'll be able to see your changes. The screenshot below shows how the demo implementation contained in the ADDS Mock repo looks. You can see that the parts of the mock that have been overriden are clearly labelled as such.

![](Assets/scalar-overrides.png)

