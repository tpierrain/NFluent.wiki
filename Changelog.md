# Introduction
This page is a simple copy paste of the the package readme. It will provide you with details regarding when issues were fixed and features added.

--------------
# V 2.1.0
New feature(s):
* Enumerable:
  * Breaking change: equality for Enumerable is now content based (instead of reference based). See issue #209. You can revert adding: Check.EqualMode = EqualityMode.Equals in your test set up code
  * New check ContainsOnlyElementsThatMatch which checks that all items verify a given predicate.
* New Check: IsOneOf checks if the value belongs to a list of authorised value. Check.That(sut).IsOneOf(a, b, c, ...) fails if _sut_ is different from all valid values
* Improved error messages for IsEqualTo() on floating point types. Difference is displayed when small, suggestion to use IsCloseTo when difference is really small (#205).
* Initial support for dynamics (issue #85):
  * Entry point is: Check.ThatDynamic()
  * Available checks are: IsNotNull(), IsEqualTo(...), IsSameReferenceAs(...)
  * And keyword is available
  * Not keyword is available
* You can specify the maximum size (before truncate) for strings in error messages using **Check.StringTruncationLength** property
Bug Fixe(s):
* Fixed support of array types for HasFielsWithSameValues (issue #200)
* Fixed some stack overflow exceptions (issue #210).
* Fixed confusing examples about array item related checks in the readme
--------------
# V 2.00
New feature(s):
* Support for NetStandard > 1.3
* Support for Net.Core > 1.0
* Compatible for Net > 2.0
* Built for: 2.0, 3.0, 3.5, 4.0, 4.5, NetStandard 1.3
* All: introduce: HasSameValueAs(x) that perform comparison using 'operator==' instead of 'Equals'.
* All: introduce: HasAValueDifferentFrom(x) that perform comparison using 'operator!=' instead of '!Equals'.
* Streams: introduce HasSameSequenceOfBytesAs() check.
* Numbers: introduce IsPositiveOrZero() check.
* Numbers: introduce IsNegativeOrZero() check.
* FloatingNumbers (float, double): introduce IsCloseTo(expected, within) check for estimated value.
* Exception: introduce the DueTo<InnerException> as an extension to Throws<Exception>. It verifies that the checked exception was triggered by a specific exception. This is done by scanning the 'innerException' chain until the expected type is identified. Further checking is done on the inner exception.
* Exception: introduce WithProperties( expression, expectedValue) to check the value of any exception members, thanks to a selector expression.
* IEnumerable: introduce HasElementAt(int index) which checks for an item as a specific index. Furthermore, this item can be checked as well thanks to 'Which'. E.g: Check.That(_collection).HasElementAt(3).Which.IsEqualTo("foo").
* IEnumerable: introduce HasFirstElement() which checks for the first item. Furthermore, this item can be checked as well thanks to 'Which'. E.g: Check.That(_collection).HasFirstElement().Which.IsEqualTo("foo").
* IEnumerable: introduce HasLastElement() which checks for the last item. Furthermore, this item can be checked as well thanks to 'Which'. E.g: Check.That(_collection).HasLastElement().Which.IsEqualTo("foo").
* IEnumerable: introduce HasOneElementOnly() which checks for the first and single item. Furthermore, this item can be checked as well thanks to 'Which'. E.g: Check.That(_collection).HasOneElementOnly().Which.IsEqualTo("foo").
* IEnumerable: introduce HasElementThatMatches( bool predicate()) which checks that an enumerable has at least on item matching the given predicate. You can use 'Which' to check further this item. E.g.: Check.That(_collection).HasItemThatMatches((_) => _.StartWith("foo")).Which.IsEqualTo("foobar").
* IDictionary<K,V>: now explicitly supported.
* IDictionary<K,V>: introduce ContainsEntry<K, V>(K key, V value) which checks that a dictionary contains a specific value for a given key.
* Hashtable: now explicitly supported.

Change(s):
* IEnumerable: improved description within error messages: partial dump around first difference for large sets
* IDictionnary: no longer supported. Hashtable is supported instead
* Numbers: introduce IsStrictlyPositive() as a substitute for IsPositive() which is now obsolete.
* Numbers: introduce IsStrictlyNegative() as a substitute for IsNegative() which is now obsolete.
* Numbers: introduce IsStrictlyGreaterThan() as a substitute for IsGreaterThan() which is now obsolete.
* Numbers: introduce IsStrictlyLessThan() as a substitute for IsLessThan() which is now obsolete.
* Floating Numbers: introduce IsCloseTo() to check if a number is close to another one.
* Check.ThatCode(...).Throws<T>() now requires T to be an exception. This restriction ensures only Exceptions are proposed in autocompletion.
* Improve error messages (consistency and relevance).
* Strings: generate specific error message using IsEqualTo() when the actual string is empty
* Strings: generate specific error message using IsEqualTo() when the expected string is empty
* Strings: provides part of string where first difference occurs even when strings have different lengths
* Objects: IsSameReferenceAs supersede IsSameReferenceThan (now flagged as obsolete)
* Objects: Dump hashcodes only when NFluent cannot highlight difference.
* Check.That(Action) can no longer be used (error, obsolete)
* Check.That(Func<T>) can no longer be used (error, obsolete)
* Simplify the way you can extend NFluent by adding your own checks. Now, you can call: var checker = ExtensibilityHelper.ExtractChecker(check);
  at the beginning of your check extension method, and then rely on its ExecuteCheck() or BuildMessage() helper methods to do the job. Note: the Checker is part of the NFluent.Extensibility namespace.
* Reviewing of public elements: Some classes are no longer public. They should never have been in the first case.
* Signature of ILambdaExceptionCheck has been updated to refer the checked exception type (instead of RunTrace). This is a breaking change for edge cases, that will impact your extension method on exceptions, if any; it can also impact your tests if you use the explicit signature.

Bug Fixe(s):
* Fix the inversion between expected and actual error message for the .WithMessage checks on exception.
* Fix the issue with null value on Check.That(...).IsBefore(...)
* HasFieldsWithSameValues now recurse along the hierarchy class (Fix for #141)
* Fix stack overflow triggered by HasFieldsWithSameValues() on object with reference loop (#148)
* Properly escaped strings when generating error messages.
* GitHub issues: #124, #133, #141, #148, #153, #154, #156, #159, #164, #165, #167, #174, #177, #178, #179, #187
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
