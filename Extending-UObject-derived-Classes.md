UE4Haxe allows you to extend any UObject-derived class (uextension). The syntax is very straight-forward:

```haxe
package myPackage;

@:uclass
class AMyActor extends unreal.AActor {
}
```

The following metadatas can be applied at class-level:

 * `@:uname("ActualName")` - exports the uextension class with the selected name. Useful for getting rid of Unreal's prefixes if you'd like. _Optional_
 * `@:uclass` - makes Haxe generate the class as a `UCLASS` class. You can add any properties you'd like to it

You can define any Haxe type, property or function inside a uextension class. Only the functions that have either `@:ufunction` or `@:uexpose` metadata, and the properties that have either `@:uproperty` or `@:uexpose` metadata will be exported to Unreal. These properties and functions will need to follow the type restrictions that apply to [externs](Extern-definitions#supported-types).

## Metadata
### UCLASS metas
UE4Haxe supports any UCLASS meta using the `@:uclass()` syntax. Example:

```haxe
@:uclass(meta=[BlueprintSpawnableComponent])
```

### UPROPERTY metas
UE4Haxe supports any UPROPERTY meta using the `@:uproperty()` syntax. Example:

```haxe
@:uproperty(BlueprintAssignable, Category=Game)
public var someName:FName;
```

If you want to replicate actor properties, see [property replication](Property-Replication)

### UFUNCTION metas
UE4Haxe supports any UFUNCTION meta using the `@:ufunction()` syntax.

Some metadatas may require the definition of a `_Implementation` function or may not allow the function itself to be implemented. For example:

```haxe
@:ufunction(BlueprintImplementableEvent)
function test():Void; // we shouldn't provide a body to this function
```

## Referencing from C++
You can use the generated Haxe classes in C++ like you would with any C++ generated class. Haxe will name the header file as its `@:uname` without the unreal prefix. So for example `AMyClass` will become `MyClass.h`

### Extending from C++
Special caution must be taken when extending a Haxe-generated class from C++. On your class constructor, you should add `this->haxeGcRef.set(this->createHaxeWrapper());`:

```C++
UMyClass::UMyClass(const FObjectInitializer& ObjectInitializer) : Super(ObjectInitializer) {
  this->haxeGcRef.set(this->createHaxeWrapper());
}
```

This is needed to initialize the Haxe wrapper and constructor. Please note that this should only be done if the direct superclass is a Haxe-generated class