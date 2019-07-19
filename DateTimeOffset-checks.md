DateTimeOffset specific checks were added in V 2.6.0

# Equality

## IsEqualToIgnoringMilliseconds(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTimeOffset, disregarding milliseconds.

```csharp
var sut = new DateTimeOffset(2018, 2, 6, 9, 18, 12, 152);
// This check succeeds
Check.That(sut).IsEqualToIgnoringMilliseconds(new DateTimeOffset(2018, 2, 6, 9, 18, 12, 870);
// This check fails
Check.That(sut).IsEqualToIgnoringMilliseconds(new DateTimeOffset(2018, 2, 6, 9, 18, 13, 152);
```
## IsEqualToIgnoringSeconds(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTime, disregarding seconds.

```csharp
var sut = new DateTimeOffset(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsEqualToIgnoringSeconds(new DateTimeOffset(2018, 2, 6, 9, 18, 15);
// This check fails
Check.That(sut).IsEqualToIgnoringSeconds(new DateTimeOffset(2018, 2, 6, 9, 17, 12);
```
## IsEqualToIgnoringMinutes(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTimeOffset, disregarding minutes.

```csharp
var sut = new DateTimeOffset(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsEqualToIgnoringMinutes(new DateTimeOffset(2018, 2, 6, 9, 17, 15);
// This check fails
Check.That(sut).IsEqualToIgnoringMinutes(new DateTimeOffset(2018, 2, 6, 8, 18, 12);
```

## IsEqualToIgnoringHours(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTimeOffset, disregarding minutes.

```csharp
var sut = new DateTimeOffset(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsEqualToIgnoringHours(new DateTimeOffset(2018, 2, 6, 8, 17, 15);
// This check fails
Check.That(sut).IsEqualToIgnoringHours(new DateTimeOffset(2018, 2, 7, 9, 18, 12);
```
