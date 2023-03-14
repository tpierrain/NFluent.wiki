The following checks are available for objects of any type.
# Equality related checks
## IsEqualTo(_expected_)

Checks if the given value is equal to the expected value, fails otherwise.
```csharp
var sut = "myResult";
// This one succeeds
Check.That(sut).IsEqualTo("myResult");
// This one fails
Check.That(sut).IsEqualTo("MyResult");
```
This is the go to checks for most of your needs. It is available for **any** type and has the following behaviour:
* if both values are equals from BCL point of view, they are considered equal (i.e. _object.Equals(sut, expected) == true_)
* for floating types (_float_ and _double_), NFluent expects strict equality, but it will suggest to use [IsCloseTo](https://github.com/tpierrain/NFluent/wiki/Numeric-types#isclosetoexpected-tolerance) instead.
* for _IEnumerable_ types, NFluent compares the content of the enumeration, recursively if necessary (for arrays of arrays, as an example). It expects **items to be in the same order**. If you want to compare the content of enumerations disregarding the order, please use [IsEquivalentTo](https://github.com/tpierrain/NFluent/wiki/Enumerable-types#isequivalentto).
* for _IDictionary_ types (IDictionary, IDictionary<K,V>, IReadOnlyDictionary<K,V>), NFluent checks that each key is present with the expected value. 

_Note: the comparison algorithm can be controlled through configuration._

## IsEqualTo(_expected_, _customComparer_)
Checks if the given value is equal to the expected value according to the provided comparern, _customCompare_.
```csharp
var sut = "myResult";
Check.That(sut).IsEqualTo("myResult", new MyCustomComparer());
```

## IsNotEqualTo(_expected_)

Checks if the given value is different to the reference value, fails otherwise.
```csharp
var sut = "myResult";
// This one succeeds
Check.That(sut).IsNotEqualTo("TheResult");
// This one fails
Check.That(sut).IsNotEqualTo("myResult");
```
_Note: the comparison algorithm can be controlled through configuration._
## **HasSameValueAs**(_exptected_)

Checks if the given value is equal to the expected value, fails otherwise. Comparison is done using _operator==_.
```csharp
var sut = "myResult";
// This one succeeds
Check.That(sut).HasSameValueAs("myResult");
// This one fails
Check.That(sut).HasSameValueAs("MyResult");
```
## HasDifferentValueThan

Checks if the given value is different to the reference value, fails otherwise. Comparison is done using _operator!=_.
```csharp
var sut = "myResult";
// This one succeeds
Check.That(sut).HasDifferentValueThan("TheResult");
// This one fails
Check.That(sut).HasDifferentValueThan("myResult");
```
# Type related checks
## IsInstanceOf\<Type\>(), IsInstanceOfType(type)

Checks if the given value is an instance of the specified type, fails otherwise. This check exists in generic and non generic format.
```csharp
var sut = "myResult";
// Those one succeed
Check.That(sut.IsInstanceOf<string>();
Check.That(sut).IsInstanceOfType(typeof(string));
// This one fails
Check.That(sut).IsInstanceOf<int>();
```
_You can use Which() keyword to add checks (behaves like a cast)._ 
```csharp
var sut = "myResult";
// Those one succeed
Check.That((object)sut).IsInstanceOf<string>().Which().IsEqualIgnoringCase("MYResult");
```
## IsNotInstanceOf\<Type\>(), IsNotInstanceOfType(type)

Checks if the given value is not an instance of the specified type, fails otherwise. This check exists in generic and non generic format.
```csharp
var sut = "myResult";
// Those one succeed
Check.That(sut).IsNotInstanceOf<int>();
Check.That(sut).IsNotInstanceOfType(typeof(int));
// This one fails
Check.That(sut).IsNotInstanceOf<string>();
```
## InheritsFrom\<Type\>(), InheritsFromType(type)

Checks if the given value is inherits from the given type, fails otherwise. This check exists in generic and non generic format.
```csharp
var sut = "myResult";
// This one succeeds
Check.That(sut).InheritsFrom<object>();
Check.That(sut).InheritsFromType(typeof(object));
// This one fails
Check.That(sut).InheritsFrom<int>();
```
