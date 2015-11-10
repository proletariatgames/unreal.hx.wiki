## Creating a TArray in Haxe

Creating a TArray is really simple:

```haxe 
var playerList:TArray<APlayerController> = TArray.create();
```

## Using a Tarray
Tarrays work pretty much like Haxe arrays now.
You can access them like 
```haxe
arr[i] 
```
and you can set like 
```haxe
arr[i]=10
```

You can now iterate through Tarrays with foreach loops
for(player in playerList) {

}

## Function usage:
We've implemented functions for TArray with haxe syntax,so use playerList.push(player) (rather then playerList.Push(player))

You can check out TArray.hx to see what is currently implemented from UE4 and for several new helpful functions like toArray and mapToArray.

