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
Checks that _sut_ is the same letter than _expected_, disregarding case; fails otherwise.