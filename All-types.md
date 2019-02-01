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
_Note: the comparison algorithm can be controlled through configuration._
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
