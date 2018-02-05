# Checks on value
## IsTrue()
Checks that the _sut_ is true. Fails if false.
```csharp
// this check succeeds
Check.That(true).IsTrue();
// this check fails
Check.That(false).IsTrue);
```
## IsFalse()
Checks that the _sut_ is false. Fails if true.
```csharp
// this check succeeds
Check.That(false).IsFalse();
// this check fails
Check.That(true).IsFalse);
```
