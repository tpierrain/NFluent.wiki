# Checks on properties
## IsEmpty()
Checks if the string is empty, fails if null or not empty.
```csharp
// this check succeeds
Check.That("").IsEmpty();
// this check fails
Check.That("test").IsEmpty;
```
## IsNullOrEmpty()
Checks if the string is empty or is null, fails if not empty.
```csharp
// this check succeeds
Check.That("").IsNullOrEmpty();
// this check fails
Check.That("test").IsNullOrEmpty;
```

## IsNotEmpty(), HasContent()
Checks if the string does contain texts, fails if empty or null.
```csharp
// those checks succeed
Check.That("test").IsNotEmpty();
Check.That("test").HasContent();
// those checks fail
Check.That("").IsNotEmpty;
Check.That("").HasContent;
```

# Checks on content
## Contains(_expected_)
Checks that the _sut_ contains _expected_, fails if _expected_ is not found.
```csharp
// this check succeeds
Check.That("this is a test").Contains("test");
// this check fails
Check.That("this is a test").Contains("check");
```
## DoesNotContain(_reference_)
Checks that the _sut_ does not contain _reference_, fails if _reference_ is found.
```csharp
// this check succeeds
Check.That("this is a test").Contains("check");
// this check fails
Check.That("this is a test").Contains("test");
```
## StartsWith(_reference_)
Checks that the _sut_ does start with _reference_, fails otherwise.
```csharp
// this check succeeds
Check.That("this is a test").StartsWith("this");
// this check fails
Check.That("this is a test").StartsWith("test");
```
## EndsWith(_reference_)
Checks that the _sut_ does end with _reference_, fails otherwise.
```csharp
// this check succeeds
Check.That("this is a test").EndsWith("test");
// this check fails
Check.That("this is a test").EndsWith("this");
```
## IsEqualIgnoringCase(_expected_)
Checks that the _sut_ is equal to _expected_, without taking case into account. Fails otherwise.
```csharp
// this check succeeds
Check.That("This is a TEST").IsEqualIgnoringCase("this is a test");
// this check fails
Check.That("this is a test").IsEqualIgnoringCase("this");
```
## IsOneOf(_expected_, _otherExpected_, ...)
Checks that the _sut_ is one of the _expected_ strings; fails otherwise.
```csharp
// this check succeeds
Check.That("correct").IsOneOf("ok", "valid", "correct");
// this check fails
Check.That("ko").IsOneOf("ok", "valid", "correct");
```

# Regular expression checks
## Matches(_expression_)
Checks that the _sut_ matches the _expected_ regular expression, fails if not.
```csharp
// this check succeeds
Check.That("peach").Matches("p([a-z]+)ch");
// this check fails
Check.That("peas").Matches("p([a-z]+)ch");
```
## DoesNotMatch(_expression_)
Checks that the _sut_ does **not match** the _expected_ regular expression, fails if not.
```csharp
// this check succeeds
Check.That("peas").DoesNotMatch("p([a-z]+)ch");
// this check fails
Check.That("peas").DoesNotMatch("p([a-z]+)ch");
```

## MatchesWildcards(_expression_)
Checks that the _sut_ matches the _expected_ wildcards expression, fails if not. As a reminder
wildcards are '?' for any (non space) character and '*' for 0 or more (non space) characters.
```csharp
// this check succeeds
Check.That("peaches for the win").MatchesWildcards("peach*");
// this check fails
Check.That("peas for the win").MatchesWildcards("peach*");
```
# Extension
## AsLines()
Allows to perform checks on the _sut_ as if it was an array of strings, where each string is a line of the original text.

```csharp
// this check succeeds
Check.That("hello\r\nthere").AsLines().HasSize(2);
// this check fails
Check.That("hello\r\nthere").AsLines().HasElementAt(1).Which().IsEqualTo("you");
```