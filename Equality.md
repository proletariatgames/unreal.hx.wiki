Since all Haxe types are wrappers to the Unreal objects, using Haxe `==` may be unexpected in some cases.

For example, take the following example:

```haxe
var someArray:TArray<UObject> = getSomeNonEmptyTArray();
trace(someArray[0] == someArray[0]); // false in most cases
```

This is due to the fact that each time you access the array, Haxe needs to allocate a new wrapper, and so the two objects are different even though they point to the same Unreal object.

To work around this, there are some helpers inside the `unreal.CoreAPI` module. It is advised that it is used through static extensions with [using](http://haxe.org/manual/lf-static-extension.html).

The following methods are exposed to help with equality:

## CoreAPI.pointerEquals
Physical equality. Tells whether object `a` wraps the same address as `b`

```haxe
CoreAPI.pointerEquals(someArray[0], someArray[0]);
// or if you're `using unreal.CoreAPI`
someArray[0].pointerEquals(someAray[0]);
```

## CoreAPI.equals
Structural equality. First checks for physical equality, and for non-uobject types, it uses C++'s `operator ==` if available.

Sometimes you may want to make a type not use its `operator ==` even if it is available - you can add the `@:noEquals` metadata to the pre-baked extern