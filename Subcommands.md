## Creating subcommands with Headquarters

This article assumes you have read [[Basic Commands|Basic-Commands]].

A command may have zero or more subcommands.
Creating a subcommand is very similar to creating a regular command, the only difference is that a subcommand requires a `SubcommandExecutorAttribute`.

### The SubcommandExecutorAttribute
A `SubcommandExecutorAttribute` has three required arguments: the name of the parent command, a description of the subcommand, and a trigger on which the subcommand should activate:
```csharp
[CommandExecutor("An example parent executor", "parent")]
public object ParentExecutor(IObjectContext context)
{
    return "Parent says 'Hello world!'";
}

[SubcommandExecutor(nameof(ParentExecutor), "An example child executor", "child")]
public object ChildExecutor(IObjectContext context)
{
    return "Child says 'Hello world!'";
}
```
In order to run the subcommand you would use `registry.HandleInput("parent child", contextObject, callback)`