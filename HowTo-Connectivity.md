
* [Connection contexts](howto-connectivity#context)
* [Using transactions](howto-connectivity#transactions)

# Context
## Connection Name
> **Note:** This will modify the database connection string, creating additional connection pools for each name.

```cs
var session = phorm.WithContext("connection-name");
```
```sql
-- SQL
SELECT APP_NAME() -- connection-name
```

## Context Data
Context key-value data can be set on a session, to be used within SQL:
```cs
var session = phorm.WithContext(new Dictionary<string, object?>
{
    ["Key"] = "Value"
});
```
```sql
-- SQL
SELECT SESSION_CONTEXT('Key') -- Value
```

In general, SQL should be written such that context data is never relied on in a session not providing it.  
If a key must be ensured to be `NULL`, it must be set with `DBNull.Value`.  Unspecified keys *may* contain data from a previous session, if the connection is being reused from the pool.
```cs
var session = phorm.WithContext(new Dictionary<string, object?>
{
    ["Key"] = DBNull.Value
});
```


# Transactions
```cs
using (var transaction = await phorm.BeginTransactionAsync(CancellationToken.None))
{
    // `transaction` is a usable Pho/rm session
    // e.g.
    var res = await transaction.GetAsync<Data>();

    transaction.Commit(); // or Revert()
}
```