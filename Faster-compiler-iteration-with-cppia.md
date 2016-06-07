Unreal.hx is powered by Haxe's C++ target ([hxcpp](https://github.com/HaxeFoundation/hxcpp)). Because of that, compilation times aren't faster than Unreal's own compilation, and because of the glue code generated, it can be even slower.

In order to improve compilation times, unreal.hx supports cppia (pronounced *sepia*) - which is a small virtual machine built into hxcpp, and completely compatible with it. With cppia, one can extend native hxcpp types, implement native hxcpp interfaces, and do pratically anything that you could do with hxcpp. For more information about cppia, see [this presentation about it](http://www.silexlabs.org/hxcpp-state-of-the-enum-union/).
With it enabled, compilation times are greatly enhanced, and are normally just a couple of seconds.

## Setting up
Cppia is enabled by default on any unreal.hx project. When unreal.hx is installed on a new project, two directories are created on the root `/Haxe` directory: `Static` and `Script`. By default, any game code inside `Static` will be statically compiled (as C++ in hxcpp), and any code inside `Script` will be compiled by cppia - unless this is a build which is being compiled without the Unreal Editor support. This behaviour can be changed in various manners which will be explained in a later section.

When overriding uobject-derived classes, or adding/renaming @:uproperties, @:ufunctions or native C++ function overrides, you must perform a recompilation of the C++ code before the class and the new fields are available for you to use. Once you have compiled statically, you can then iterate quickly without performing a full recompilation by using the `gen-build-script.hxml` (ie by calling `haxe gen-build-script.hxml` from the command-line). If you have your editor open, the editor will watch for compilations and automatically reload the scripts.

## Limitations and remarks

* Cppia classes cannot replace already statically compiled classes. Because of this limitation, classes in `/Static` cannot reference classes in `/Script`. Classes in `/Script`, however, can reference and extend classes in `/Static`.

> Watch out that this limitation is only enforced by the Haxe compiler for source files that are in the `/Static` folder. If you add another classpaths, and a `Static` type refers to a type in that classpath, and that type makes references to a script, Haxe compilation might succeed, but the C++ compilation will fail. So beware!

* Extern types are always compiled in the static pass. This means that if you reference an extern type that wasn't referenced before, or if you reference a templated extern type whose type parameters weren't built before, you will need to perform a static compilation to make this type available to cppia

* If there has been an error while loading the cppia script, unfortunately for now all cppia errors are printed to the Unreal Editor's standard output (stdout). For this reason, you won't be able to see the error looking at the normal Unreal log. The only way to see more information about the error is to start the Unreal Editor (UE4Editor) from the command-line, by calling the executable there (`[UnrealDir]/Editor/Binaries/Win64/UE4Editor.exe` on Windows, and `[UnrealDir]/Editor/Binaries/Mac/UE4Editor.app/Contents/MacOS/UE4Editor` for Mac)

* Cppia sometimes cannot compile some code that can runs on hxcpp. If your code uses unsafe constructs (e.g. `cpp.Pointer` or accesses non-hxcpp native code, it cannot run in cppia

* Cppia is only active if it's not a standalone build. This cannot be changed for now.

* Structs or delegates will always be compiled as static

* If you add any `@:uproperty` property, or `@:ufunction` / `@:uexpose` functions, or override an unreal function, you will still need to recompile the static code

## Changing the default behaviour

You can change the default behaviour of what can be compiled as static code, and what can be compiled as a script. You can override the `getConfig` function on `HaxeModuleRules`, or provide an extra json file called `uhxconfig.local` (at the root of the project, as a sibling to your `.uproject`), with the following options:
 
 * `noStatic : true`: will compile everything - both `Static` and `Script` as a cppia module. Good for iterating on code that is already set to compile as `Static`. You can further selectively compile some classes as static - even with this flag - by adding the `@:ustatic` metadata to the class

 * `disableCppia : true`: will disable cppia and compile everything as static code. This behaviour will also always happen on non-editor builds


# Live code reloading

Unreal.hx also supports live code reloading for both static and script types. By adding the `@:live` metadata to a function of an UObject-derived type, any changes made to that function and compiled through cppia will automatically be in effect - even in play-in-editor mode