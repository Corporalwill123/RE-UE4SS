# TSoftClassPointer

## Inheritance
[LocalObject](./localobject.md)

## Methods

### Get()
- **Return type:** `UClass`
- **Returns:** the UClass this pointer is referring to if in memory, otherwise invalid.

### Load()
- **Return type:** `UClass`
- **Returns:** the UClass if loading is successful, otherwise invalid.

### IsValid()
- **Return type:** `bool`
- **Returns:** true if UClass is currently loaded, equivalent to `TSoftClassPtr:Get():IsValid()`.

### ToString()
- **Return type:** `string`
- **Returns:** the path of the pointer.