Pho/rm supports extension decoration for transforming data to/from the datasource.

By default, [JSON](#json) and [enum](#enums) transformations are included.

# Custom transformation
...

# JSON
Pho/rm currently uses [Newtonsoft JSON.NET](TODO) for JSON serialisation and deserialisation for properties marked with the `JsonValueAttribute`, due to the more flexible support for handling a given type.

This will be reviewed regularly until [System.Text.Json](TODO) is a viable alternative, or the concensus is to remove native JSON support.

Sending as an action parameter:
```CSharp
record MyData(string Value1, int Value2);

interface IMyActionContract : IPhormContract
{
    [JsonValue] MyData Data { get; }
}

var arg = new
{
    Data = new MyData("some text", 12345)
};
int result = session.Call<IMyActionContract>(arg);
// SQL: EXEC [dbo].[usp_MyActionContract] @Data = '{ "Value1": "some text", "Value2": 12345 }'
```

Receiving from a result:
```SQL
CREATE TABLE [dbo].[Entity] (
    [Data] NVARCHAR(MAX) NOT NULL
)

INSERT INTO [dbo].[Entity] ([Data])
    SELECT '{ "Value1": "some text", "Value2": 12345 }'
```
```CSharp

record Entity([property: JsonValue] MyData Data);

var result = session.Get<Entity>();
// SQL: SELECT [Data] FROM [dbo].[Entity]

// result.Data.Value1 == "some text"
// result.Data.Value2 == 12345
```

The JSON serialiser settings can be changed via `IFY.Phorm.TODO.`.

# Enums
Pho/rm will implicitly deal with enum value transformation without any help, but the `EnumValueAttribute` can be used to override default behaviour.

```CSharp
enum MyState
{
    State1 = 1,
    State2,
    [EnumMember("State3")]
    StateX
}

// Get will implicitly support receiving a numeric value (1, 2, 3) or string of "State1", "State2", or "State3" (but not "StateX")
record Record (long Id, MyState State);

// Call using this contract will send the string equivalent ("State1", "State2", "State3")
interface IRecord_UpdateState : IPhormContract
{
    long Id { get; }
    [EnumValue(SendAsString = true)] MyState State { get; }
}

// No attribute, will always send the numeric value
Record[] results = session.Get<Record[]>(new { State = MyState.State2 })!;
// SQL: SELECT [Id], [Sate] FROM [dbo].[Record] WHERE [State] = 2

// With attribute, can be told to send the string (using EnumMember overrides)
int result = session.Call<IRecord_UpdateState>(new { Id = 1, State = MyState.StateX });
// SQL: EXEC [dbo].[usp_Record_UpdateState] @Id = 1, @State = 'State3'
```