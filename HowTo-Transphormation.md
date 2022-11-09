**Contents**
- [JSON](#json)
- [Enums](#enums)
- [Custom transformations](#custom-transformations)
- [Encryption](#encryption)

---

Pho/rm supports extension decoration for transforming data to/from the datasource.

By default, [JSON](#json) and [enum](#enums) transformations are included.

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

The JSON serialiser settings can be changed by setting the `IFY.Phorm.GlobalSettings.NewtonsoftJsonSerializerSettings` property.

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

# Custom transformations
To define your own input/output transformers, you must define a new "transphorm" attribute.

In this example, we'll simply force text sent to storage to be in uppercase but always used as lowercase:
```CSharp
public class CaseTransformer : AbstractTransphormAttribute
{
    // Uppercase in storage, but we want lowercase in the business layer
    public override object? FromDatasource(Type type, object? data, object? context)
    {
        if (type != typeof(string))
        {
            return null; // Invalid value for this transformation
        }

        return data?.ToString().ToLower();
    }

    // Lowercase in the business layer, but we want to store uppercase
    public override object? ToDatasource(object? data, object? context)
    {
        return data?.ToString().ToUpper();
    }
}
```

This can then be used on any contract member:
```CSharp
class MyEntity
{
    [CaseTransformer] public string Text { get; set; } // Lowercase from storage
}

interface IMyEntityContract : IPhormContract
{
    [CaseTransformer] string Text { get; } // Uppercase to storage
}
```

# Encryption
Pho/rm supports application-level encryption of data in either direction to the datasource using `SecureValueAttribute`:
```CSharp
record RecordDTO (
    long Id,
    [property: SecureValue("DataClassification", nameof(Id))] string Data // Decrypt on receipt
);
interface IRecord_UpdateData
{
    long Id { get; }
    [SecureValue("DataClassification", nameof(Id))] string Data { get; } // Encrypt on send
}
```

These properties will be processed using the relevant `IEncryptor` instance, based on the registered provider's handling of the `DataClassification` value:
```CSharp
class MyEncryptionProvider : IEncryptionProvider
{
    public IEncryptor GetInstance(string dataClassification) => new MyEncryptor();
}

class MyEncryptor : IEncryptor
{
    public byte[] Authenticator { get; set; }
    public byte[] InitialVector { get; }

    public byte[] Decrypt(byte[] data)
    {
        // TODO: decrypt data using this state
    }

    public byte[] Encrypt(byte[] value)
    {
        // TODO: encrypt value using this state
    }
}

// Registered at startup
IFY.Phorm.GlobalSettings.EncryptionProvider = new MyEncryptionProvider();
```

Currently, the encryption framework supports properties with type `byte`, `byte[]`, `char`, `DateTime`, `decimal`, `double`, `float`, `Guid`, `int`, `long`, `short`, or `string`. Any other property type will throw an `InvalidCastException`.