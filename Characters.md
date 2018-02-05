# Properties
All characters properties are evaluated against Unicode.
## IsALetter()
Checks that the _sut_ is a letter; fails otherwise.
```csharp
// this check succeeds
Check.That('b').IsALetter();
// this check fails
Check.That('4').IsALetter();
```
## IsADigit()
Checks that the _sut_ is a digit; fails otherwise.
```csharp
// this check succeeds
Check.That('2').IsADigit();
// this check fails
Check.That('A').IsADigit();
```
## IsAPunctuationMark()
Checks that the _sut_ is a punctuation mark; fails otherwise.
```csharp
// this check succeeds
Check.That(';').IsAPunctuationMark();
// this check fails
Check.That('A').IsAPunctuationMark();
```
# Value
## IsSameLetterAs(_expected_)
Checks that _sut_ is the same letter than _expected_, disregarding case; fails otherwise. Note that _expected_ **must be a letter**.
```csharp
// this check succeeds
Check.That('a').IsSameLetterAs('A');
// this check fails
Check.That('2').IsSameLetterAs('2');
```
# Value
## IsSameLetterButWithDifferentCase(_expected_)
Checks that _sut_ is the same letter than _expected_, with a different case; fails otherwise. Note that _expected_ **must be a letter**.
```csharp
// this check succeeds
Check.That('a').IsSameLetterButWithDifferentCase('A');
// those checks fail
Check.That('2').IsSameLetterButWithDifferentCase('a');
Check.That('a').IsSameLetterButWithDifferentCase('a');
```
