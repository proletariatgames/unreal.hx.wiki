In order to use external code that is defined on UE4, you must provide the C++ definition to it. UE4Haxe covers already a good part of the API in externs - thanks to the Extern Generator project - which generates all `UFUNCTION` and `UPROPERTY` members for `UCLASS`, `USTRUCT` and `UENUM` definitions.

This doesn't cover all of it - specially if you need a specific API that is not available for blueprints. So you can add more definitions to it when needed

## Extern Baker

The Haxe compilation happens in two steps: First, it _bakes_ all the externs that are defined in `YourProject/Haxe/Externs` and `YourProject/Plugins/UE4Haxe/Haxe/Externs` into actual Haxe wrappers, and then actually compiles your custom classes definitions (anything that is inside `Haxe/Static`).

This allows for extern code definitions to be very expressive and slim. Any `.hx` file put into the `Haxe/Externs` folder will be processed by the extern baker, which in turn will generate code into the `Haxe/Generated` folder.

## Basics

Any extern class/enum/struct may contain the following metadatas:
 * `@:uextern` - Tells the Extern Baker that this class is an unreal extern. _Required_
 * `@:glueCppIncludes("path/to/header.h"[,"path/to/another/header.h",...])` - Specifies which headers in UE-land define the type that is being extern. _Required_
 * `@:umodule` - Tells Haxe's build system which module this extern is defined. The build system will then pick this up when adding module dependencies. _Optional_
 * `@:uname` - Allows to extern a class with a different name than in Unreal. Useful for example for taking off Unreal's prefixes from the Haxe classes. _Optional_ - the same name as the class (without the package) is assumed if no `@:uname` meta is present

### UObject-derived externs


UObject example:
```haxe
// this file is at Haxe/Externs/somePackage/AMyObject.hx
package somePackage;

@:glueCppIncludes("path/to/some/header.h")
@:uextern extern class AMyObject extends unreal.AActor // this could be any subclass of UObject
{
  public var someProperty : unreal.UObject;
  public function someFunction() : unreal.Int32;
}
```

### Other classes/structs that are not derived from UObjects

The syntax for externing a non-`UObject`-derived class is the same as `UObject` derived. The Extern Baker will know which kind of extern it is by looking at the superclass:

```haxe
// this file is at Haxe/Externs/somePackage/FMyStruct.hx
package somePackage;

@:glueCppIncludes("path/to/some/header.h")
@:uextern extern class FMyStruct // this could actually extend other structs
{
  // definition goes here
}
```

You can define basically any struct/class that is used by unreal - this is not limited only to USTRUCTs

For information on how to create your own USTRUCTs, see [UStructs](UStructs)

### UENUM externs

See [Enums](Enums)


## Supported types

Not all Haxe types are supported when declaring externs. Only basic types, or other `@:uextern` classes/enums are supported. There are also some special types that are supported by UE4Haxe:

### Basic types

In the `unreal` package (at `PluginFolder/Haxe/Static/unreal`), there are external definitions for all basic types:

Unreal type | Haxe Type
------------|-------------------------
`int8`      | `unreal.Int8`
`uint8`     | `unreal.UInt8`
`int16`     | `unreal.Int16`
`uint16`    | `unreal.UInt16`
`int32`     | `unreal.Int32` or `Int`
`uint32`    | `unreal.FakeUInt32`*
`int64`     | `unreal.Int64`
`uint64`    | `unreal.FakeUInt64`*
`float`     | `unreal.Float32`
`double`    | `unreal.Float64` or `Float`

`*` - Some unsigned types are not fully supported by hxcpp. For this reason, the signed version is used but they are still generated as unsigned on the glue part

### UObject types

Any `@:uextern` uobject can be used as a type inside externs. They will always be generated as a pointer to the type - as `UObject`-derived types always need to be accessed as pointers

### Non-UObject types

Any `@:uextern` non-uobject can also be used as a type inside externs. By default, they will be expected to be used by value (i.e. not as a pointer or reference). You can use the following ownership modifiers:

C++ type                 | Haxe type
-------------------------|------------------
`MyStruct` (no modifier) | `MyStruct`
`MyStruct&`              | `unreal.PRef<MyStruct>`
`const MyStruct`         | `Const<MyStruct>`
`const MyStruct&`        | `Const<unreal.PRef<MyStruct>>`
`MyStruct *`             | See below

#### Pointers to Non-UObjects

When dealing with pointers to non-uobjects, one can use either `unreal.PHaxeCreated<>` or `unreal.PExternal<>` as the ownership modifier. `PHaxeCreated` should be used when it is our responsibility to call `delete` on it - for example when the type was created through the `new` function; Otherwise `PExternal` should be used.
When a `PHaxeCreated` instance is garbage collected, it will call `delete` on the wrapped UE instance

### "Special" types