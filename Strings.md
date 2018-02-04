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

# Checks on content
## Contains(_expected_)
Checks that the _sut_ contains _expected_, fails if _expected_ is not found.
```csharp
// those checks succeed
Check.That("this is a test").Contains("test");
// those checks fail
Check.That("this is a test").Contains("check");
```
## DoesNotContain(_reference_)
Checks that the _sut_ does not contain _reference_, fails if _reference_ is found.
```csharp
// those checks succeed
Check.That("this is a test").Contains("check");
// those checks fail
Check.That("this is a test").Contains("test");
```
