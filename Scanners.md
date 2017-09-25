## Using Scanners with Headquarters

A scanner allows you to handle input that matches a `RegexString` without having to provide a full command structure.
However, this means you are given no automatic parsing for your callback - there is instead a `LightweightParser` object provided to do this with.

Lets say we want to scan an input of `"scan abc 123"`; i.e., "scan" followed by some letters, followed by some digits.
We can declare a scanner through a `CommandRegistry`:
```csharp
registry.AddScanner(pattern: "scan \w+ \d+", callback: ScannerCallback);
```

The scanner callback works quite differently from a command executor.
It requires 3 parameters: A context object, the string that matched the scanner pattern, and a `LightweightParser`:

```csharp
registry.HandleInput("scan number 12", ctx: new ContextObject(registry), callback: null); 

public object ScannerCallback(IContextObject context, string match, LightweightParser lwParser)
{
    Console.WriteLine(match); //"scan number 12"
    lwParser.AddType(typeof(string)) //Instead of the parsing being handled automatically like on a command,
            .AddType(typeof(string)) //we must instead manually insert the types of each argument to be parsed
            .AddType(typeof(int))
            .Parse(match);           //Then we invoke the parser

    //Finally we retrieve the results from the scanner

    //The lightweight parser stores parsed variables in a queue. Because of this you should ALWAYS
    //retrieve from the parser in the same order you added.
    //i.e., we added string, then string, then int, so we must retrieve string, then string, then int
    string scan = lwParser.Get<string>(); //"scan"
    string word = lwParser.Get<string>(); //"number"
    int num = lwParser.Get<int>(); //12


    //The scanner will invoke an InputResultDelegate callback with the object it returns
    return $"Scanned: '{word} {num}'";
}
```
Scanners can also be run asynchronously by using the `registry.AddAsyncScanner(RegexString pattern, AsyncScannerDelegate callback)` method:
```csharp
registry.AddAsyncScanner("scan \w+ \d+", ScannerCallbackAsync);
registry.HandleInput("scan number 12", ctx: new ContextObject(registry), callback: null);

public Task<object> ScannerCallbackAsync(IContextObject context, string match, LightweightParser lwParser)
{
    await DoWorkAsync();
    Console.WriteLine(match);
    lwParser.AddType(typeof(string))
            .AddType(typeof(string))
            .AddType(typeof(int))
            .Parse(match);

    string scan = lwParser.Get<string>();
    string word = lwParser.Get<string>();
    int num = lwParser.Get<int>();

    return $"Scanned: '{word} {num}'";
}
```

Finally, it is important to note the role of the `IContextObject.Finalized` property when scanners are concerned.

If this property is set to true during the processing of a scanner, when the scanner completes it will be decoupled from Headquarters. At this point it will no longer scan for input and must be re-added via `registry.AddScanner(...)` or `.AddAsyncScanner(...)`