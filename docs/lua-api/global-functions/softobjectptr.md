# SoftObjectPtr

The `SoftObjectPtr` function is used to create a `TSoftObjectPtr` object from a `string`.

Needed when you have to set a SoftObjectProperty using the path of a known UObject without loading it, or as a replacement for StaticFindObject and LoadAsset for a known path.

## Parameters (overload #1)

This creates a new `TSoftObjectPtr` object based on the supplied string.

 # | Type     | Information 
---|----------|-------------
 1 | string   | The path of the pointer

## Return Value

 # | Type  | Information 
---|-------|-------------
 1 | TSoftObjectPtr | TSoftObjectPtr object that points to the path passed as a `string`