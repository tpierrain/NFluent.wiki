# Checks on properties
## IsEmpty()
Checks if the string is empty, fails if null or not empty.
```csharp
// this check succeeds
Check.That("").IsEmpty();
// this check fails
Check.That("test").IsEmpty;
```
## IsNullOrEmpty()
Checks if the string is empty or is null, fails if not empty.
```csharp
// this check succeeds
Check.That("").IsNullOrEmpty();
// this check fails
Check.That("test").IsNullOrEmpty;
```

## IsNotEmpty(), HasContent()
Checks if the string does contain texts, fails if empty or null.
```csharp
// those checks succeed
Check.That("test").IsNotEmpty();
Check.That("test").HasContent();
// those checks fail
Check.That("").IsNotEmpty;
Check.That("").HasContent;
```