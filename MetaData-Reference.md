* `@:noCopy` - don't generate a copy constructor for this class/struct in C++. Good for when the external C++ copy constructor is protected so cannot be called by glue.
* `@:noEquals` - don't generate an assignment operator for this class/struct in C++. Good for when the external C++ assignment operator is protected so cannot be called by glue.
* `@:thisCont` - the following member function is treated as `const` in C++.
* `@:uexpose` - the following data member or member function should be exposed to C++. This is not required for `@:uproperty` nor `@:ufunction` since those are automatically exposed to C++.
* `@:uextern` - used before an `extern class` definition to indicate that the class is defined in C++
* `@:uParamName` - used exclusively before Delegate class definitions to indicate the parameter names that will go with the types in the Delegate definition. See [Declaring delegate types](wiki/Declaring delegate types).
