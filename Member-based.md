NFluent allows to perform checks using specific fields/properties from the _sut_. It simplifies several testing scenarii such as DTO testing. Or typeless TDD.

# Considering
**Considering()** allows you to specify which members should be evaluated/considered for the check. It will be followed by one or more member selectors.
```csharp
Check.That(sut).Considering()...
```

## Public