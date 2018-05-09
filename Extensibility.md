# Writing your own checks
You can write your own checks, either to add checks to already supported classes or to add checks to your own classes.
Your own checks will integrate with the existing syntax, including support for **And** and **Not** keywords, if you respect a set of simple rules.

## General Signature
Checks must follow a set of rules. _TestedType_ is a placeholder for the actual type you want to write checks for.
1. It must be an extension method to the _ICheck<TestedType>_ interface.
2. Return type must be _ICheckLink<ICheck<TestedType>>_.
Hence, the signature of a check looks like:
```csharp
ICheckLink<ICheck<TestedType>> SomeCheck(this ICheck<TestedType> check, int expected count)
{
...
}
```

And can be used like that:
```csharp
var sut = new TestedType();
...
Check.That(sut).SomeCheck(12);

## Checking logic
```