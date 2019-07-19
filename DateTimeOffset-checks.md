DateTimeOffset specific checks were added in V 2.6.0

# Equality

## IsEqualToIgnoringMilliseconds(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTimeOffset, disregarding milliseconds.

```csharp
var sut = new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 12, 152), TimeSpan.Zero);
// This check succeeds
Check.That(sut).IsEqualToIgnoringMilliseconds(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 12, 870), TimeSpan.Zero);
// This check fails
Check.That(sut).IsEqualToIgnoringMilliseconds(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 13, 152), TimeSpan.Zero);
```
## IsEqualToIgnoringSeconds(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTime, disregarding seconds.

```csharp
var sut = new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 12, 152), TimeSpan.Zero);
// This check succeeds
Check.That(sut).IsEqualToIgnoringSeconds(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 12, 870), TimeSpan.Zero);
// This check fails
Check.That(sut).IsEqualToIgnoringSeconds(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 13, 152), TimeSpan.Zero);
```
## IsEqualToIgnoringMinutes(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTimeOffset, disregarding minutes.

```csharp
var sut = new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 12, 152), TimeSpan.Zero);
// This check succeeds
Check.That(sut).IsEqualToIgnoringMinutes(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 12, 870), TimeSpan.Zero);
// This check fails
Check.That(sut).IsEqualToIgnoringMinutes(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 13, 152), TimeSpan.Zero);
```

## IsEqualToIgnoringHours(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTimeOffset, disregarding minutes.

```csharp
var sut = new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 12, 152), TimeSpan.Zero);
// This check succeeds
Check.That(sut).IsEqualToIgnoringHours(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 12, 870), TimeSpan.Zero);
// This check fails
Check.That(sut).IsEqualToIgnoringHours(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 13, 152), TimeSpan.Zero);
```
