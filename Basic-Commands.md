## Creating basic commands with Headquarters

To create a basic command, three key points need to be covered:
* The command class
* The command executor
* The command registry

### The command class
A command class is the same as any other class, but it has a `CommandClassAttribute` decorating it:
```csharp
[CommandClass]
public class ExampleCommand
{
}
```
This class will contain the command executor.

### The command executor
A command executor is a method that returns `object` (asynchronous executors are discussed in [[Asynchronous Commands|Asynchronous-Commands]]). The first parameter of a command executor **must** be an `IContextObject` or a class that implements `IContextObject` (context objects are discussed in [[Context Objects|Context-Objects]]).
Finally, the method must be decorated with a `CommandExecutorAttribute` which defines the command's description and trigger:
```csharp
[CommandExecutor("This is an example command!", "example")]
public object Executor(IContextObject context)
{
    return "Hello world!";
}
```

### The command registry
The command registry is a type defined for you in Headquarters. `CommandRegistry`s are the single point of contact for communicating with the Headquarters library.
```csharp
using (CommandRegistry registry = new CommandRegistry(new RegistrySettings()))
{
}
```
The `CommandRegistry` class implements `IDisposable` so can be used with a `using` statement. If you do not use it with a `using` statement, you should manage the lifetime of your application such that the registry is disposed before exiting.

To add a command to a `CommandRegistry` we use 
```csharp
registry.AddCommand(Type commandType)
```

To handle input with a `CommandRegistry` we use 
```csharp
registry.HandleInput(string input, IContextObject context, InputResultDelegate callback)
```

### Putting it all together
The following example creates a command named `ExampleCommand` that triggers when the phrase `"example"` is received, and returns `"Hello world!"`. We then create a `CommandRegistry` and add the command to it. Finally we run the command by asking Headquarters to handle the string `"example"`. The lambda callback will print whether the command ran successfully or not, as well as the output of the command to the console.
The example will then wait for a console input from the user, then exit.
```csharp
[CommandClass]
public class ExampleCommand
{
    [CommandExecutor("This is an example command!", "example")]
    public object Executor(IContextObject context)
    {
        return "Hello world!";
    }
}

static class Program
{
    static void Main(String[] args)
    {
        using (CommandRegistry registry = new CommandRegistry(new RegistrySettings()))
        {
            registry.AddCommand(typeof(ExampleCommand));
            registry.HandleInput("example", default(IContextObject), 
                    (result, output) => { Console.WriteLine($"Result: {result} - Output: {output}"); });
            
            Console.ReadLine();
        }
    }
}
```