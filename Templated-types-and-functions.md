UE4Hx supports defining externs to C++ templated non-uobject types.

Their extern declaration is very simple and close to how one would declare a generic type in Haxe:

```c++
// Example C++ template
template<class T>
class TMyTemplate {
public:
  TMyTemplate() { }
};
```

Will be externed as:
```haxe
@:glueCppIncludes('path/to/include.h')
@:uextern extern class TMyTemplate<T> {
}
```

To actually be able to do something useful with this class, one probably would want to create a constructor. If you recall from the [Extern definitions](Extern-definitions) section, non-uobject constructors in ue4hx are just static functions with the `@:uname("new")` metadata - which brings us to the next section

## Templated functions

Like templated classes declarations, declaring a templated function extern is very easy:
```haxe
  @:uname("new") public static function create<T>():PHaxeCreated<TMyTemplate<T>>;
```

The [Extern baker](Extern-definitions#extern-baker) will take care of generating the function correctly.

### Calling a templated function

Unlike C++, Haxe doesn't allow you to call a templated function with an explicit type parameter; Rather, all type parameters are inferred by the call. Unfortunately not all C++ function calls can have their type parameter inferred from its arguments/return type, or this inference can become very difficult.

Because of this, the [Extern baker](Extern-definitions#extern-baker) will generate some *optional* helpers to help Haxe infer the function correctly.
These helpers are of the `unreal.TypeParam<>` type, and they are no-ops that only help typing. They are optional but do not incur in any performance loss when using them.

So suppose we want to create an instance of `TMyTemplate<int32>` from the example above. We can do it in two different ways:

```haxe
// Let haxe inference do its job
var x:TMyTemplate<unreal.Int32> = TMyTemplate.create();

// Use the TypeParam helper
var x = TMyTemplate.create(new unreal.TypeParam<unreal.Int32>());
```

### typeName metadata

Now suppose we want to create an instance of `TMyTemplate<UObject *>`:

```haxe
// Let haxe inference do its job
var x:TMyTemplate<unreal.UObject> = TMyTemplate.create();

// Use the TypeParam helper
var x = TMyTemplate.create(new unreal.TypeParam<unreal.UObject>());
```

ue4hx is smart enough to know that `uobject`-derived types are always used as pointers, not by reference, so it will add the pointer automatically.

However, in some cases we do want `uobject`-derived types to be called without a pointer. For example, on the global `NewObject<>` templated call - it needs to take the actual UObject type name instead of the expected type.

In this case, you must use the special `@:typeName` metadata:

```haxe
  @:typeName @:global public static function NewObject<T>():PExternal<T>; // PExternal indicates that the returned type is a pointer
```