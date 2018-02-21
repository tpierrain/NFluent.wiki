NFluent allows to perform checks using specific fields/properties from the _sut_. It simplifies several testing scenarii such as DTO testing. Or typeless TDD.

# Considering
**Considering()** allows you to specify which members should be evaluated/considered for the check. It will be followed by one or more member selectors.
```csharp
Check.That(sut).Considering()...
```
## Visibility selector
Those keywords can be used to specify the desired members' visibility. If not specified, Considering() assumes Public visibility.

### Public
Specifies you are interested in public members. In C#, a member is considered public if it is declared as: _public_, _protected_ or _internal_.
```csharp
Check.That(sut).Considering().Public....
```
### NonPublic
Specifies you are interested in non public members. In C#, a member is considered nonpublic if it is declared as: _private_.
```csharp
Check.That(sut).Considering().NonPublic...
```
### All
Specifies you are interested in all public members, public or not.
```csharp
Check.That(sut).Considering().All...
```

## Members kind
### Fields
Specifies you are interested in _fields_.
```csharp
// specify you want to consider only public fields in the comparison
Check.That(sut).Considering().Fields.IsEqualTo(...);
// verbose syntax
Check.That(sut).Considering().Public.Fields.IsEqualTo(...);
```
### Properties
Specifies you are interested in _properties_.
```csharp
// specify you want to consider only public properties in the comparison
Check.That(sut).Considering().Properties.IsEqualTo(...);
// verbose syntax
Check.That(sut).Considering().Public.Properties.IsEqualTo(...);
```

## Other
### And
Allows to chain selection criteria.
```csharp
// specify you want to consider both public properties and fields in the comparison
Check.That(sut).Considering().Properties.And.Fields.IsEqualTo(...);
// complex selection
Check.That(sut).Considering().Public.Fields.And.Private.Properties.IsEqualTo(...);
```

### Excluding
Allows to give the name of members that must be excluded from the checks. You can use dotted name to list sub members.
```csharp
// specify you do not want some fields
Check.That(sut).Considering().Fields.Excluding("someField", "member.someOtherField").IsEqualTo(...);
```