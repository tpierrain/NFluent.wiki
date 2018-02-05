## IsAfter(_reference_)
Checks that the _sut_ is **after** (or greater) than the _reference_ value; fails otherwise.
```csharp
// This check succeeds
Check.That(3).IsAfter(2);
// This check fails
Check.That(3).IsAfter(4);
```
## IsBefore(_reference_)
Checks that the _sut_ is **before** (or less) than the _reference_ value; fails otherwise.
```csharp
// This check succeeds
Check.That(3).IsBefore(4);
// This check fails
Check.That(3).IsBefore(3);
```
