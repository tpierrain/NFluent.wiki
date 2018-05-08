# Foreword
Fully customized error messages is long running request. And while significant efforts have been made to refactor NFluent such as this could become a reality, it did not happen yet.
Two reasons for that:
1. This feature is a risk: what happens if the error messages is disconnected with the actual check. Or reversed by accident?
1. Pleasant API construct not identified (yet).

## As(...)

**As** allows you to customize the name of the _sut_. It can be used anytime a check can be expressed. 
Example:

```csharp
Check.That(
```