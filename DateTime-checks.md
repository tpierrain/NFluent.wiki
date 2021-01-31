The following checks are available both for `DateTime` and `DateTimeOffset`, unless specified otherwise.

# Equality

## IsEqualToIgnoringMilliseconds(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTime, disregarding milliseconds.

```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12, 152);
// This check succeeds
Check.That(sut).IsEqualToIgnoringMilliseconds(new DateTime(2018, 2, 6, 9, 18, 12, 870));
// This check fails
Check.That(sut).IsEqualToIgnoringMilliseconds(new DateTime(2018, 2, 6, 9, 18, 13, 152));
```
## IsEqualToIgnoringSeconds(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTime, disregarding seconds.

```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsEqualToIgnoringSeconds(new DateTime(2018, 2, 6, 9, 18, 15));
// This check fails
Check.That(sut).IsEqualToIgnoringSeconds(new DateTime(2018, 2, 6, 9, 17, 12));
```
## IsEqualToIgnoringMinutes(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTime, disregarding minutes.

```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsEqualToIgnoringMinutes(new DateTime(2018, 2, 6, 9, 17, 15));
// This check fails
Check.That(sut).IsEqualToIgnoringMinutes(new DateTime(2018, 2, 6, 8, 18, 12));
```

## IsEqualToIgnoringHours(_expected_)
Checks that the _sut_ is equal to the _expected_ DateTime, disregarding minutes.

```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsEqualToIgnoringHours(new DateTime(2018, 2, 6, 8, 17, 15));
// This check fails
Check.That(sut).IsEqualToIgnoringHours(new DateTime(2018, 2, 7, 9, 18, 12));
```
## IsSameDayAs(expected)
Checks that _sut_ has the same month as _expected_; fails otherwise.

```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsSameDayAs(new DateTime(2014, 11, 6, 8, 17, 15));
// This check fails
Check.That(sut).IsSameDayAs(new DateTime(2018, 2, 7, 9, 18, 12));
```
## IsSameMonthAs(expected)
Checks that _sut_ has the same day of month as _expected_; fails otherwise.

```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsSameMonthAs(new DateTime(2014, 2, 12, 8, 17, 15));
// This check fails
Check.That(sut).IsSameMonthAs(new DateTime(2018, 6, 7, 9, 18, 12));
```
## IsSameYearAs(expected)
Checks that _sut_ has the same year as _expected_; fails otherwise.

```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsSameYearAs(new DateTime(2018, 11, 6, 8, 17, 15));
// This check fails
Check.That(sut).IsSameYearAs(new DateTime(2014, 2, 7, 9, 18, 12));
```
## IsCloseTo(_expected_, _tolerance_)
Checks that _sut_ is close to the _expected_ date time, within +/- _tolerance_.
The tolerance can be a _Timespan_ or a _Duration_.
```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsCloseTo(new DateTime(2018, 2, 6, 9, 18, 15), new Duration(5, TimeUnit.Minutes));
// This check succeeds
Check.That(sut).IsCloseTo(new DateTime(2018, 2, 6, 9, 18, 15), TimeSpan.FromMinutes(5));
// This check fails
Check.That(sut).IsCloseTo(new DateTime(2018, 2, 6, 9, 18, 02), new Duration(5, TimeUnit.Minutes));
```
# Comparison
## IsBefore(_reference_)
Checks that the _sut_ represents a date time earlier than _reference_, fails otherwise.
```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsBefore(new DateTime(2018, 11, 6, 8, 17, 15);
// This check fails
Check.That(sut).IsBefore(new DateTime(2014, 2, 5, 9, 18, 12);
```
## IsAfter(_reference_)
Checks that the _sut_ represents a date time later than _reference_, fails otherwise.
```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// This check succeeds
Check.That(sut).IsAfter(new DateTime(2018, 2, 5, 8, 17, 15);
// This check fails
Check.That(sut).IsAfter(new DateTime(2014, 2, 8, 9, 18, 12);
```
## IsBeforeOrEqualTo(_reference_)
Checks that the _sut_ represents a date time earlier than _reference_, fails otherwise.
```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// Those checks succeed
Check.That(sut).IsBeforeOrEqualTo(new DateTime(2018, 11, 6, 8, 17, 15);
Check.That(sut).IsBeforeOrEqualTo(new DateTime(018, 2, 6, 9, 18, 12);
// This check fails
Check.That(sut).IsBeforeOrEqualTo(new DateTime(2014, 2, 5, 9, 18, 12);
```
## IsAfterOrEqualTo(_reference_)
Checks that the _sut_ represents a date time later than _reference_, fails otherwise.
```csharp
var sut = new DateTime(2018, 2, 6, 9, 18, 12);
// Those checks succeed
Check.That(sut).IsAfterOrEqualTo(new DateTime(2018, 2, 5, 8, 17, 15);
Check.That(sut).IsAfterOrEqualTo(new DateTime(2018, 2, 6, 9, 18, 12);
// This check fails
Check.That(sut).IsAfterOrEqualTo(new DateTime(2014, 2, 8, 9, 18, 12);
```
