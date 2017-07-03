## Using Scanners with Headquarters

A scanner allows you to handle input that matches a `RegexString` without having to provide a full command structure.
However, this means you are given no automatic parsing for your callback - there is instead a `LightweightParser` object provided to do this with.

Lets say we want to scan an input of `"scan abc 123"`; i.e., "scan" followed by some letters, followed by some digits.
We can declare a scanner through a `CommandRegistry`:
```csharp
registry.AddScanner(pattern: "scan \w+ \d+", callback: ScannerCallback);
```

Our scanner callback is much different to a command executor though.
It requires 4 parameters: A context object, the string that matched the scanner pattern, a `LightweightParser`, and a boolean.
The boolean is by default false. If you set it to true, the scanner will be removed when the callback completes and must be re-added (via `registry.AddScanner(...)`) to continue scanning.

```csharp
registry.HandleInput("scan number 12", ctx: null, callback: null); //in this example the context and callback may be null

public object ScannerCallback(IContextObject context, string match, LightweightParser lwParser, ref bool finalize)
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