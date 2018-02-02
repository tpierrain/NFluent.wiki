The following checks are avaible for all implementation of _IEnumerable_ or _IEnumerable<T>_.

# HasSize
Checks that the _sut_ contains the expected number of entries.

'''csharp
var sut = new int[10];
// this check succeeds
Check.That(sut).HasSize(10);
// this check fails
Check.That(sut).HasSize(11);
```
