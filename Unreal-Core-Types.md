Unreal provides some core APIs for types like `String`, `Array`, `Map`, etc that mirror in some degree the functionality of Haxe types. Most of them aren't automatically converted to Haxe types, but there is effort to make this conversion happen as easily as possible

## FString, FText and FName

The three String types in Unreal are normal Haxe wrappers - like any other Struct wrapper in ue4hx. As such, there is no special handling on the ue4hx internals for them.
However, to make usage easier, these classes are actually [Haxe abstracts](http://haxe.org/manual/types-abstract.html) whose underlying types are the actual wrappers.
These abstracts add some extra functionality that allow automatic conversion to and from normal Haxe Strings.

### Conversion

From     |  To       | Expression
---------|-----------|-------------
`FString`|`String`   | `myFstring.toString()`
`FText`  |`String`   | `myFtext.toString()`
`FName`  |`String`   | `myFname.toString()`
`String` |`FString`  | `new FString(myString)`*
`String` |`FText`    | `new FText(myString)`*
`String` |`FName`    | `new FName(myString)`*

`*` - These conversions can be done automatically if the types are correctly typed

> Warning: Since these types aren't really `String`, you must be careful when setting them via
> reflection. The automatic conversion only work at compile-time, so one must manually create 
> an instance of either `FString, FText or FName` before setting them
> e.g. `Reflect.setProperty(myObject, "myFStringField", new FString("Some text here"))`


