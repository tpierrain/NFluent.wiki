# Introduction
This page is a simple copy paste of the the package readme. It will provide you with details regarding when issues were fixed and features added.

--------------
# V 2.0.0
New feature(s):
* Numbers: introduce IsPositiveOrZero() check.
* Numbers: introduce IsNegativeOrZero() check.
* FloatingNumbers (float, double): introduce IsCloseTo(expected, within) check for estimated value.
* Exceptions: introduce the DueTo<InnerException> operator after the Throws<Exception> check.
* Exceptions: introduce WhichMessage that allows to use string check on the exception message.

Change(s):
* Numbers: introduce IsStrictlyPositive() as a substitute for IsPositive() which is now obsolete.
* Numbers: introduce IsStrictlyNegative() as a substitute for IsNegative() which is now obsolete.
* Numbers: introduce IsStrictlyGreaterThan() as a substitute for IsGreaterThan() which is now obsolete.
* Numbers: introduce IsStrictlyLessThan() as a substitute for IsLessThan() which is now obsolete.
* Improve error messages (consistency and relevance).
* Check.ThatCode(...).Throws<T>() now requires T to be an exception. This restriction ensures only Exceptions are proposed in autocompletion.
* Simplify the way you can extend NFluent by adding your own checks. Now, you can call: var checker = ExtensibilityHelper.ExtractChecker(check);  at the beginning of your check extension method, and then rely on its ExecuteCheck() or BuildMessage() helper methods to do the job. Note: the Checker is part of the NFluent.Extensibility namespace.
* Check.That(Action) can no longer be used (obsolete)
* Check.That(Func<T>) can no longer be used (obsolete)

Bug Fixe(s):
* Fix the inversion between expected and actual error message for the .WithMessage checks on exception.
* Fix the issue with null value on Check.That(...).IsBefore(...)
* HasFieldsWithSameValues now recurse along the hierarchy class (Fix for #141)
* Fix stack overflow triggered by HasFieldsWithSameValues() on object with reference loop (#148)
--------------
# V 1.3.1
New feature(s):
* Now, supports .NET Tasks and Async methods/lambdas/functions thanks to a new Check.ThatAsyncCode()  statement.

Change(s):
* Error messages with double and float are now displayed with InvariantCulture.
* Improved error messages for HasFieldWithSameValue to deal when ToString gives the same text for actual and expected.
* Slightly changed error messages for exceptions to improve consistency.

Bug Fixe(s):
* There was an inversion between expected and actual error message for the .WithMessage checks on exception. This is fixed.
--------------
# V 1.2.0
New feature(s):
* Adds IsSetWithin check for EventWaitHandle types (ex. Manual or AutoResetEvent)
* Adds IsOneOfThese() check for string.
* NFluent is now also available as a Portable Class Library (Profile: portable-net45+sl5+netcore45+MonoAndroid1+MonoTouch1)
* Adds IsNaN() check for double and float.
* Adds IsFinite() check for double and float.

Change(s):
* Renames the Properties extension method on IEnumerable to Extracting. Properties is still there, but marked as obsolete.
* Improves error messages for IsInstanceOf checks.
* IsNull, IsNotNull, IsSameReferenceThan, IsDistinctFrom, HasFieldsWithSameValues and HasNotFieldsWithSameValues are now able to conserve the checked typed (instead of loosing it by converting it into a object).
* InheritsFrom does not return a linkable check anymore (but void).

Bug Fixe(s):
* Fixes a null ref exception for Contains on null
* Fixes a null ref exception for HasFieldsWithSameValues
* Fixes Invalid exceptions on strings with curly braces
--------------
# V 1.1.0
New feature(s):
* Now supports IsNull() and IsNotNull() checks for nullable (thanks to Mendel Monteiro Beckerman for that).
* Check.ThatCode(...): New entry point for checks on code (Action and Func<T>). It supersedes the equivalent Check.That signature.

Change(s):
* Improves error messages for string comparisons (e.g. visually indicates the presence of tab char with <<tab>>, or distinguish <<CFLF>> and <<LF>>, properly handles long strings, ...)
* Check.That(Func<T>) and Check.That(Action) are now obsolete.
* The HasFieldsEqualToThose() check is now obsolete and should be replaced by HasFieldsWithSameValues() which now support anonymous classes as expected parameter.
* The HasFieldsNotEqualToThose() check is now obsolete and should be replaced by HasNotFieldsWithSameValues()
* Simplification of extensibility
* We are so proud of this 1.1 version of NFluent; we decided to sign it.
--------------
# V 1.0.0
New feature(s):
* NFluent is now also shipped with its .NET 4.0 version (to support dynamic for extensibility)
* Adds recursion to the HasFieldsEqualToThose() check on object

Change(s):
* You can now easily link your own checks by using the And operator thanks to the IChecker.ReturnValueForLinkage property.

Bug Fixe(s):
* IsAfter() check was throwing an exception when the givenValue type (considered as a IComparable instead of a number)  was not the same as the checked value.
-------------
# V 0.11
New feature(s):
* Introduces a mechanism for anyone to easily extend NFluent with his own checks (see. ExtensibilityHelper)
* Adds recursion to the HasFieldsEqualToThose() check on object
--------------
# V 0.10
New feature(s):
* Adds IsNull() and IsNotNull() checks.

Change(s):
* Now, Check.That(4L).IsEqualTo(4) passes instead of throwing that types are different.
-------------
# V 0.9
New feature(s):
* Add the support of char
* Add the IsAfter() check to the IComparable instances
* Adds comparison checks to all the numeric types

Change(s):
* Hides the ForkInstance() method from the IntelliSense

Bug Fixe(s):
* Fixes a bad behaviour of the HasFieldsEqualThose() check against auto property null backing fields.
# V 0.8
New features:
* Now, the Equals() method of the ICheck&lt;T&gt; instances is a real fluent check method (instead of the default object.Equals() one).
* New extensible syntax for Check.That(IEnumerable xxx).Contains(...) that permits to add suffixes narrowing the conditions (e.g.: Check.That(IEnumerable xxx).Contains(...).InThatOrder()). Possible suffixes are (Only, Once or InThatOrder)
* Adds check methods for IDictionary
* Adds more check methods to the IEnumerable (e.g. IsNullOrEmpty)

Changes:
* New error message structure that clearly states what is wrong.
* Renames the ContainsOnly() method to IsOnlyMadeOf().
* Replaces IFluentAssertion by ICheck; and IChainableFluentAssertion by ICheckLink so that it improves the IntelliSense experience.
