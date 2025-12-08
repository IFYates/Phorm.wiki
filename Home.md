Read the [project ethos](ethos) to understand what makes Pho/rm different to other O/RMs.

Then check out the [getting started guide](getting-started).

Providers supported:
* SQL Server
* SQLite

# Feature list
* [Contract and entity modeling](howto-contracts)
* [Retrieving entities](howto-get)
* [Sending data](howto-call)
* [Matching additional resultsets](howto-get#resultsets)
* [Transforming data](howto-transphormation)
* [Encrypting/decrypting data](howto-transphormation#encryption)
* [Handling contract output and returns](howto-call#output)
* [Entity polymorphism](howto-get#genspec)
* [Connection contexts](howto-connectivity#context)
* [Using transactions](howto-connectivity#transactions)
* [Log and error events](howto-events)
* [Support for use in DI](howto-di)

# Database support
Provider|Library|Feature support
-|-|-
Microsoft SQL Server|IFY.Phorm.SqlClient (native)|All

Interested in seeing another system supported or listed? [Raise an issue](https://github.com/IFYates/Phorm/issues) or submit your implementation / repository.

Libraries marked "native" are included in the official Pho/rm repository.

# Framework support
| Version | Build framework | Test framework | Notable feature differences
| - | - | - | -
| **Pho/rm v1.x** | .NET Standard 2.1, .NET 6.0 | .NET Core 3.1, .NET 6.0, .NET 7.0 | None
| **Pho/rm v2.x** | .NET Standard 2.1, .NET 8.0 | .NET 8.0 | None

# Provider notes

## SQLite
Due to it's "lite" nature, SQLite does not support procedures.  
This makes it a strange fit for Pho/rm's philosophy, but the table and view features are still available.