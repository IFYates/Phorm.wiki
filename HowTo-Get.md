**Contents**
- [One or Many](#one-or-many)
- [Entity DTOs](#entity-dtos)
  - [Member attributes](#member-attributes)
- [Retrieve from table / view](#retrieve-from-table--view)
- [Retrieve from contract](#retrieve-from-contract)
  - [Output and return](#output-and-return)
- [Resultsets](#resultsets)
- [GenSpec](#genspec)
- [Additional information](#additional-information)

---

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

# Retrieve from table / view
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
class Data
{
    public long Id { get; set; }
    public string Key { get; set; }
    public string Value { get; set; }
}
```

Usage of this DTO as a contract would then work as:
```CSharp
Data[] allData = session
    .Get<Data[]>()!; // Get all objects from table
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[Data]

Data[] someData = session
    .Get<Data[]>(new { Id = 1 })!; // Get all records matching the filter
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[Data] WHERE [Id] = 1
```

To do the same via a view, the DTO must be decorated:
```CSharp
[PhormContract(Target = DbObjectType.View)]
class Data
{ } // Properties to take from the datasource
```

This will automatically apply the `ViewPrefix` to the object invoked:
```CSharp
Data[] allData = session.Get<Data[]>()!;
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[vw_Data]
```

If the DTO has multiple sources, the same can be achieved via a separate contract:
```CSharp
class Data : IDataView
{ } // Properties to take from the datasource

[PhormContract(Name = "Data", Target = DbObjectType.View)]
interface IDataView : IPhormContract
{
    // Arguments we can filter by
    long Id { set; }
    string Key { set; }
    string Value { set; }
}

Data[] someData = session.From<IDataView>()
    .Get<Data[]>()!;
// SQL: SELECT [Id], [Key], [Value] FROM [dbo].[vw_Data]
```

# Retrieve from contract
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
class Data : IGetAllDataItems
{
    // Renaming contract result fields to cover change of entity DTO
    [DataMember(Name = "DataId")]    public long Id { get; set; }
    [DataMember(Name = "DataKey")]   public string Key { get; set; }
    [DataMember(Name = "DataValue")] public string Value { get; set; }
}
interface IGetAllDataItems : IPhormContract
{
    // No parameters
}

Data[] allData = session.From<IGetAllDataItems>().Get<Data[]>()!;
// SQL: EXEC [dbo].[usp_GetAllDataItems]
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
class Data : IGetDataItems
{
    public long Id { get; set; }
    public string Key { get; set; }
    public string Value { get; set; }
}
interface IGetDataItems : IPhormContract
{
    string Key { get; } // Value being sent as parameter
}

Data[] someData = session.From<IGetDataItems>(new { Key = "Key%" })
    .Get<Data[]>()!;
// SQL: EXEC [dbo].[usp_GetDataItems] @Key = 'Key%'
```

The `From` argument accepts the same options    as for [action contracts](howto-call).

## Output and return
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
record Parent(long Id, string Name)
{
    // Match the first additional resultset using the ChildrenSelector property
    [Resultset(0, nameof(ChildrenSelector))]
    public Child[] Children { get; set; } = Array.Empty<Child>();
    public static IRecordMatcher ChildrenSelector { get; }
        = new RecordMatcher<Parent, Child>((p, c) => c.ParentId == p.Id); // Match children by parent id
}

record Child(long Id, long ParentId, string Name);
```

Retrieving this data would follow the normal pattern:
```CSharp
interface IGetParentsAndChildren : IPhormContract
{
}

Parent[] allItems = session.From<IGetParentsAndChildren>().Get<Parent[]>()!;
// SQL: EXEC [dbo].[usp_GetParentsAndChildren]
```

Note that each record can only be matched to one parent entity. It is expected that the matching logic accurately represents a one-to-many relationship.
Also, no error or event will occur if a resultset is defined in the entity but missing from the retrieve.

# GenSpec
Pho/rm supports the "Generalised-Specialised" pattern, providing some polymorphism ability with entities and resultsets.

**Note:** Additional resultsets are not currently supported for GenSpec results.

While Pho/rm is only interested in the shape returned by the procedure, the easiest way to model a Gen-Spec structure is using one-to-one relationships between tables:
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

Returning a `UNION` of all rows provides the resultset structure needed:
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

Note that if there are multiple active DTOs with the same selector information, the first one mapped will be used.

The use of `Get` will then expect a `GenSpec<>` definition starting with the base generalised type and the list of expected specialised types:
```CSharp
var results = session.From("GetEveryone")
    .Get<GenSpec<PersonGen, Student, Faculty>>()!;
// SQL: EXEC [dbo].[usp_GetEveryone]

// Choosing which types to use
PersonGen[] people = results.All();
IEnumerable<Student> students = results.OfType<Student>();
IEnumerable<Faculty> faculty = results.OfType<Faculty>();
```

Note that `Get<GenSpec<...>>` can be safely assumed to never return `null` with the `!` decorator.

If the results contain a record that doesn't match any condition (e.g., a `TypeId` of `3` in the above example), these will be available as the base type if it is not `abstract`, otherwise they will be excluded.

# Additional information
logs
result