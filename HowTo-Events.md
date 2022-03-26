# Events
Pho/rm invokes various events to expose internal activity.

Each of those can be subscribed to at the session or global level.

## CommandExecuting
```CSharp
// Subscribe
session.CommandExecuting += onCommandExecuting;
IFY.Phorm.Events.CommandExecuting += onCommandExecuting;

// Fires when command is about to execute
int result = session.Call<IAction>();
```

## CommandExecuted
```CSharp
// Subscribe
session.CommandExecuted += onCommandExecuted;
IFY.Phorm.Events.CommandExecuted += onCommandExecuted;

// Fires when command has finished executing
int result = session.Call<IAction>();
```

## ConsoleMessage
```CSharp
// Subscribe
session.ConsoleMessage += onConsoleMessage;
IFY.Phorm.Events.ConsoleMessage += onConsoleMessage;

// Fires when contract raises logs or errors
int result = session.Call<IAction>();
```
See [logs](#logs) or [errors](#errors) for more detail.

## UnexpectedRecordColumn
```CSharp
// Subscribe
session.UnexpectedRecordColumn += onUnexpectedRecordColumn;
IFY.Phorm.Events.UnexpectedRecordColumn += onUnexpectedRecordColumn;

// Fires when contract returns columns in records not matched to Entity members
Entity[] data = session.Get<Entity[]>()!;
```

## UnresolvedContractMember
```CSharp
// Subscribe
session.UnresolvedContractMember += onUnresolvedContractMember;
IFY.Phorm.Events.UnresolvedContractMember += onUnresolvedContractMember;

// Fires when some Entity members are returned in the result columns
Entity[] data = session.Get<Entity[]>()!;
```

# Logs
SQL contracts can raise logs in different ways:
```SQL
CREATE PROCEDURE [dbo].[usp_PrintLogs]
AS
	SET NOCOUNT ON
	RAISERROR ('One', 0, 1) WITH NOWAIT;
	RAISERROR ('Two', 2, 3) WITH NOWAIT;
	RAISERROR ('Three', 4, 5) WITH NOWAIT;
    PRINT 'Finish'
RETURN 1
```

Calling this contract will fire the following [console events](#console-events):

Source|Message|Level|IsError
-|-|-|-
`dbo.usp_PrintLogs @ 4`|`One`|`0`|`false`
`dbo.usp_PrintLogs @ 5`|`Two`|`2`|`false`
`dbo.usp_PrintLogs @ 6`|`Three`|`4`|`false`
`dbo.usp_PrintLogs @ 7`|`Finish`|`0`|`false`

## Errors
Errors thrown by SQL contracts are treated the same as logs, except with the `IsError` property set to `true`:
```SQL
CREATE PROCEDURE [dbo].[usp_ThrowError]
AS
	SET NOCOUNT ON
	RAISERROR ('Before', 0, 1) WITH NOWAIT;
	SELECT 1 / 0 -- Error!
    PRINT 'After' -- Not reached
RETURN 1
```

Calling this contract will fire the following [console events](#console-events):

Source|Message|Level|IsError
-|-|-|-
`dbo.usp_ThrowError @ 4`|`Before`|`0`|`false`
`dbo.usp_ThrowError @ 5`|`Divide by zero error encountered`|`16`|`true`