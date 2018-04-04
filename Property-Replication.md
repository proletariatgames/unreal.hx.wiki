You can replicate Actor properties in UE4Haxe using `:ureplicate`. E.g.,

```haxe
@:uproperty @:ureplicate
public var replicatedVar:Int;

@:uproperty @:ureplicate(OwnerOnly)
public var replicatedOnlyToOwner:FString;
```

Unreal only supports replication of UProperties.

If a parameter is not specified for `:ureplicate`, it is assumed the property should always replicate. Otherwise, the following values are allowed (corresponding to the Unreal C++ counterparts):
- `InitialOnly`
- `OwnerOnly`
- `SkipOwner`
- `SimulatedOnly`
- `AutonomousOnly`
- `SimulatedOrPhysics`
- `InitialOrOwner`

Alternatively, you can specify the name of a member function that should be used for custom replication, e.g.,
```haxe
@:uproperty @:ureplicate(shouldReplicateWeapon)
public var weapon:MyWeapon;
public function shouldReplicateWeapon() : Bool { .... }
```

Note: do **not** mark the custom replication function as `@:ufunction`. This will cause a duplicate definition compiler error.

This corresponds to the `COND_Custom` behavior in Unreal C++. See https://www.unrealengine.com/blog/network-tips-and-tricks for more information.

The glue generator will automatically create a C++ implementation of `GetLifetimeReplicatedProps` (as well as an implementation of `PreReplication` for custom-replicated properties). It is not necessary (or allowed) to implement these methods yourself. It will also automatically add the "Replicated" tag to the C++ `UPROPERTY` definition, making it unnecessary for you to add it to the `:uproperty` metadata.

You can have a function get called whenever the property value is changed due to replication (via Unreal's `ReplicatedUsing` functionality). Simply add a ufunction to the class with the name `onRep_<propertyName>` (`OnRep_<propertyName>` works as well):

```haxe
@:uproperty @:ureplicate(OwnerOnly)
public var hitPoints:Int;

@:ufunction
function onRep_hitPoints() : Void {
  trace('hitpoints updated!');
}
```