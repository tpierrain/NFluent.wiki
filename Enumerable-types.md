The following checks are avaible for all implementation of _IEnumerable_ or _IEnumerable<T>_.

# Checks on properties

## HasSize(_expected_)
Checks that the _sut_ contains the expected number of entries, fails otherwise.

```csharp
var sut = new int[10];
// this check succeeds
Check.That(sut).HasSize(10);
// this check fails
Check.That(sut).HasSize(11);
```
## IsEmpty()
Checks that the _sut_ is has no entry, fails otherwise.
```csharp
var sut = new int[0];
// this checks succeed
Check.That(sut).IsNullOrEmpty();
// this check fails
Check.That(new int[1]).IsNullOrEmpty();
```

## IsNullOrEmpty()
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
## Contains(...)
Checks that _sut_ contains all provided entries. Duplicates value are allowed. Fails if any entry is absent from the enumeration.

```csharp
var integers = new[] { 1, 2, 3, 4, 5, 666 };
// this check succeeds
Check.That(integers).Contains(3, 5, 666);
// this check fails
Check.That(integers).Contains(3, 5, 666, 0);
```
## ContainsExactly(...)
Checks that _sut_ contains all provided entries and no other. Fails if any entry is absent from the enumeration or if the enumeration contains extra entries.

```csharp
var integers = new[] {3, 5, 666 };
// this check succeeds
Check.That(integers).ContainsExactly(3, 5, 666);
// this check fails
Check.That(integers).ContainsExactly(3, 5, 666, 0);
```
## IsOnlyMadeOf(...)
Checks that _sut_ contains all provided entries and no other, disregarding duplicated. Fails if any entry is absent from the enumeration or if the enumeration contains extra entries.

```csharp
var integers = new[] {3, 3, 5, 5, 5, 666 };
// this check succeeds
Check.That(integers).IsOnlyMadeOf(3, 5, 666);
// this check fails
Check.That(integers).IsOnlyMadeOf(3, 5, 666, 0);
```
# Checks on element

## HasElementAt(_expected_)
Checks that _sut_ contains an entry at the _expected_ index.

```csharp
var integers = new[] {3, 5, 666 };
// this check succeeds
Check.That(integers).HasElementAt(2);
// this check fails
Check.That(integers).HasElementAt(3);
```
## HasFirstElement()
Checks that _sut_ contains an entry at the first index. Fails if the array is empty.

```csharp
var integers = new[] {3, 5, 666 };
// this check succeeds
Check.That(integers).HasFirstElement();
// this check fails
Check.That(new int[0]).HasFirstElement();
```
## HasOneElement()
Checks that _sut_ contains at least an entry. Fails if the array is empty.

```csharp
var integers = new[] {3, 5, 666 };
// this check succeeds
Check.That(integers).HasLastElement();
// this check fails
Check.That(new int[0]).HasLastElement();
```
## HasOneElement()
Checks that _sut_ contains one entry at the last index. Fails if the array is empty or has move thant one item.

```csharp
var integers = new[] {3};
// this check succeeds
Check.That(integers).HasOneElement();
// this check fails
Check.That(new int[2]).HasOneElement();
```
