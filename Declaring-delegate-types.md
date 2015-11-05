You can declare UE delegate types by extending one of the following classes:
- `Event`
- `Delegate`
- `MulticastDelegate`
- `DynamicDelegate`
- `DynamicMulticastDelegate`

The type parameter is the function signature of the delegate, e.g.:
```haxe
class FMyCustomEvent extends unreal.DynamicMulticastDelegate<Int->Int->Void> {}
```

To specify that the bound functions for the delegate should be `const`, use `:thisConst` metadata:
```haxe
// only binds to C++ functions with the signature "void foo() const"
@:thisConst class FConstNotify extends unreal.Delegate<Void->Void> {}
```

For DynamicMulticastDelegates that can be bound in Blueprints, you can use `:ueParamName` to specify the name of each argument as it will appear in Blueprints. If not specified, a default name will be chosen:
```haxe
// ueParamNames are applied in the same order as the arguments
@:ueParamName("Instigator") @:ueParamName("DamageCauser") @:ueParamName("DamageDealt")
class FDiedEvent extends unreal.DynamicMulticastDelegate<APawn->AActor->Int->Void> {}

@:uclass class ACharacter extends AActor {
  // can be bound to in blueprints with parameter names
  @:uproperty(BlueprintAssignable, Category=Pawn)
  FDiedEvent DiedEvent;
}
```

