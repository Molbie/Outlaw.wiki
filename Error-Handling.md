## Errors or No Errors?
`Outlaw` is designed to only throw errors for non-optionals.  

### With Errors
```swift
do {
     let bool: Bool = try json.value(for: "bool")
}
catch {
     print(error)
}
```

### No Errors
```swift
let bool: Bool? = json.value(for: "bool")
```

## Types of Errors
`typeMismatch(expected:actual:)`  
The typeMismatch error is the base error which occurs when trying to convert the found data type into the data type you are wanting.

### Extractable Errors
`keyNotFound(key:)`  
This error is thrown when you are trying to extract a value, for a specified key, and it doesn't exist in the data.

`nullValueWithKey(key:)`  
This error is thrown when you are trying to extract a value, for a specified key, and the data found is of type `NSNull`.

`typeMismatchWithKey(key:expected:actual:)`  
This error is the same as `typeMismatch` except `Outlaw` is aware of which key you are trying to use when extracting data.

### IndexExtractable Errors
`indexNotFound(index:)`  
This error is thrown when you are trying to extract a value, for a specified index, and it doesn't exist in the data.

`nullValueWithIndex(index:)`  
This error is thrown when you are trying to extract a value, for a specified index, and the data found is of type `NSNull`.

`typeMismatchWithIndex(index:expected:actual:)`  
This error is the same as `typeMismatch` except `Outlaw` is aware of which index you are trying to use when extracting data.
