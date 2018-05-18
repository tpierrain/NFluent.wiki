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

## Fail conditions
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
- _errorMessage_: error message template, using ```{checked}``` and ```{expected}```as placeholders for the _sut_ and the provided _expected_ value (if any).
- _option_: flag enumeration that allows to specify options for error message structure. See below.

### MessageOptions
Enumeration that is used to specify options for error message generation. Values are flags and can be combined:
- ```MessageOptions.None```: error message is generated with an error message, a standard description bloc for the checked value and a standard description bloc for the expected value, if one is provided
- ```MessageOptions.NoCheckedBlock```: prevent the creation of a description bloc for the _checked_ value. Should be use when error message is explicit enough, for example when the checked value is null.
- ```MessageOptions.NoExpectedBlock```: prevent the creation of a description bloc for the _expected_ value. Should be use when error message is explicit enough, for example when the expected and checked value are equal.
- ```MessageOptions.ForceType```: ensure that explicit type information is provided for _checked_ and _expected_ blocs.
- ```MessageOptions.WithHash```: ensure that hash values are provided for _checked_ and _expected_ blocs.

### FailIfNull
Shorthand to take care of the case when the _sut_ is null. Signature:
```csharp
ICheckLogic<T> FailIfNull<T>(string error = "The {0} is null.");
...
// example
FailIfNull();
```

## Providing context for error messages
### DefineExpectedValue
Specify the expected result of the check as a value; you can provide extra description to make it more specific. Signature:
```csharp
ICheckLogic<T> DefineExpectedValue<TU>(TU expected, string comparison = null, 
    string negatedComparison = "different from");
```
where 
- _expected_ is the expected value
- _comparison_ is an expression that will be added after the Expected block label
- _negatedComparison_ is an expression that will be added after the Expected block label when the check is Negated.

