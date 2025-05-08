# States

Now that we have created a simple service mock, it is time to look at the support for mock state that is baked into ADDS Mock 2.0.

When writing functional tests, we often rely on mock services to simulate external APIs. They help isolate behaviour, test edge cases, and ensure that we're not relying on real infrastructure. But as tests grow more complex, we encounter an essential challenge: the need to manage state.

Being able to programmatically control what a mock service returns, based on test setup, is critical for building clear, expressive, and reliable tests. Lets explore why state management in mocks matters, and why configuration-first tools like WireMock make this extremely difficult, if not impossible.

## What Do We Mean by Mock State?

Mock state is the ability for a mock server to change its behavior dynamically — not just based on request content, but based on external test setup. For example:

* Simulating data that should exist in one test and not exist in another
* Returning a failure on the third request to simulate retries
* Switching a payment service from "accepted" to "declined"

This allows tests to express intent like:

```csharp
// Setup
mock.SetState("product-exists-return-200");

// Exercise
// We don't care about the id here, we want the mock to always return 200 OK
var result = client.Get("/products/123");

// Assert
Assert.Equal(200, result.StatusCode);
```

## Why This Matters for Test Clarity

When your test can explicitly set the state of the world, it becomes self-documenting:

* You know what the test is doing ("item-created")
* You know why it’s doing it 
* You can reuse the same mock server across many projects

Without state, you often end up:

* Duplicating mock mappings
* Parsing response files in setup code
* Introducing brittle assumptions about data

## Why Configuration-First Tools Like WireMock Struggle With This
WireMock.Net, and similar tools, are designed around static mappings:
* Match request
* Return response

To simulate state, you must:
* Define multiple response mappings for every scenario
* Add additional matchers (headers, bodies, etc.) to select the right mapping
* Activate/deactivate mappings at runtime (which is clunky)

In other words, you simulate state by rewriting configuration. This results in:
* Fragile tests (order of mapping updates matters)
* Performance issues 
* Inflexible logic 

And you can't share state between requests — a major problem for anything more complex than a 200 OK!

## It Gets Worse in Parallel Tests

Imagine running two tests at the same time:

* Test A sets the mock to "product-created"
* Test B sets the mock to "product-not-found"

WireMock uses a single in-memory set of mappings. There’s no isolation, and no per-test context. You now need to:

* Use ports-per-test (slow, painful)
* Reboot the mock server per test (slow, brittle, impractical)
* Or avoid parallelism entirely 

> ADDS Mock provides state on a per-test, per-request basis. We do this by injecting an HTTP header (```x-addsmockstate```) into each request. This can either be done manually in each test, or there is a ```IHttpClientFactory``` implementation in the ```UKHO.ADDS.Mocks.Client``` assembly that is designed to be used in tests to create ```HttpClient``` instances and provide this functionality for you.

## Default states

ADDS Mock provides a set of common states for you, without needing to define your own. They are:

| State Name            | Description    |
|-----------------------|----------------|
| `default`             | Returns 200 OK |
| `badrequest`          | Returns 400    |
| `unauthorized`        | Returns 401    |
| `forbidden`           | Returns 403    |
| `notfound`            | Returns 404    |
| `notmodified`         | Returns 304    |
| `conflict`            | Returns 409    |
| `internalservererror` | Returns 500    |

To use these default states, change our endpoint method as follows:

```csharp
public class GetFilesEndpoint : ServiceEndpointMock
{
    public override void RegisterSingleEndpoint(IEndpointMock endpoint)
    {
        endpoint.MapGet("/files", () =>
            {
                return DefaultStateHandler.HandleDefaultState();
            })
            .WithEndpointMetadata(endpoint, d =>
            {
                d.Bold("Gets a file")
                    .AppendNewLine()
                    .Italic("Just a demo method, nothing too exciting");
            });
    }
}
```

Now, if we set the request state to any of these values, the mock will return the appropriate error code. Note that if you need to customise this behaviour (maybe by returning a response body), you can handle the state manually in the mock code. We'll see how this works in a minute. For now, run the Aspire project and go to the Scalar UI. Find the `/files` endpoint, and click the 'Test Request' button.

![](Assets/scalar-set-state-in-test.png)

Here we are setting the state to `badrequest`, and so the mock will return a `400 BAD REQUEST` response.

These default states, and the `DefaultStateHandler` are just provided as a convenience for those cases where you don't want to write any code to handle these very common scenarios. You are free to write your own in whichever way works best.

When we first registered our service, we registered it with a state called `get-file`. Let's implement that.

```csharp
public override void RegisterSingleEndpoint(IEndpointMock endpoint)
{
    endpoint.MapGet("/files", (HttpRequest request) =>
        {
            var state = GetState(request);

            switch (state)
            {
                case "get-file":

                    var pathResult = endpoint.GetFile("readme.txt");

                    if (pathResult.IsSuccess(out var file))
                    {
                        return Results.File(file.Path, contentType: MimeType.Text.Plain);
                    }

                    return Results.NotFound("Could not find the path in the /files GET method");

                default:
                    // Just send default responses
                    return DefaultStateHandler.HandleDefaultState(state);
            }
        })
        .WithEndpointMetadata(endpoint, d =>
        {
            d.Bold("Gets a file")
                .AppendNewLine()
                .Italic("Just a demo method, nothing too exciting");
        });
}
```

You can see here how to manually handle a state, leaving common scenarios to the default handler if you wish. Note:

* We have injected the HttpRequest instance into the method. Remember, this is just Minimal API, and injection/supplying model parameters works in exactly the same way for us. **Anything you can do there with Minimal API will work here**.
* We have called the `GetFile()` method to get the path to the `readme.txt` file we added earlier. If, for some reason, we cannot find that file, we return a `404 NOT FOUND`. This would (should!) cause a test failure, and its cause is easily identified and fixed.

## Support in test writing
The `UKHO.ADDS.Mocks.Client` assembly provides a very simple implementation of a `IHttpClientFactory` to assist you in writing functional tests against the mocks. You can use it as follows (or inject it, or however suits your scenario best). Obviously, real life tests will be a little more complex, but the guiding principle is the same.

```csharp
public class StateExamples
{
    public const string MockUri = "https://localhost:1234/sample/files";

    private readonly MockHttpClientFactory _factory;

    public StateExamples()
    {
        _factory = new MockHttpClientFactory();
    }

    [Fact]
    public async Task SetMockToDefaultState()
    {
        var client = _factory.CreateClient();
        var request = new HttpRequestMessage(HttpMethod.Get, MockUri);

        // No need to set anything, the mock is in the default state 

        var response = await client.SendAsync(request);

        Assert.True(response.StatusCode == HttpStatusCode.OK);
    }

    [Fact]
    public async Task SetMockToUnauthorisedState()
    {
        var client = _factory.CreateClient();
        var request = new HttpRequestMessage(HttpMethod.Get, MockUri);

        // Set the mock state for this call only
        _factory.SetState(WellKnownState.Unauthorized);

        var response = await client.SendAsync(request);

        _factory.ResetState();

        Assert.True(response.StatusCode == HttpStatusCode.Unauthorized);
    }

    [Fact]
    public async Task SetMockToCustomState()
    {
        var client = _factory.CreateClient();
        var request = new HttpRequestMessage(HttpMethod.Get, MockUri);

        // Set the mock state for this call only
        _factory.SetState("get-file");

        var response = await client.SendAsync(request);

        _factory.ResetState();

        Assert.True(response.StatusCode == HttpStatusCode.Unauthorized);
    }
    ```


## Support in development

The ADDS Mock UI allows you to override the default state for use during development, or software demonstration. You can do this by setting the state using the dropdown available for each mock service on the Services page. Select a state, and click the 'Set State' button. The mock will now return this state by default (note: tests can still override the state on a per-request basis while this is set). To return the mock to its default behaviour, click the reset button.

![](Assets/scalar-set-dev-state.png)

