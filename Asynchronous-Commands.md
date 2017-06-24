## Creating async commands with Headquarters

This article assumes you have read [[Basic Commands|Basic-Commands]].

Though Headquarters is a concurrent library that runs in a multi-threaded context, the usage of the `async` and `await` operators are not enabled on methods like `CommandRegistry.HandleInput(string, IObjectContext, InputResultDelegate)`.

However, you may still create commands using the `async` keyword such that it is possible to `await` other method calls inside your command.
Headquarters automatically detects when a command is trying to execute asynchronously and will allow it to do so.
Simply ensure your command executor is decorated with the `async` keyword and returns a `Task<object>` like so:

```csharp
[CommandClass]
public class ExampleAsyncCommand
{
    [CommandExecutor("This is an example async command!", "exampleAsync")]
    public async Task<object> ExecutorAsync(IObjectContext context)
    {
        await DoAsyncRequest();
        return "Hello world!";
    }
}
```
Note that it is not necessary to append `Async` onto your executor's method name as shown here, but it is considered good practice.