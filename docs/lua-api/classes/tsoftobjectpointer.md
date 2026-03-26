# TSoftObjectPointer

## Inheritance
[LocalObject](./localobject.md)

## Methods

### Get()
- **Return type:** `UObject`
- **Returns:** the UObject this pointer is referring to if in memory, otherwise invalid.

### Load()
- **Return type:** `UObject`
- **Returns:** the UObject if loading is successful, otherwise invalid.

### IsValid()
- **Return type:** `bool`
- **Returns:** true if UObject is currently loaded, equivalent to `TSoftObjectPointer:Get():IsValid()`.

### ToString()
- **Return type:** `string`
- **Returns:** the path of the pointer.