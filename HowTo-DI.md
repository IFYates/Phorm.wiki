Examples of using Ph/orm with DI in various popular frameworks.

# Microsoft.Extensions.DependencyInjection
```CSharp
// Setup
using IFY.Phorm;
using IFY.Phorm.SqlClient;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

using IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((_, services) =>
        services.AddSingleton<IPhormSession>(new SqlPhormSession(sqlConnectionString))
    ).Build();

// Uses
IPhormSession session1 = host.Services.ServiceProvider.GetRequiredService<IPhormSession>(); // Default session
IPhormSession session2 = session1.SetConnectionName("context"); // Session with context
```

# [SimpleInjector](https://github.com/simpleinjector/SimpleInjector)
```CSharp
using IFY.Phorm;
using IFY.Phorm.SqlClient;
using SimpleInjector;

Container container = new Container();
container.RegisterSingleton<IPhormSession>(new SqlPhormSession(sqlConnectionString));

// Uses
IPhormSession session1 = container.GetInstance<IPhormSession>(); // Default session
IPhormSession session2 = session1.SetConnectionName("context"); // Session with context
```