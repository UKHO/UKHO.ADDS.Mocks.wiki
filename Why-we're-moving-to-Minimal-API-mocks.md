# Why We're Moving from WireMock.Net to Minimal API Mocks

For years, mocking HTTP services in .NET has typically meant reaching for tools like **WireMock.Net**. For quick, static responses, it has worked well for the initial version of ADDS Mock. As the ADDS services evolve, and our services become more stateful and dynamic, WireMock's limitations become increasingly difficult and fragile to work with.

Enter **Minimal APIs** — a modern, powerful feature of ASP.NET Core that lets us define API endpoints in just a few lines of C# code. But beyond building real APIs, Minimal APIs are surprisingly well-suited for building mock servers.

We'll break down why we're switching from WireMock.Net to Minimal API-based mocks for ADDS Mock 2.0.

---

## Minimal APIs Are a Game-Changer

| Feature / Capability                        | 🟢 Minimal API (Code-First)                            | 🔴 WireMock.Net (Config-First)                       |
|--------------------------------------------|--------------------------------------------------------|------------------------------------------------------|
| **Define endpoints**                        | C# method calls with full logic                        | JSON or fluent config — fragile, difficult to write, and not type-safe                |
| **Mock dynamic behavior**                   | Use `if`, DI, per-requested state, per-request logic        | Hard — relies on fragile matchers and static responses       |
| **Stateful testing**                        | Simple via baked-in state awareness                       | Complex — requires layered mappings. WireMock.net Scenarios are complex and ill-fitted to our needs                  |
| **Test integration**                        | Testable via unit/integration | Not testable in isolation     |
| **OpenAPI / Scalar support**                | Fully documented via code annotations                  | Minimal — manual configuration only, which is hugely time-consuming                         |
| **Real response types**                     | Return real DTOs, streams, files                       | String/binary only — no type validation              |
| **Error handling & middleware**             | Full control using ASP.NET pipeline                    | Fixed logic — limited interceptibility               |
| **Intellisense & refactoring**              | Works natively in the IDE                               |  Strings — fragile and hard to trace               |
| **Code reuse & composition**                | Partial classes, shared snippets, inheritance          | None — all duplicated manually. Snippets are possible, but hard to manage                       |
| **Developer experience**                    | Modern, testable, flexible                             | Fragile, awkward, slow to evolve                     |

---

## **Code-First vs Config-Based Mock Services: Why Code Wins for Functional Testing**


# Code-First vs Config-Based Mock Services: Why Code Wins for Functional Testing

In functional testing, mock services are essential. They let us simulate real service interactions without relying on fragile external dependencies. But how we build those mocks makes a huge difference in test quality, maintainability, and developer experience.

Historically, tools like **WireMock.Net**, and other JSON-based stubbing frameworks have taken a **config-first** approach. But in modern applications, these tools can quickly show their limits.

Increasingly, teams are switching to a **code-first** approach using frameworks like ASP.NET Core Minimal APIs to build smart, testable, and highly maintainable mocks. 

---

## Code is Better than Config

In WireMock, you define your mocks using either JSON files or a fluent API that mirrors what the JSON does. That means duplicating logic, referencing string paths, and matching headers by hand. In contrast, Minimal APIs are code-first — you define the mock endpoint using real, testable, typed C# code.

```csharp
app.MapGet("/products", () =>
{
    return Results.Ok(new FakeProductList(...));
});
```

Mocks are now written in C#, with all of the familiarity, structure, capability and resilience that can offer.

---

## Dynamic behavior is natural in code

Need to:

- Return 404, without setting up agreements between the data you send and the mappings configured in the mock?  
- Simulate flakiness or state changes?  
- Switch behavior between test runs?  

In code: ✅ Just use `if` statements, or per-request state.  
In config: ❌ Layers of brittle matchers and mappings.

---

## Code is testable — config isn't

- ✅ Unit test individual mock endpoints  
- ✅ Reuse logic in integration tests  
- ✅ Validate input using model binding  
- ❌ Configs must be tested externally, slowly, and without coverage

---

## Great DX leads to great tests

In code:

- ✅ Intellisense, tooltips, compile-time checks  
- ✅ Debuggable, traceable, maintainable  
- ✅ Familiar .NET developer experience  

In config:

- ❌ Manual string editing  
- ❌ Easy to break, hard to evolve  

---

## Mocks can evolve with your app

- ✅ Share DTOs and validation  
- ✅ Adopt API versioning and tagging  
- ✅ Stay in sync with production features much more rapidly and effectively

---

## You get first-class documentation for free

ADDS Mock 2.0 uses Scalar to visualize your mock API — grouped by service, with real schemas.
