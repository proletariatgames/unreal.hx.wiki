#Defining in Haxe
You can create a ustruct in Haxe by extending UnrealStruct:
```haxe
class FHaxeStruct extends unreal.UnrealStruct
{
  @:uproperty
  public var name:FString;
  @:uproperty
  public var fname:FName;
}

// Use the static create() function instead of operator new:
var f = FHaxeStruct.create(); 
```

Alternatively, you can extend `:uextern` ustructs that were defined in C++.
 
Limitations:
- Only `:uproperty` member variables are supported.
- Constructors are not currently supported.
- Member functions cannot be exposed to C++. `:uexpose` does nothing.
- Default values for uproperties are not currently supported.

# Declaring C++-defined ustructs

Declaring an extern ustruct is similar to declaring any extern class. Simply add the `:ustruct` metadata to indicate that it is a ustruct and thus can be extended by Haxe classes.

```haxe
@:umodule("MyModule")
@:glueCppIncludes("MyStruct.h")
@:uextern @:ustruct extern class FMyStruct {
  public var f:Float32;
  public var d:Float64;
  public var i32:Int32;
}
```
