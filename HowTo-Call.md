Action contracts (no expected resultset) are invoked with the `Call` and `CallAsync` methods.

All examples below use the `Call` syntax but are equally valid for `CallAsync`.

# Contracts
There are two ways to invoke an action contract:
1. Ad hoc
1. Interface

## Ad hoc
This is not the preferred Pho/rm way, but it's possible to invoke an action contract by name without creting any additional code objects.

```CSharp
int result = session.Call("MyContract");
// SQL: EXEC [dbo].[usp_MyContract]
```

## Interface
The preferred way to invoke an action contract is through a well-defined contract interface:
```CSharp
interface IMyContract : IPhormContract
{
    // No parameters
}
```

The result is essentially the same:
```CSharp
int result = session.Call<IMyContract>();
// SQL: EXEC [dbo].[usp_MyContract]
```

# Parameters
There are two ways to pass parameters to action and data contracts:
1. Anonymous
1. Entity

The below assumes an action contract like:
```SQL
CREATE PROCEDURE [dbo].[MyContract] (
    @Arg1 INT,
    @Arg2 VARCHAR(50) = NULL -- Optional
) AS
    SET NOCOUNT ON

    -- TODO: logic

RETURN 1
```

Using contract interface:
```CSharp
interface IMyContract : IPhormContract
{
    int Arg1 { get; }
    string? Arg2 { get; }
}
```

## Anonymous
Any object that completes the interface, including an anonymous one:
```CSharp
int result = session.Call<IMyContract>(new { Arg1 = 99 });
// SQL: EXEC [dbo].[usp_MyContract] @Arg1 = 99
```

## Entity
A concrete implementation of the interface:
```CSharp
class MyContractImpl : IMyContract
{
    public int Arg1 { get; set; }
    public string? Arg2 { get; set; }
}

int result = session.Call<IMyContract>(new MyContractImpl { Arg1 = 99 });
// SQL: EXEC [dbo].[usp_MyContract] @Arg1 = 99
```

This could be the main entity DTO or a class specifically for use as a contract argument.

## Addendum 
For data contracts, this is the same style but using the `From<?>(...).Get` format.

The main factor for deciding which to use (apart from personal preference) will likely be any [output or result](#output) information.

Note that omitting a required parameter or sending the wrong datatype will cause an exception to be thrown.

Combining both of the above sections, a truly ad hoc action contract call could look like:
```CSharp
int result = session.Call("MyContract", new { Arg1 = 99 });
// SQL: EXEC [dbo].[usp_MyContract] @Arg1 = 99
```

# Customisation

renaming
member attributes - EmitDefaultValue, IsRequired
calculated members

# Output
output
result