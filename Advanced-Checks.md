# Disclaimer
This page is dedicated to advanced functions available to write your own checks

## General considerations
As shown in [Extensibility](../Extensibility) the general structure of check logic is
```csharp
public static ICheckLink<ICheck<string>> IsXXX(this ICheck<string> context)
{
  ExtensibilityHelper.BeginCheck(context).
    Rulexx(...).
    Rulexx(...).
    Rulexx(...).
    EndCheck();
  return ExtensibilityHelper.BuildChainLink(context);
}
```
Where each **Rulexx(...)** is an helper function that:
- defines a rule to check
- or provides details for error messages

## Helper Functions
### FailWhen
Describes a situation where the check should faild. Signature:
```csharp
ICheckLogic<T> FailWhen(Func<T, bool> predicate, string errorMessage, MessageOptions option = MessageOptions.None);

// exemple: fail when  the sut is even.
 ...
 FailWhen( sut => sut % 2 == 0,  "The {checked} is even, whereas it should be odd.");
```
Where:
- _predicate_: function that will received the _sut_ and must returns true when the check must fail.
- _errorMessage_: error message template, using ```{checked}``` and ```{expected}```as placeholders for the _sut_ and the provided expected value (if any).