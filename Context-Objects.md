## Using the IContexObject in Headquarters

The `IContextObject`is just what it says on the tin; it's an object that is passed to the executor of a command to provide contextual information.
Access to objects in a context object is thread-safe, meaning one context object can be used to pass objects between multiple commands.

An `IContextObject` provides two ways in which to store objects: by a string identifier, and by type:
```csharp
void Store<T>(object obj);
void Store(string name, object obj);
```
Additionally, there are four ways in which to retrieve data from an `IContextObject`:
```csharp
T Retrieve<T>()
T Retrieve<T>(string identifier)
bool TryRetrieve<T>(out T value)
bool TryRetrieve<T>(string identifier, out T value)
```
