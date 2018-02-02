# Checks on reference type
The following checks are available only for reference types.

## IsSameReferenceAs(_expected_)

Checks if a given instance is the same reference than a given instance. Fails otherwise

```csharp
var sut = new MyClass();

// This check succeeds
Check.That(sut).IsSameReferenceAs(sut);
// This checks fails
Check.That(sut).IsSameReferenceAs(new object());
```
## IsDistinctFrom(_expected_)

Checks if a given instance is a different reference than a given instance. Fails otherwise.

```csharp
var sut = new MyClass();

// This check succeeds
Check.That(sut).IsDistinctFrom(new object());
// This checks fails
Check.That(sut).IsDistinctFrom(sut);
```
