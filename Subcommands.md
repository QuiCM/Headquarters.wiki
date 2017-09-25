## Creating subcommands with Headquarters

This article assumes you have read [[Basic Commands|Basic-Commands]].

A command may have zero or more subcommands.
Creating a subcommand is very similar to creating a regular command, the only difference is that a subcommand requires a `SubcommandExecutorAttribute`.

### The SubcommandExecutorAttribute
A `SubcommandExecutorAttribute` has four required arguments: the name of the parent command, a description of the subcommand, a matcher on which the subcommand should activate, and options for the matcher:
```csharp
//                  Description                 Matcher    Matcher options
[CommandExecutor("An example parent executor", "parent", RegexStringOptions.None)]
public object ParentExecutor(IObjectContext context)
{
    return "Parent says 'Hello world!'";
}
//                     Parent name             Description               Matcher      Matcher options
[SubcommandExecutor(nameof(ParentExecutor), "An example child executor", "child", RegexStringOptions.None)]
public object ChildExecutor(IObjectContext context)
{
    return "Child says 'Hello world!'";
}
```
In order to run the subcommand you would use `registry.HandleInput("parent child", contextObject, callback)`