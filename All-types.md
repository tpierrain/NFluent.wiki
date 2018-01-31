The following checks are available for objects of any type.
# Equality related checks
* **IsEqualTo**

Check if the given value is equal to the expected value, fails otherwise.
```csharp
var sut = "myResult";
// This one succeeds
Check.That(sut).IsEqualTo("myResult");
// This one fails
Check.That(sut).IsEqualTo("MyResult");
```
_Note: the comparison algorithm can be controlled through configuration._
* **IsNotEqualTo**

Check if the given value is different to the reference value, fails otherwise.
```csharp
var sut = "myResult";
// This one succeeds
Check.That(sut).IsNotEqualTo("TheResult");
// This one fails
Check.That(sut).IsNotEqualTo("myResult");
```
_Note: the comparison algorithm can be controlled through configuration._
* **HasSameValueAs**

Check if the given value is equal to the expected value, fails otherwise. Comparison is done using _operator==_.
```csharp
var sut = "myResult";
// This one succeeds
Check.That(sut).HasSameValueAs("myResult");
// This one fails
Check.That(sut).HasSameValueAs("MyResult");
```
* **HasDifferentValueThan**

Check if the given value is different to the reference value, fails otherwise. Comparison is done using _operator!=_.
```csharp
var sut = "myResult";
// This one succeeds
Check.That(sut).HasDifferentValueThan("TheResult");
// This one fails
Check.That(sut).HasDifferentValueThan("myResult");
```
# Type related checks