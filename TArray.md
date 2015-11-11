## Creating a TArray in Haxe

Creating a TArray is really simple:

```haxe 
var playerList:TArray<APlayerController> = TArray.create();
```

As with any templated function call, you can also use `unreal.TypeParam` to help typing:
```haxe
var playerList = TArray.create(new unreal.TypeParam<APlayerController>());
```

Note that `unreal.TypeParam` is a dummy type that only helps with typing. It doesn't allocate a new type and has the exact same performance as typing like above

## Using a TArray
TArrays work pretty much like Haxe arrays now.
You can access them like 
```haxe
arr[i] 
```
and you can set like 
```haxe
arr[i]=10
```

You can now iterate through Tarrays with foreach loops
```haxe
for(player in playerList) {}
```

## Function usage:
We've implemented functions for TArray with haxe syntax,so use 
```haxe
playerList.push(player)
```
rather then 
```haxe
playerList.Push(player))
```

You can check out TArray.hx to see what is currently implemented from UE4 and for several new helpful functions like toArray and mapToArray.

