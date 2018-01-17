There are some very important considerations when dealing with unreal object in Haxe.

## GC's don't mix
Unreal uses a mixed garbage collection / manual collection / shared pointers system. For types derived from UObjects, garbage collection is used; for everything else pass-by-value structs or reference to structs is mostly used, or shared pointers.
Haxe can handle pass-by-value structs and shared pointers automatically (so they are destructed when they are garbage collected by Haxe) - provided that you [mark them accordingly](Extern-definitions#pointers-to-non-uobjects). External pointers (`PPtr`) or references (`PRef`) cannot be destructed by Haxe, so care must be taken to not use an external pointer or reference that outlives its lifetime. Generally it is a good idea to use shared pointers or copy the values if you are not sure about these objects' lifetime.
Also note that uproperties and properties of native ustructs/uobjects are always accessed by getting a pointer to the member location, so their lifetime is controlled by the object/struct that contains it.

On UObject-derived types, there is no way to deal with both garbage collection systems and not run into circular reference issues that never get collected.

So instead, all UObject-derived types still need to follow the same rules as Unreal applies to them - only references that are UPROPERTY can keep an instance alive.
This means that you can end up with a Haxe UObject which is still alive, but points to a dead (already collected) `UObject`. Beware of this behavior! You can check if the underlying UObject reference is still alive by calling the Haxe `isValid` function, which can be called even if the underlying C++ object was collected already. See [weak object references](https://github.com/proletariatgames/unreal.hx/wiki/Garbage-Collection-and-pointer-ownership#weak-uobject-references) below.

### uextension classes
On Haxe classes that extend a UObject-derived class, the C++ class will keep a root reference to the Haxe object - so this ensures that while the C++ class is still alive, the Haxe object will also be alive, and that the Haxe object will only be collected after the C++ class is collected

### Weak UObject references
All Haxe UObject-derived references are weak - you can check if the underlying object is still alive. This can be done by calling `object.isValid()` on the object. If it returns false, this means that you should not call any C++ functions in this object (including haxe-defined `@:ufunction` or `@:uexpose` functions), nor access any C++ properties (including `@:uproperty` and `@:uexpose` properties) - otherwise you may crash.
Note that accessing Haxe-only properties or functions is safe - provided that you follow the other object ownership rules.