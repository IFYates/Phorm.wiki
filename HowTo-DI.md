Examples of using Ph/orm with DI in various popular frameworks.

# Microsoft.Extensions.DependencyInjection
```CSharp
// Setup
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

using IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((_, services) =>
        services.AddSingleton<IPhormSession>(new SqlPhormSession(sqlConnectionString))
        services.AddTransient<IPhormSession, SqlPhormSession>()
    ).Build();

// Uses
IPhormSession session1 = host.Services.ServiceProvider.GetRequiredService<IPhormSession>();
IPhormSession session2 = session1.SetConnectionName("context");
```