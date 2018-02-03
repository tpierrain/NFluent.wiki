The following checks are available for numeric types: **int, long, double, decimal, float, short, byte, uint, ulong, ushort, sbyte**
# Properties
## IsZero()
Checks that the _sut_ is zero, fails otherwise.

```csharp
// This check succeeds
Check.That(0).IsZero();
// This check fails
Check.That(1).IsZero();
```
## IsNotZero()
Checks that the _sut_ is not zero, fails otherwise.

```csharp
// This check succeeds
Check.That(1).IsNotZero();
// This check fails
Check.That(0).IsNotZero();
```
## IsPositiveOrZero()
Checks that the _sut_ is 0 or more, fails otherwise.

```csharp
// This check succeeds
Check.That(1).IsPositiveOrZero();
// This check fails
Check.That(-1).IsPositiveOrZero();
```
## IsStrictlyPositive()
Checks that the _sut_ is more than 0, fails otherwise.

```csharp
// This check succeeds
Check.That(1).IsStrictlyPositive();
// This check fails
Check.That(0).IsStrictlyPositive();
```

## IsNegativeOrZero()
Checks that the _sut_ is 0 or less, fails otherwise.

```csharp
// This check succeeds
Check.That(-1).IsNegativeOrZero();
// This check fails
Check.That(1).IsNegativeOrZero();
```

