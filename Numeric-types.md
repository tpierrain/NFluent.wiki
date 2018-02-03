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

## IsStrictlyNegative()
Checks that the _sut_ is negative, fails otherwise.

```csharp
// This check succeeds
Check.That(-1).IsStrictlyNegative();
// This check fails
Check.That(1).IsStrictlyNegative();
```

# Comparison checks
## IsStrictlyGreaterThan(_expected_)
Checks that the _sut_ is greater than the expected value, fails if less or same.

```csharp
// This check succeeds
Check.That(-1).IsStrictlyGreaterThan(-5);
// This check fails
Check.That(-1).IsStrictlyGreaterThan(0);
```
## IsStrictlyLessThan(_expected_)
Checks that the _sut_ is less than the expected value, fails if greater or same.

```csharp
// This check succeeds
Check.That(-1).IsStrictlyLessThan(0);
// This check fails
Check.That(-1).IsStrictlyLessThan(-5);
```
# Floating Checks
## IsCloseTo(_expected_, _tolerance_)
Checks that the _sut_ has a value close to _expected_, such as Math.Abs(_expected-sut_)<=_tolerance_, fails otherwise.

```csharp
// This check succeeds
Check.That(1.1).IsCloseTo(1, .2);
// This check fails
Check.That(1.3).IsCloseTo(1, .2);
```
## IsFinite()
Checks that the _sut_ is a finite number, fails otherwise.

```csharp
// This check succeeds
Check.That(1.0).IsFinite();
// This check fails
Check.That(1.0/0).IsFinite();
```
## IsNan()
Checks that the _sut_ is **NotANumber**, fails otherwise.

```csharp
// This check succeeds
Check.That(0.0/0).IsNan();
// This check fails
Check.That(0.0).IsNan();
```
