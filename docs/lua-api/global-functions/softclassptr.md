# SoftClassPtr

The `SoftClassPtr` function is used to create a `TSoftClassPtr` object from a path, passed as a `string`.

Needed when you have to set a SoftClassProperty using the path of a known UClass without loading it, or as a replacement for StaticFindObject and LoadAsset for a known path.

## Parameters (overload #1)

This creates a new `TSoftClassPtr` object based on the supplied string.

 # | Type     | Information 
---|----------|-------------
 1 | string   | The path of the pointer

## Return Value

 # | Type  | Information 
---|-------|-------------
 1 | TSoftClassPtr | TSoftClassPtr object that points to the path passed as a `string`