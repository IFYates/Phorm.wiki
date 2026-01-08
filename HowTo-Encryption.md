Pho/rm supports application-level encryption of data in either direction to the datasource using `SecureValueAttribute`:
```CSharp
record RecordDTO(long Id)
{
    [SecureValue("DataClassification", nameof(Id))]
    public string Data { get; set; } // Decrypt on receipt
}
interface IRecord_UpdateData
{
    long Id { get; }
    [SecureValue("DataClassification", nameof(Id))] string Data { get; } // Encrypt on send
}
```

> **NOTE:** Secure attributes cannot be applied to `record` primary constructor parameters.  
> The transformed member must be implemented as an `init` or `set` property.

These properties will be processed using the relevant `IEncryptor` instance, based on the registered provider's handling of the `DataClassification` value:
```CSharp
class MyEncryptionProvider : IEncryptionProvider
{
    // Use `dataClassification` and inbound `data` values to select the
    // instance to use for decryption of the data received from the datasource
    public IEncryptor GetDecryptor(string dataClassification, byte[] data)
        => new MyEncryptor();
    // Use `dataClassification` value to select the instance to use for
    // encryption of the value sent to the datasource
    public IEncryptor GetEncryptor(string dataClassification)
        => new MyEncryptor();
}

class MyEncryptor : IEncryptor
{
    public byte[] Authenticator { get; set; } // Set by Pho/rm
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

Currently, the encryption framework supports properties with type `byte`, `byte[]`, `char`, `DateOnly`, `DateTime`, `decimal`, `double`, `float`, `Guid`, `int`, `long`, `short`, or `string`. Any other property type will throw an `InvalidCastException`.

Encryption and transphormations can be combined on the same property:
```CSharp
record MyEntity(long Id)
{
    // Decrypts from storage and then converts to lowercase
    [SecureValue("DataClassification", nameof(Id)), CaseTransformer]
    public string Text { get; set; }
}

interface IMyEntityContract : IPhormContract
{
    long Id { get; }

    // Converts to uppercase and then encrypts to storage
    [SecureValue("DataClassification", nameof(Id)), CaseTransformer]
    string Text { get; }
}
```

For inbound values, transphormations will apply to the decrypted data. For outbound values, the transphormation will be applied before the result is encrypted.
```mermaid
sequenceDiagram
DB ->> Encryption: Decrypt
Encryption ->> Transphorm: Transphorm
Transphorm ->> Entity: Apply
Entity ->> Transphorm: Transphorm
Transphorm ->> Encryption: Encrypt
Encryption ->> DB: Store
```