Entities are retrieved from the datasource using one of the `Get`/`GetAsync` calls.

All examples below use the `Get` syntax but are equally valid for `GetAsync`.

# One or Many
The call to `Get` will function based on whether a single entity is requested or an array of entities.

```CSharp
TResult? entity = session.Get<TResult>(); // null or single instance
```

If the `StrictResultSize` property is `true`, a datasource result containing multiple entities on a `Get` call will throw `InvalidOperationException`.

```CSharp
TResult[] entities = session.Get<TResult[]>()!; // Always an array; empty or filled
```

# Entity DTOs
Any [Plain Old CLR Object](https://stackoverflow.com/questions/250001/poco-definition#250006) can be used as an entity DTO, including `record`s.

```CSharp
public class BasicDTO
{
    public long Id { get; set; }
}

public record BasicDTO(long Id);
```

The `DataContractAttribute` or `PhormContractAttribute` can be used to customise the DTO behaviour:
```CSharp
[PhormContract(Namespace = "dbo", Name = "BasicDTO", Target = DbObjectType.Table)] // Explicit values
public record BasicDTO(long Id);
```

## Member attributes
Members can be skipped using `IgnoreDataMemberAttribute`:
```CSharp
public class Data
{
    public long Id { get; set; }
    [IgnoreDataMember]
    public string NotInSource { get; set; }
}
// SQL: SELECT [Id] FROM [dbo].[Data]
```

An incoming column can be renamed using `DataMemberAttribute`:
```CSharp
public class Data
{
    [DataMember(Name = "Id")] // The name in the datasource
    public long DataId { get; set; }
}
// SQL: SELECT [Id] FROM [dbo].[Data]
```

# Directly from table / view
While this is not the preferred Pho/rm style, it is possible to go directly to the storage structures when retrieving.

Assuming data structure of:
```SQL
CREATE TABLE [dbo].[Data] (
    [Id] BIGINT NOT NULL PRIMARY KEY,
    [Key] NVARCHAR(50) NOT NULL UNIQUE,
    [Value] NVARCHAR(256) NULL
)
```

A matching entity DTO would like:
```CSharp
public class Data : IPhormContract
{
    public long Id { get; set; }
    public string Key { get; set; }
    public string Value { get; set; }
}
```

It's important that the DTO implement `IPhormContract` to enable the `From<T>` syntax for filtering data.

Usage of this DTO as a contract would then work as:
```CSharp
Data[] allData = session
    .Get<Data[]>()!; // Get all objects from table
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[Data]

Data[] someData = session
    .From<Data>(new { Id = 1 }) // Filter data by equality
    .Get<Data[]>()!; // Get all matching records
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[Data] WHERE [Id] = 1
```

To do the same via a view, the DTO must be decorated:
```CSharp
[PhormContract(Target = DbObjectType.View)]
public class Data : IPhormContract
...
```

This will automatically apply the `ViewPrefix` to the object invoked:
```CSharp
Data[] allData = session.Get<Data[]>()!;
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[vw_Data]
```

If the DTO has multiple sources, the same can be achieved via a separate contract:
```CSharp
public class Data : IDataView, IPhormContract
...

[PhormContract(Name = "Data", Target = DbObjectType.View)]
public interface IDataView : IPhormContract
{
    long Id { set; }
    string Key { set; }
    string Value { set; }
}

Data[] someData = session.From<IDataView>().Get<Data[]>()!;
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[vw_Data]
```

# From contract
The style preferred by Pho/rm is to create a separation between the "physical" storage structure (the table) and the entity DTO using procedures.

```SQL
CREATE PROCEDURE [dbo].[usp_GetAllDataItems]
AS
    SET NOCOUNT ON

    SELECT [Id] AS [DataId], -- Aliasing to cover change of underlying structure
            [Key] AS [DataKey],
            [Value] AS [DataValue]
        FROM [dbo].[Data]

RETURN 1
```

```CSharp
public class Data : IGetAllDataItems
{
    // Renaming contract result fields to cover change of entity DTO
    [DataMember(Name = "DataId")]    public long Id { get; set; }
    [DataMember(Name = "DataKey")]   public string Key { get; set; }
    [DataMember(Name = "DataValue")] public string Value { get; set; }
}
public interface IGetAllDataItems : IPhormContract
{
}

Data[] allData = session.From<IGetAllDataItems>().Get<Data[]>()!;
```

We can also provide complicated filter logic using contract arguments:
```SQL
CREATE PROCEDURE [dbo].[usp_GetDataItems]
    @Key NVARCHAR(50) = NULL
AS
    SET NOCOUNT ON

    SELECT [Id], [Key], [Value]
        FROM [dbo].[Data]
        WHERE @Key IS NULL OR [Key] LIKE @Key

RETURN 1
```

```CSharp
public class Data : IGetDataItems
{
    public long Id { get; set; }
    public string Key { get; set; }
    public string Value { get; set; }
}
public interface IGetDataItems : IPhormContract
{
    string Key { get; } // Value being sent as parameter
}

Data[] someData = session.From<IGetAllDataItems>(new { Key = "Key%" })
    .Get<Data[]>()!;
```

The `From` argument accepts the same options as for [action contracts](howto-call).

## Output and return
The steps for [handling contract output and returns](howto-call#output) is the same as for action contracts.

# Resultsets
TODO