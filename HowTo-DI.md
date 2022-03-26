Examples of using Ph/orm with DI in various popular frameworks.

# Microsoft.Extensions.DependencyInjection
```CSharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using ConsoleDI.Example;

using IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((_, services) =>
        services.AddSingleton<IPhormDbConnectionProvider>(new SqlConnectionProvider(sqlConnectionString))
        services.AddTransient<IPhormSession, SqlPhormSession>()
    ).Build();

IPhormSession session = host.Services.ServiceProvider.GetRequiredService<IPhormSession>();
```