**Contents**
- [One or Many](#one-or-many)
- [Entity DTOs](#entity-dtos)
  - [Member attributes](#member-attributes)
- [Retrieve from contract](#retrieve-from-contract)
  - [Procedure arguments](#procedure-arguments)
  - [Direct filters](#direct-filters)
  - [Resultset filters](#resultset-filters)
- [Retrieve from table](#retrieve-from-table)
- [Output and return](#output-and-return)
- [Resultsets](#resultsets)
- [GenSpec](#genspec)
- [Additional information](#additional-information)
  - [Return value](#return-value)
  - [Logs](#logs)

---

Entities are retrieved from the datasource using one of the `Get`/`GetAsync` calls.

All examples below use the `GetAsync` syntax but are equally valid for `Get`.

# One or Many
The call to `GetAsync` will function based on whether a single entity is requested or an array of entities.

```CSharp
TResult? entity = await session.GetAsync<TResult>(); // null or single instance

// Always an enumerable list instance; empty or filled
TResult[] entities = await session.GetAsync<TResult[]>()!;
IEnumerable<TResult> entities = await session.GetAsync<IEnumerable<TResult>>()!;
ICollection<TResult> entities = await session.GetAsync<ICollection<TResult>>()!;
```

If the `StrictResultSize` property is `true`, a datasource result containing multiple entities on a `GetAsync<TResult>` call will throw `InvalidOperationException`.

> **Note:** When using `IEnumerable<TResult>` or `ICollection<TResult>`, property resolution happens latently, only as required. Using [subsequent resultsets](#resultsets) will always evaluate these immediately.

# Entity DTOs
Any [Plain Old CLR Object](https://stackoverflow.com/questions/250001/poco-definition#250006) can be used as an entity DTO, including `record`s.

```CSharp
class BasicDTO
{
    public long Id { get; set; }
}

record BasicDTO(long Id);
```

The `DataContractAttribute` or `PhormContractAttribute` can be used to customise the DTO behaviour:
```CSharp
[PhormContract(Namespace = "dbo", Name = "BasicDTO", Target = DbObjectType.Table)] // Explicit values
record BasicDTO(long Id);
```

## Member attributes
Members can be skipped using `IgnoreDataMemberAttribute`:
```CSharp
class Data
{
    public long Id { get; set; }
    [IgnoreDataMember]
    public string NotInSource { get; set; }
}
// SQL: SELECT [Id] FROM [dbo].[Data]
```

An incoming column can be renamed using `DataMemberAttribute`:
```CSharp
class Data
{
    [DataMember(Name = "Id")] // The name in the datasource
    public long DataId { get; set; }
}
// SQL: SELECT [Id] FROM [dbo].[Data]
```

# Retrieve from contract
The [recommended approach](ethos) to retrieve data using Pho/rm is through a separation between the "physical" storage structure (the table) and the entity DTO, using procedures or views (contracts).

Assuming data structure and matching database contracts of:
```SQL
CREATE TABLE [dbo].[Data] (
    [Id] BIGINT NOT NULL PRIMARY KEY,
    [Key] NVARCHAR(50) NOT NULL UNIQUE,
    [Value] NVARCHAR(256) NULL
)
```
```SQL
CREATE VIEW [dbo].[vw_Data] AS
    SELECT [Id] AS [DataId], -- Aliasing can cover change of underlying structure
            [Key],
            [Value]
        FROM [dbo].[Data]
```
```SQL
CREATE PROCEDURE [dbo].[usp_GetAllDataItems]
AS
    SET NOCOUNT ON

    SELECT [Id] AS [DataId], -- Aliasing can cover change of underlying structure
            [Key],
            [Value]
        FROM [dbo].[Data]

RETURN 1
```

The code contracts could look like:
```CSharp
class Data : IGetAllDataItems
{
    // Renaming contract result fields to cover change of entity DTO
    [DataMember(Name = "DataId")] public long Id { get; set; }
    [DataMember] public string Key { get; set; }
    [DataMember] public string? Value { get; set; }
}
interface IGetAllDataItems : IPhormContract
{
    // No parameters
}
```

Data can then be retrieved from either contract:
```CSharp
Data[] allData = await session
    .GetAsync<Data[]>()!; // Get all objects from view
// SQL: SELECT [DataId], [Key], [Value] FROM [dbo].[vw_Data]

Data[] allData = await session.From<IGetAllDataItems>()
    .GetAsync<Data[]>()!; // Get all objects from procedure
// SQL: EXEC [dbo].[usp_GetAllDataItems]
```
Note the application of [`ViewPrefix` and `ProcedurePrefix`](/HowTo-Contracts.md#prefix).

Given this contract is a pure "Get" (no side-effects), the [ReadOnly intent](/HowTo-Contracts.md#connection-intent) could also be applied.

## Procedure arguments
When using procedures, all of the ["call" contract](HowTo-Call) logic applies (output, return, etc.).

For example, we can provide complicated filters logic using contract arguments:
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

Including all possible arguments in the contract interface:
```CSharp
interface IGetDataItems : IPhormContract
{
    string Key { get; } // Value being sent as parameter
}
```

And specifying them on use:
```CSharp
Data[] someData = await session.From<IGetDataItems>(new { Key = "Key%" })
    .GetAsync<Data[]>()!;
// SQL: EXEC [dbo].[usp_GetDataItems] @Key = 'Key%'
```

The `From` argument accepts the same options as for [action contracts](howto-call).

## Direct filters
Basic filtering is possible on views and tables:
```CSharp
Data[] someData = await session
    .GetAsync<Data[]>(new { Id = 1 })!; // Get all records matching the filter
// SQL: SELECT [DataId], [Key], [Value] FROM [dbo].[vw_Data] WHERE [Id] = 1
```

## Resultset filters
Complex filtering is possible on any resultset:
```CSharp
IEnumerable<Data> someData = await session
    .From<Data[]>() // Read from table/view
    .Where<Data>(e => e.Id >= 1) // Get all entities matching filter
    .GetAllAsync();
```

Using this syntax, only the properties used in the predicate are resolved unless the predicate passes, allowing for efficiency saving with complex entities.

Note that, while [transformed and secure](HowTo-Transphormation) properties can be referenced, this may result in them trying to use properties that have not yet been resolved.

# Retrieve from table
While this is not the preferred Pho/rm style, it is possible to go directly to the table when retrieving.  
Though, this will strongly-couple the DTO structure to the table structure, making the interfaces more fragile to structural changes.

If this is for every use, the DTO will need to be decorated explicitly:
```CSharp
[PhormContract(Name = "Data", Target = DbObjectType.Table)]
class DataFromTable
{
    public long Id { get; set; }
    public string Key { get; set; }
    public string Value { get; set; }
}
```

Usage of this DTO as a contract would then work as:
```CSharp
DataFromTable[] allData = await session
    .GetAsync<DataFromTable[]>()!; // Get all objects from table
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[Data]
```

Basic filtering is also possible:
```CSharp
Data[] someData = await session
    .GetAsync<Data[]>(new { Id = 1 })!; // Get all records matching the filter
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[Data] WHERE [Id] = 1
```

If the DTO has multiple sources, separate contracts can be defined for controlling the source:
```CSharp
class SomeData : IAltDataStructure
{
    // Properties to take from the result
    public long Id { get; set; }
    public string Key { get; set; }
    public string Value { get; set; }
}

[PhormContract(Name = "Data", Target = DbObjectType.Table)]
interface IAltDataStructure : IPhormContract
{
    // Arguments we can filter by
    string Key { set; }
}

SomeData[] someData = await session.From<IAltDataStructure>()
    .GetAsync<SomeData[]>(/* optional filter */)!;
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[Data]
```

# Output and return
The steps for [handling contract output and returns](howto-call#output) is the same as for action contracts.

# Resultsets
Pho/rm supports combining child entities using "additional resultsets" and `RecordMatcher`s.

Given these data structures:
```SQL
CREATE TABLE [dbo].[Parent] (
    [Id] BIGINT NOT NULL PRIMARY KEY,
    [Name] NVARCHAR(50) NOT NULL
)

CREATE TABLE [dbo].[Child] (
    [Id] BIGINT NOT NULL PRIMARY KEY,
    [ParentId] BIGINT REFERENCES [dbo].[Parent] ([Id]),
    [Name] NVARCHAR(50) NOT NULL
)
```

We could have a data contract that returns both levels:
```SQL
CREATE PROCEDURE [dbo].[usp_GetParentsAndChildren]
AS
    SET NOCOUNT ON

    -- Primary resultset
    SELECT [Id], [Name] FROM [dbo].[Parent]

    -- Additional resultset 0
    SELECT [Id], [ParentId], [Name] FROM [dbo].[Child]

RETURN 1
```

The entities for this would look as such:
```CSharp
record Child(long Id, long ParentId, string Name);

record Parent(long Id, string Name)
{
    // Match the first additional resultset using the ChildrenSelector property
    [Resultset(0, nameof(ChildrenSelector))]
    public Child[] Children { get; set; } = Array.Empty<Child>();
    public static IRecordMatcher ChildrenSelector { get; }
        = new RecordMatcher<Parent, Child>((p, c) => c.ParentId == p.Id); // Match children by parent id
}
```

Retrieving this data from the procedure does not change:
```CSharp
interface IGetParentsAndChildren : IPhormContract
{
}

Parent[] allItems = await session.From<IGetParentsAndChildren>()
    .GetAsync<Parent[]>()!;
// SQL: EXEC [dbo].[usp_GetParentsAndChildren]
```

Each instance of `Parent` will now contain a `Children` value containing all instances of `Child` that passed the `ChildrenSelector` predicate.

Note that each record can only be matched to one parent entity. It is expected that the matching logic accurately represents a one-to-many relationship.
Also, no error or event will occur if a resultset is defined in the entity but missing from the retrieve, or vice versa.

If the result of the selector is expected to be a single entity, the target property does not need to be an array, but be aware that an exception will be thrown if multiple children are matched:
```cs
record Parent(long Id, string Name)
{
    // Match the first additional resultset using the ChildrenSelector property
    [Resultset(0, nameof(ChildSelector))]
    public Child? Child { get; set; }
    public static RecordMatcher<Parent, Child> ChildSelector { get; } = new((p, c) => c.ParentId == p.Id); // Match single child by parent id
}
```

Finally, if there is no need to filter the resultset, the selector property is not required. All instances of `Parent` will contain a copy of the full additional resultset.
```cs
record Parent(long Id, string Name)
{
    // Match all Child items in first additional resultset
    [Resultset(0)]
    public Child[] Children { get; set; } = Array.Empty<Child>();
}
```

# GenSpec
Pho/rm supports the "Generalised-Specialised" pattern, providing some polymorphism ability with entities and resultsets.

> **Note:** [Additional resultsets](#resultsets) are not currently supported for GenSpec results due to confusing syntax and structure.

While Pho/rm is only interested in the shape returned by the procedure, the easiest way to model a GenSpec structure is using one-to-one relationships between tables:
```SQL
-- The Generalised entity
CREATE TABLE [Person] (
    [Id] BIGINT NOT NULL PRIMARY KEY,
    [Name] NVARCHAR(100) NOT NULL
)

-- The Specialised entities
CREATE TABLE [Student] (
    [PersonId] BIGINT NOT NULL PRIMARY KEY REFERENCES [dbo].[Person] ([Id]),
    [EnrolledDate] DATETIME NOT NULL
)
CREATE TABLE [Faculty] (
    [PersonId] BIGINT NOT NULL PRIMARY KEY REFERENCES [dbo].[Person] ([Id]),
    [Department] INT NOT NULL
)
```

Returning a `UNION` of all rows with a distinguishing column provides the resultset structure needed:
```SQL
CREATE PROCEDURE [usp_GetEveryone]
AS
    SET NOCOUNT ON

    -- Students are type 1
    SELECT P.[Id], P.[Name], 1 [TypeId], S.[EnrolledDate], NULL [Department]
        FROM [Person] P
        JOIN [Student] S ON S.[PersonId] = P.[Id]
    UNION ALL
    -- Faculty are type 2
    SELECT P.[Id], P.[Name], 2 [TypeId], NULL [EnrolledDate], F.[Department]
        FROM [Person] P
        JOIN [Faculty] F ON F.[PersonId] = P.[Id]

RETURN 1
GO
```

The entity DTOs then need to represent the correct polymorphic structure:
```CSharp
// Gen
abstract record PersonGen (long Id, string Name, int TypeId);

// Specs
[PhormSpecOf(nameof(Person.TypeId), 1)] // TypeId 1 will be a Student
record Student(long Id, string Name, int TypeId, DateTime EnrolledDate) : Person(Id, Name, TypeId);
[PhormSpecOf(nameof(Person.TypeId), 2)] // TypeId 2 will be a Faculty
record Faculty(long Id, string Name, int TypeId, string Department) : Person(Id, Name, TypeId);
```

The `PhormSpecOfAttribute` declarations define which property and value to match when detecting the concrete class to use.

The use of `GetAsync` will then expect a `GenSpec<>` definition starting with the base generalised type and the list of expected specialised types:
```CSharp
var results = (await session.From("GetEveryone")
    .GetAsync<GenSpec<PersonGen, Student, Faculty>>())!;
// SQL: EXEC [dbo].[usp_GetEveryone]

// Choosing which types to use
PersonGen[] people = results.All();
IEnumerable<Student> students = results.OfType<Student>();
IEnumerable<Faculty> faculty = results.OfType<Faculty>();
```

Records are resolved to the first "SpecOf" selector they match based on the order supplied in the `GenSpec<>`.

> *Tip:*  `GetAsync<GenSpec<...>>` can be safely assumed to never return `null` with the `!` decorator.

If the results contain a record that doesn't match any condition (e.g., a `TypeId` of `3` in the above example), these will be available as the base type if it is not `abstract`, otherwise they will be excluded.

# Additional information
## Return value
Unlike ["call" contracts](HowTo-Call), the result of `GetAsync` is not the contract return value.  If it is needed, it must be accessed using the `ContractMember` syntax:

```CSharp
var arg = new
{
    Return = ContractMember.RetVal()
};

Data[] allData = await session.From<IGetAllDataItems>(arg)
    .GetAsync<Data[]>()!;
// SQL: EXEC [dbo].[usp_Action]
// arg.Return.Value will be the same value as "result"
```

> **Note:** Since the default will be `0` if omitted, the same as non-execution, it is recommended to use a standard non-`0` value for success (e.g., `1`) for actions that are not returning a meaningful result value, so that it can still be tested for success.

> *Tip:* Use negative results to return unique errors/validation failures per stored procedure.

## Logs
Procedures can also output useful [logs](HowTo-Events#Logs) to help track or diagnose behaviour.