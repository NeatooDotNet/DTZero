# Factory Modes

Your domain assembly doesn't change between client, server and test projects: the same `Order` class is loaded everywhere. The mode tells DTZero what that assembly's factories do in the process that registers them.

## Runtime Modes

The mode is set when you register DTZero in DI:

| Mode | What a factory call does | Use for |
|------|--------------------------|---------|
| **Server** | Runs every operation here, and handles the `[Remote]` calls clients send | ASP.NET Core server |
| **Remote** | Serializes each operation that crosses (`[Remote]`, or authorized on the server) and sends it over HTTP; runs every other operation here | Client apps (Blazor WebAssembly, WPF, console) |
| **Logical** | Runs every operation here, `[Remote]` ones included, with nothing serialized | Tests, console tools, single-tier apps |

### Server

`AddDTZeroAspNetCore` registers the factories in Server mode, and `UseDTZero()` maps the endpoint Remote clients post to:

<!-- snippet: readme-server-setup -->
<a id='snippet-readme-server-setup'></a>
```cs
services.AddDTZeroAspNetCore(typeof(IOrder).Assembly);
```
<sup><a href='https://github.com/NeatooDotNet/DTZero/blob/main/src/Design/Design.Server/ServerServices.cs#L74-L76' title='Snippet source file'>snippet source</a> | <a href='#snippet-readme-server-setup' title='Start of snippet'>anchor</a></sup>
<!-- endSnippet -->

See [ASP.NET Core Integration](aspnetcore-integration.md) for the endpoint and its middleware.

### Remote

The client registers the factories in Remote mode, with a keyed `HttpClient` pointed at the server:

<!-- snippet: getting-started-client-program -->
<a id='snippet-getting-started-client-program'></a>
```cs
// The factory proxies: calls marked [Remote] go to the server
builder.Services.AddDTZero(DTZeroFactory.Remote, typeof(IOrder).Assembly);

// The HttpClient DTZero sends them with: the server that hosts this client
builder.Services.AddKeyedScoped(
    DTZeroServices.HttpClientKey,
    (sp, key) => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });
```
<sup><a href='https://github.com/NeatooDotNet/DTZero/blob/main/src/Design/Design.Client.Blazor/Program.cs#L65-L73' title='Snippet source file'>snippet source</a> | <a href='#snippet-getting-started-client-program' title='Start of snippet'>anchor</a></sup>
<!-- endSnippet -->

`[Remote]` marks the operations that cross. So does server-side authorization: an operation guarded by `[AspAuthorize]`, or by an authorization method marked `[Remote]`, goes to the server for the check (see [Authorization](authorization.md)). Every other operation runs on the client, such as a local `Create` or a `Can*` check whose rules are plain methods, so the `[Service]` parameters it takes must be registered in the client's container.

### Logical

Everything runs in one process: no HTTP, no serialization. The services a server would supply are registered in the same container:

<!-- snippet: modes-logical-config -->
<a id='snippet-modes-logical-config'></a>
```cs
// One process, no HTTP: every operation runs here, [Remote] ones included
services.AddDTZero(DTZeroFactory.Logical, typeof(IOrder).Assembly);

// So the services a server would supply to [Service] parameters are registered here too
services.AddSingleton<IOrderDbContext, InMemoryOrderDbContext>();
services.RegisterMatchingName(typeof(IOrder).Assembly);
```
<sup><a href='https://github.com/NeatooDotNet/DTZero/blob/main/src/Design/Design.Tests/FactoryTests/LogicalModeTests.cs#L28-L35' title='Snippet source file'>snippet source</a> | <a href='#snippet-modes-logical-config' title='Start of snippet'>anchor</a></sup>
<!-- endSnippet -->

For tests that do need the round trip, the client/server containers serialize each `[Remote]` call; see [ASP.NET Core Integration — Testing](aspnetcore-integration.md#testing).

## Typical Solution Structure

```
MySolution/
├── MySolution.Domain/    # Shared domain assembly — referenced by both server and client
├── MySolution.Server/    # Server runtime — AddDTZeroAspNetCore()
└── MySolution.Client/    # Remote runtime — AddDTZero(DTZeroFactory.Remote, ...)
```

## Debugging

To see where a call ran, log at `Information`:

- **The client's remote calls:** `[{CorrelationId}] Remote delegate call started: {DelegateType}`, under `DTZero.Internal.MakeRemoteDelegateRequest`.
- **The server's handling:** `[{CorrelationId}] Handling remote request for delegate {DelegateType}`, under `DTZero.Server`.
- **Each class factory operation, on the tier that runs it:** `[{CorrelationId}] Factory operation {Operation} started for {TypeName}`, under the generated factory's type name.

Design.Server's filters:

<!-- snippet: aspnetcore-logging -->
<a id='snippet-aspnetcore-logging'></a>
```cs
services.AddLogging(logging => logging
    .AddFilter("DTZero", LogLevel.Information)
    .AddFilter("Trace.DTZero", LogLevel.Warning)   // Trace: every request's (de)serialization
    .AddFilter("Design", LogLevel.Information));          // the generated class factories
```
<sup><a href='https://github.com/NeatooDotNet/DTZero/blob/main/src/Design/Design.Server/ServerServices.cs#L132-L137' title='Snippet source file'>snippet source</a> | <a href='#snippet-aspnetcore-logging' title='Start of snippet'>anchor</a></sup>
<!-- endSnippet -->

A call that logs a client remote call and then a server "Handling" entry crossed; an operation that logs only a factory entry on the client ran there.

## When Not to Use Logical

- **In a client that has a server.** Logical runs every operation in the process that calls it. A `[Remote]` operation would run in the client and fail on its first server-only service.
- **As the only test of something that crosses.** Logical serializes nothing. A type that must survive the round trip needs a test on the client/server containers.

## Next Steps

- [Getting Started](getting-started.md): configure modes in a new solution
- [Client-Server Architecture](client-server-architecture.md): how `[Remote]` controls the boundary
- [IL Trimming](trimming.md): remove server-only code from published client bundles
- [Serialization](serialization.md): Ordinal and Named formats
- [ASP.NET Core Integration](aspnetcore-integration.md): server configuration details
