# Writing your own checks
You can write your own checks, either to add checks to already supported classes or to add checks to your own classes.

## General Signature
Checks must follow a set of rules. W
1. It must be an extension method to the _ICheck<TheClass>_ interface.
2. Return type must be _ICheckLink<ICheck<TheClass>>_.