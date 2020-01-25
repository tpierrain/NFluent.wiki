The following checks are avaible for all implementation of _IEnumerable_ or _IEnumerable<T>_.

# Checks on properties

## HasSize(_expected_), CountIs(_expected_)
Checks that the _sut_ contains the expected number of entries, fails otherwise.

```csharp
var sut = new int[10];
// this check succeeds
Check.That(sut).CountIs(10);
Check.That(sut).HasSize(10);
// this check fails
Check.That(sut).HasSize(11);
```
## WhoseSize() (V2.6)
Allows to perform checks on the enumerable size.

```csharp
var sut = new int[10];
// this check succeeds
Check.That(sut).WhoseSize().IsLessThan(15);
```
## IsInAscendingOrder(...)
Checks that the _sut_ contains item sorted in an ascending order. This check accepts an optional _IComparer_ instance to verify a custom ordering.
```csharp
// this checks succeed
Check.That(new[] { 1, 2, 3}).IsInAscendingOrder();
// this check fails
Check.That(new[] { 1, 3, 2}).IsInAscendingOrder();
```

## IsInDescendingOrder(...)
Checks that the _sut_ contains item sorted in an ascending order. This check accepts an optional _IComparer_ instance to verify a custom ordering.
```csharp
// this checks succeed
Check.That(new[] { 3, 2, 1}).IsInDescendingOrder();
// this check fails
Check.That(new[] { 3, 1, 2}).IsInDescendingOrder();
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

## IsEquivalentTo(...)
Checks that _sut_ has the expected content, disregarding the order of items. Fails if any entry is missing or not expected.

```csharp
var integers = new[] { 1, 2, 3};
// this check succeeds
Check.That(integers).IsEquivalentTo(1, 2, 3);
// this check succeeds
Check.That(integers).IsEquivalentTo(3, 2, 1);
// this check fails
Check.That(integers).IsEquivalentTo(3, 2);
// this check fails
Check.That(integers).IsEquivalentTo(3, 2, 1, 0);
```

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
## ContainsNoDuplicateItem()
Checks that _sut_ contains no duplicate items. Fails it contains an item (or more) that is equal to another item.

```csharp
// this check succeeds
Check.That(new[] {3, 5, 666 }).ContainsNoDuplicateItem();
// this check fails
Check.That(new[] {3, 5, 5, 666 }).ContainsNoDuplicateItem();
```
## ContainsNoNull()
Checks that _sut_ contains no null entry. Fails otherwise.
```csharp
// this check succeeds
Check.That(new[] {3, 5, 666 }).ContainsNoNull();
// this check fails
Check.That(new[] {"test", "another", null}}).ContainsNoNull();
```
## IsOnlyMadeOf(...)
Checks that _sut_ contains only entries from a list of possible values, disregarding duplicated.
It fails if the _sut_ contains any value absent from the _given_ list. Note that this implies this check is always successful when _sut_ is empty.

```csharp
var integers = new[] {3, 3, 5, 5, 5, 666 };
// this check succeeds
Check.That(integers).IsOnlyMadeOf(3, 5, 666);
// this check fails
Check.That(integers).IsOnlyMadeOf(3, 5, 666, 0);
```
## IsSubsetOf(...)
Checks that _sut_ is a subset of another enumerable.
Example
```csharp
var integers = new[] {3, 3, 5, 5, 5, 666 };
// this check succeeds
Check.That(new [] {3, 5, 5, 666}).IsSubjectOf(integers);
// this check fails
Check.That(new [] {3, 4, 5}).IsSubjectOf(integers);
```
# Contains check extension
The **Contains** check can be refined using postfix keywords.

## InThatOrder()
Requires that the **IEnumerable** content is in the expected order.

```csharp
var integers = new[] { 1, 2, 3, 4, 5, 666 };
// this check succeeds
Check.That(integers).Contains(3, 5, 666).InThatOrder();
// this check fails
Check.That(integers).Contains(3, 5, 666, 1).InThatOrder();
```
## Once()
Requires that the **IEnumerable** expected content is not duplicated.

```csharp
var integers = new[] { 1, 2, 3, 4, 5, 666 };
// this check succeeds
Check.That(integers).Contains(3, 5, 666).Once();
// this check fails
Check.That(new[] { 1, 3, 3, 4, 5, 666 }).Contains(3, 5, 666).Once();
```
## Only()
Requires that the **IEnumerable** contains **only** expected content.

```csharp
var integers = new[] { 3, 5, 6 };
// this check succeeds
Check.That(integers).Contains(3, 5, 6).Only();
// this check fails
Check.That(new[] { 3, 4, 5, 6 }).Contains(3, 5, 666).Only();
```

# Checks on element
The following checks play two roles: they are a check and an _item selector_. They can be followed by the **Which()** keyword which allows to check the selected item.

## Which()
Can be used after a compatible check. Allows to check the item selected by the previous check. Example
```csharp
var integers = new[] {3, 5, 666 };
// this check succeeds
Check.That(integers).HasElementAt(1).Which().IsEqualTo(5);
// this check fails
Check.That(integers).HasElementAt(0).Which().IsEqualTo(2);
```

## HasElementAt(_expected_)
Checks that _sut_ contains an entry at the _expected_ index.

_Can be followed by Which()._

```csharp
var integers = new[] {3, 5, 666 };
// those checks succeed
Check.That(integers).HasElementAt(2);
Check.That(integers).HasElementAt(1).Which().IsEqualTo(5);
// this check fails
Check.That(integers).HasElementAt(3);
```
## HasFirstElement()
Checks that _sut_ contains an entry at the first index. Fails if the array is empty.

_Can be followed by Which()._

```csharp
var integers = new[] {3, 5, 666 };
// those checks succeed
Check.That(integers).HasFirstElement();
Check.That(integers).HasFirstElement().Which().IsEqualTo(3);
// this check fails
Check.That(new int[0]).HasFirstElement();
```
## HasLastElement()
Checks that _sut_ contains at least an entry. Fails if the array is empty.

_Can be followed by Which()._

```csharp
var integers = new[] {3, 5, 666 };
// those checks succeed
Check.That(integers).HasLastElement();
Check.That(integers).HasLastElement().Which().IsEqualTo(666);
// this check fails
Check.That(new int[0]).HasLastElement();
```
## HasOneElement()
Checks that _sut_ contains one entry at the last index. Fails if the array is empty or has more than one item.

_Can be followed by Which()._

```csharp
var integers = new[] {3};
// those checks succeed
Check.That(integers).HasOneElement();
Check.That(integers).HasOneElement().Which().IsEqualTo(3);
// this check fails
Check.That(new int[2]).HasOneElement();
```
## HasElementThatMatches(predicate)
Checks that _sut_  (at least) entry for which the predicate is true. Fails if non matches.

_Can be followed by Which()._

```csharp
var integers = new[] {2, 6, 5};
// those checks succeed (at least one even entry)
Check.That(integers).HasElementThatMatches( x => x % 2 == 0);
Check.That(integers).HasElementThatMatches( x => x % 2 == 0).Which().IsEqualTo(2);
// this check fails
Check.That(integers).HasElementThatMatches( x => x < 0);
```

## ContainsOnlyElementsThatMatch(predicate)
Checks that _sut_ contains only entries for which the predicate is true. Fails otherwise.

```csharp
var integers = new[] {2, 6};
// those checks succeed (at least one even entry)
Check.That(integers).ContainsOnlyElementsThatMatch( x => x % 2 == 0);
Check.That(integers).ContainsOnlyElementsThatMatch( x => x % 2 == 0).Which().IsEqualTo(2);
// this check fails
Check.That(integers).ContainsOnlyElementThatsMatch( x => x < 0);
```
