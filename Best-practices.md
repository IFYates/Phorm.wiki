Lists of best practices in regards to performance, correctness, and quality, as learned through use of the framework.

# Get
* If nullable reference types is enabled for your project, you can safely assume that `Get<T[]>` will never return null.  
The suggested syntax is therefore `Get<T[]>()!`.

# Contracts
Provider-specific suggestions will be tagged, where known.

* Do not use `SELECT *` to access data; this removes protection against underlying structural changes (see [our ethos](ethos)).
* [T-SQL] If you are using transactions within a procedure, start the procedure with `SET XACT_ABORT ON` to further protect data integrity.
* [T-SQL] Start procedures with `SET NOCOUNT ON` to remove [unnecessary performance overhead and network traffic](https://www.mssqltips.com/sqlservertip/1226/set-nocount-on-improves-sql-server-stored-procedure-performance/).  
If you need the rowcount for a particular query, you can [print/raiserror](howto-events) the `@@ROWCOUNT` value as needed.