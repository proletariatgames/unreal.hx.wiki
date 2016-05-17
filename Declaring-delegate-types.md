> *This document describes the latest version that is on master (Haxe 3.3). For older versions (haxe 3.2 or Unreal 4.9), check the page wiki history*

You can declare UE delegate types by creating a typedef to one of the following classes:
- `Event`
- `Delegate`
- `MulticastDelegate`
- `DynamicDelegate`
- `DynamicMulticastDelegate`

The first type parameter should refer to the typedef itself - so that the name and metadata can be found. The second type parameter is the function signature of the delegate, e.g.:
```haxe
typedef FMyCustomEvent = unreal.DynamicMulticastDelegate<FMyCustomEvent, Int->Int->Void>;
```

To specify that the bound functions for the delegate should be `const`, use `:thisConst` metadata:
```haxe
// only binds to C++ functions with the signature "void foo() const"
@:thisConst typedef FConstNotify = unreal.Delegate<FConstNotify, Void->Void>;
```

For DynamicMulticastDelegates that can be bound in Blueprints, you can use `:uParamName` to specify the name of each argument as it will appear in Blueprints. If not specified, a default name will be chosen:
```haxe
// uParamNames are applied in the same order as the arguments
@:uParamName("Instigator") @:uParamName("DamageCauser") @:uParamName("DamageDealt")
typedef FDiedEvent = unreal.DynamicMulticastDelegate<FDiedEvent, APawn->AActor->Int->Void>;

@:uclass class ACharacter extends AActor {
  // can be bound to in blueprints with parameter names
  @:uproperty(BlueprintAssignable, Category=Pawn)
  var DiedEvent:FDiedEvent;
}
```

