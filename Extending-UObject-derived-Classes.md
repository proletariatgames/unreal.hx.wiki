UE4Haxe allows you to extend any UObject-derived class (uextension). The syntax is very straight-forward:

```haxe
package myPackage;

class AMyActor extends unreal.AActor {
}
```

The following metadatas can be applied at class-level:

 * `@:uname("ActualName")` - exports the uextension class with the selected name. Useful for getting rid of Unreal's prefixes if you'd like

You can define any Haxe type, property or function inside a uextension class. Only the functions that have either `@:ufunction` or `@:uexpose` metadata, and the properties that have either `@:uproperty` or `@:uexpose` metadata will be exported to Unreal. These properties and functions will need to follow the type restrictions that apply to [externs](Extern-definitions#supported-types).