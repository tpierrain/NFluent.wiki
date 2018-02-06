This page lists checks on various types.

# Boolean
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
# TimeSpan
## IsLessThan(_duration_, _unit_)
Checks that the _sut_ represents a duration which is shorter than the expected duration; fails if longer or equal.
Uses the [TimeUnit](types#timeunit) to express the unit of time in which the duration is expressed.
````csharp
// This check succeeds.
Check.That(TimeSpan.FromSeconds(2)).IsLessThan(3, TimeUnit.Seconds);
// This check fails
Check.That(TimeSpan.FromDays(2)).IsLessThan(1, TimeUnit.Hours);
```
## IsGreaterThan(_duration_, _unit_)
Checks that the _sut_ represents a duration which is longer than the expected duration; fails if shorter or equal.
Uses the [TimeUnit](types#timeunit) to express the unit of time in which the duration is expressed.
````csharp
// This check succeeds.
Check.That(TimeSpan.FromSeconds(2)).IsGreaterThan(1, TimeUnit.Seconds);
// This check fails
Check.That(TimeSpan.FromDays(2)).IsGreaterThan(3, TimeUnit.Hours);
```
