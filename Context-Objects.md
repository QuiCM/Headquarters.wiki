## Using the IContexObject in Headquarters

The `IContextObject`is an object that is passed to the executor of a command to provide contextual information.
Access to objects in a context object is thread-safe, meaning one context object can be used to pass objects between multiple commands. It is up to the developer as to whether they provide a new context for every command, filling it with necessary contextual data for a single usage, or if they maintain one context to share information. Piped commands will always share the same context.

Headquarters provides a default implementation: the `ContextObject`. Developers may inherit this for a pre-defined implementation, or they may use their own.

The `IContextObject` inherits an `IConcurrentStorage<T>` object, which provides the methods required to store and retrieve from a context. There are multiple ways in which to both store and retrieve:
```csharp
ConcurrentDictionary<T, object> Storage { get; }
dynamic this[T key] { get; set; }
void Store(T key, object value);
dynamic Retrieve(T key);
bool TryRetrieve(T key, out dynamic value);
```

Because the `IContextObject` inherits an `IConcurrentStorage<object>` object, these methods are available as
```csharp
ConcurrentDictionary<object, object> Storage { get; }
dynamic this[object key] { get; set; }
void Store(object key, object value);
dynamic Retrieve(object key);
bool TryRetrieve(object key, out dynamic value);
```

All context objects will provide public access to a `ConcurrentDictionary<object, object>` object. You can freely use this to modify the backing store directly.

Context objects should also provide implementations of the `this[object key]` operator. You can freely get or set values using `dynamic value = context["key"];` or `context["key"] = value`.

Finally, all context objects provide `Store`, `Retrieve`, and `TryRetrieve` methods.

These methods should all function roughly identically.