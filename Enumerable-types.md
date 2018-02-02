The following checks are avaible for all implementation of _IEnumerable_ or _IEnumerable<T>_.

# Checks on properties

## HasSize
Checks that the _sut_ contains the expected number of entries, fails otherwise.

```csharp
var sut = new int[10];
// this check succeeds
Check.That(sut).HasSize(10);
// this check fails
Check.That(sut).HasSize(11);
```
## IsEmpty
Checks that the _sut_ is has no entry, fails otherwise.
```csharp
var sut = new int[0];
// this checks succeed
Check.That(sut).IsNullOrEmpty();
// this check fails
Check.That(new int[1]).IsNullOrEmpty();
```

## IsNullOrEmpty
Checks that the _sut_ is a null reference or has no entry, fails otherwise.
```csharp
var sut = new int[0];
IEnumerable nullArray = null;
// those checks succeed
Check.That(sut).IsNullOrEmpty();
Check.That(nullArray).IsNullOrEmpty();
// this check fails
Check.That(new int[1]).IsNullOrEmpty();
```
# Checks on content
## Contains
Checks that _sut_ contains all provided entries. Duplicates value are allowed. Fails if any entry is absent from the enumeration.

```csharp
var integers = new[] { 1, 2, 3, 4, 5, 666 };
// this check succeeds
Check.That(integers).Contains(3, 5, 666);
// this check fails
Check.That(integers).Contains(3, 5, 666, 0);
```
