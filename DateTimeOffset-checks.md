DateTimeOffset specific checks were added in V 2.6.0

# Equality

## IsEqualToIgnoringMilliseconds(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTimeOffset, disregarding milliseconds. Note that the TimeSpan needs to be equal to the expected one. If you need to check the aggregated DateTime, consider using **MatchTheSameUtcInstant**.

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

## MatchTheSameUtcInstant(_expected_)
Checks that the _sut_ represents the expected Utc date time.

```csharp
// successful checks
DateTimeOffset dateTimeOffset1 = new DateTimeOffset(new DateTime(2000, 1, 1, 0, 0, 1, 0), TimeSpan.Zero);
DateTimeOffset dateTimeOffset2 = new DateTimeOffset(new DateTime(2000, 1, 1, 1, 0, 1, 0), TimeSpan.FromHours(1));
Check.That(dateTimeOffset1).MatchTheSameUtcInstant(dateTimeOffset2);
// failing checks (even if time difference is only 1ms)
DateTimeOffset dateTimeOffsetA = new DateTimeOffset(new DateTime(2000, 1, 1, 0, 0, 1, 0), TimeSpan.Zero);
DateTimeOffset dateTimeOffset2 = new DateTimeOffset(new DateTime(2000, 1, 1, 1, 0, 1, 999), TimeSpan.FromHours(1));
Check.That(dateTimeOffsetA).MatchTheSameUtcInstant(dateTimeOffsetB);
```

## MatchTheSameUtcInstantIgnoringMillis(_expected_)
Checks that the _sut_ represents the expected Utc date time disregarding the milliseconds.

```csharp
// successful checks
DateTimeOffset dateTimeOffset1 = new DateTimeOffset(new DateTime(2000, 1, 1, 0, 0, 1, 0), TimeSpan.Zero);
DateTimeOffset dateTimeOffset2 = new DateTimeOffset(new DateTime(2000, 1, 1, 1, 0, 1, 100), TimeSpan.FromHours(1));
Check.That(dateTimeOffset1).MatchTheSameUtcInstantIgnoringMillis(dateTimeOffset2);
// failing checks (even if time difference is only 1ms)
DateTimeOffset dateTimeOffsetA = new DateTimeOffset(new DateTime(2000, 1, 1, 0, 0, 1, 0), TimeSpan.Zero);
DateTimeOffset dateTimeOffset2 = new DateTimeOffset(new DateTime(2000, 1, 1, 1, 0, 0, 999), TimeSpan.FromHours(1));
Check.That(dateTimeOffsetA).MatchTheSameUtcInstantIgnoringMillis(dateTimeOffsetB);
```

## MatchTheSameUtcInstantIgnoringSeconds(_expected_)
Checks that the _sut_ represents the expected Utc date time disregarding the seconds.

```csharp
// successful checks
DateTimeOffset dateTimeOffset1 = new DateTimeOffset(new DateTime(2000, 1, 1, 0, 0, 1, 0), TimeSpan.Zero);
DateTimeOffset dateTimeOffset2 = new DateTimeOffset(new DateTime(2000, 1, 1, 1, 0, 9, 0), TimeSpan.FromHours(1));
Check.That(dateTimeOffset1).MatchTheSameUtcInstantIgnoringSeconds(dateTimeOffset2);
// failing checks (even if time difference is only 1ms)
DateTimeOffset dateTimeOffsetA = new DateTimeOffset(new DateTime(2000, 1, 1, 0, 0, 1, 0), TimeSpan.Zero);
DateTimeOffset dateTimeOffset2 = new DateTimeOffset(new DateTime(2000, 1, 1, 1, 1, 0, 999), TimeSpan.FromHours(1));
Check.That(dateTimeOffsetA).MatchTheSameUtcInstantIgnoringSeconds(dateTimeOffsetB);
```

## MatchTheSameUtcInstantIgnoringMinutes(_expected_)
Checks that the _sut_ represents the expected Utc date time disregarding the minutes.

```csharp
// successful checks
DateTimeOffset dateTimeOffset1 = new DateTimeOffset(new DateTime(2000, 1, 1, 0, 5, 1, 0), TimeSpan.Zero);
DateTimeOffset dateTimeOffset2 = new DateTimeOffset(new DateTime(2000, 1, 1, 1, 1, 9, 0), TimeSpan.FromHours(1));
Check.That(dateTimeOffset1).MatchTheSameUtcInstantIgnoringMinutes(dateTimeOffset2);
// failing checks (even if time difference is only 1ms)
DateTimeOffset dateTimeOffsetA = new DateTimeOffset(new DateTime(2000, 1, 1, 0, 0, 1, 0), TimeSpan.Zero);
DateTimeOffset dateTimeOffset2 = new DateTimeOffset(new DateTime(2000, 1, 1, 2, 1, 0, 999), TimeSpan.FromHours(1));
Check.That(dateTimeOffsetA).MatchTheSameUtcInstantIgnoringMinutes(dateTimeOffsetB);
```
## MatchTheSameUtcInstantIgnoringHours(_expected_)
Checks that the _sut_ represents the expected Utc date time disregarding the hours.

```csharp
// successful checks
DateTimeOffset dateTimeOffset1 = new DateTimeOffset(new DateTime(2000, 1, 1, 2, 0, 1, 0), TimeSpan.Zero);
DateTimeOffset dateTimeOffset2 = new DateTimeOffset(new DateTime(2000, 1, 1, 1, 1, 9, 0), TimeSpan.FromHours(1));
Check.That(dateTimeOffset1).MatchTheSameUtcInstantIgnoringHours(dateTimeOffset2);
// failing checks (even if time difference is only 1ms)
DateTimeOffset dateTimeOffsetA = new DateTimeOffset(new DateTime(2000, 1, 1, 0, 0, 1, 0), TimeSpan.Zero);
DateTimeOffset dateTimeOffset2 = new DateTimeOffset(new DateTime(2000, 1, 2, 2, 1, 0, 999), TimeSpan.FromHours(1));
Check.That(dateTimeOffsetA).MatchTheSameUtcInstantIgnoringHours(dateTimeOffsetB);
```

## IsCloseTo(_expected_, _tolerance_)
Checks that _sut_ is close to the _expected_ date time, within +/- _tolerance_.
The tolerance can be a _Timespan_ or a _Duration_.
```csharp
var sut = new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 12), TimeSpan.Zero);
// This check succeeds
Check.That(sut).IsCloseTo(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 15), TimeSpan.Zero), new Duration(5, TimeUnit.Minutes));
// This check succeeds
Check.That(sut).IsCloseTo(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 15), TimeSpan.Zero), TimeSpan.FromMinutes(5));
// This check fails
Check.That(sut).IsCloseTo(new DateTimeOffset(new DateTime(2018, 2, 6, 9, 18, 02), TimeSpan.Zero), new Duration(5, TimeUnit.Minutes));
```
