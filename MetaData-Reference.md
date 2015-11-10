* `@:glueCppIncludes("foo.h"[, "bar.h"])` - used before a `@:uextern` external class declaration to indicate that `"foo.h"` (and additional optional files separated by commas) are required for the class to compile. These headers will be included in generated glue.
* `@:noCopy` - don't generate a copy constructor for this class/struct in C++. Good for when the external C++ copy constructor is protected so cannot be called by glue.
* `@:noEquals` - don't generate an assignment operator for this class/struct in C++. Good for when the external C++ assignment operator is protected so cannot be called by glue.
* `@:thisCont` - the following member function is treated as `const` in C++.
* `@:uclass` - used before a class declaration to indicate that the class should be exposed as a UE4 UCLASS()
* `@:uenum` - used to declare unreal enums. See [Enums](Enums).
* `@:uexpose` - the following data member or member function should be exposed to C++. This is not required for `@:uproperty` nor `@:ufunction` since those are automatically exposed to C++.
* `@:uextern` - used before an `extern class` declaration to indicate that the class is defined in C++
* `@:uParamName` - used exclusively before Delegate class definitions to indicate the parameter names that will go with the types in the Delegate definition. See [Declaring delegate types](Declaring-delegate-types).
* `@:ustruct` - used before a `@:uextern` class declaration to indicate that the external class is a UE4 `USTRUCT()` rather than a `UCLASS()`. 
