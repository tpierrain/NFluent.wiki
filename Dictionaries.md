The following checks can be used on generic dictionaries.
# What is considered as a Dictionary?
For compatibility as well as convenience, NFluent has a broad acceptance for dictionaries:
* *IDictionary* implementation (non generic).
* *IReadOnly<,>* implementations.
* *IDictionary<,>* implementations.
* *IEnumerable<,>* implementations (as of V2.7).
* *Hashtable*.

# Contents
## ContainsKey(_expectedKey_)
Checks that the _sut_ is a dictionary containing _expectedKey_ as a key; fails otherwise.

```csharp
var dico = new Dictionary<string, string>();
dico["myKey"] = "myValue";
// this check succeeds
Check.That(dico).ContainsKey("myKey");
// this check fails
Check.That(dico).ContainsKey("otherKey");
```
## ContainsPair(_expectedKey_, _expectedValue_)
Checks that the _sut_ is a dictionary containing _expectedKey_ as a key referring to _expectedValue_; fails otherwise.

```csharp
var dico = new Dictionary<string, string>();
dico["myKey"] = "myValue";
// this check succeeds
Check.That(dico).ContainsPair("myKey", "myValue");
// those checks fail
Check.That(dico).ContainsPair("otherKey", "otherValue");
Check.That(dico).ContainsPair("myKey", "otherValue");
Check.That(dico).ContainsPair("otherKey", "myValue");
```

## ContainsValue(_expectedValue_)
Checks that the _sut_ is a dictionary containing _expectedValue_ as a value; fails otherwise.

```csharp
var dico = new Dictionary<string, string>();
dico["myKey"] = "myValue";
// this check succeeds
Check.That(dico).ContainsValue("myValue");
// this check fails
Check.That(dico).ContainsValue("otherValue");
```
