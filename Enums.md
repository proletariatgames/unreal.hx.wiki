# Declaring C++ Enums externs
On your `/Externs` folder, it's possible to define extern C++ enums. Since there are numerous ways to define an enum, one must look at the enum definition and determine some properties.

```c++
namespace SomeNamespace {
  enum Value {
    One, Two, Three
  };
}
```

The above enum would be translated like:
```haxe
@:glueCppIncludes("path/to/enum/header.h")
@:uname("SomeNamespace.Value")
@:uextern extern enum MyHaxeName {
  One;
  Two;
  Three;
}
```

Haxe will be smart enough to determine that it needs to use a namespace on these cases.

If the enum is a C++11 `enum class`:
```c++
namespace AnotherNamespace {
  enum class MyEnum : uint8 {
    One, Two, Three
  }
};
```

Then the metadata `@:class` must be included:
```haxe
@:glueCppIncludes("path/to/enum/header.h")
@:uname("AnotherNamespace.MyEnum")
@:uextern @:class extern enum MyEnum {
  One;
  Two;
  Three;
}
```