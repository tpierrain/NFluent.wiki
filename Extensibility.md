# Writing your own checks
You can write your own checks, either to add checks to already supported classes or to add checks to your own classes.
Your own checks will integrate with the existing syntax, including support for **And** and **Not** keywords, if you respect a set of simple rules.

## General Signature
Checks must follow a set of rules. _TestedType_ is a placeholder for the actual type you want to write checks for.
1. It must be an extension method to the _ICheck<TestedType>_ interface.
2. Return type should be _ICheckLink<ICheck<TestedType>>_.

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
```

Their can be variations for the return type, to support advanced syntax, but let's them put aside for now.

## Return value
The role of the return value is to support chaining of checks using _And_.
There is an function that will help you build the proper instance: _ExtensibilityHelper.BuildChainLink_.

Your code should like this then:

```csharp
ICheckLink<ICheck<TestedType>> SomeCheck(this ICheck<TestedType> check, int expected count)
{
  return ExtensibilityHelper.BuildChainLink(check);
}
```

Now your code compile and can run. It does not check anything for course, but you can use it with _And_, such as:
```csharp
var sut = new TestedType();
...
Check.That(sut).SomeCheck(12).AndIsNull();
```
This test will fails, as _sut_ is clearly not null.