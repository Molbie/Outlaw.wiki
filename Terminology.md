## Errors
[OutlawError](https://github.com/Molbie/Outlaw/blob/master/Sources/Core/OutlawError.swift) - A list of all errors that can be thrown by `Outlaw`. For a list of possible errors, see [Error Handling](https://github.com/Molbie/Outlaw/wiki/Error-Handling)  

## Types
[Value](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/Value.swift)  
This is the main protocol to be used by data types that can be extracted.

[ValueWithContext](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/ValueWithContext.swift)  
This is similar to the `Value` protocol but with the additional context parameter. The context allows for conditional extracting or it can be used to create dependent objects (i.e. Core Data).


## Extract Values using a Key (i.e. Dictionary)
[Key](https://github.com/Molbie/Outlaw/blob/master/Sources/Core/Extractable/Key.swift)  
This protocol is used to extract values using a "key" as a lookup. A `String` already conforms to this protocol and so you will probably never need to use it directly.

[Extractable](https://github.com/Molbie/Outlaw/blob/master/Sources/Core/Extractable/Extractable.swift)  
This is the main protocol used to extract values for a given `Key`. A `Dictionary` already conforms to this protocol which will provide you with several `value(for:)` methods to extract values.

[Deserializable](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/Extractable/Deserializable.swift)  
This protocol is similar to `Value` except you supply an `init(object:)` initializer with an `Extractable` parameter.

[DeserializableWithContext](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/Extractable/DeserializableWithContext.swift)  
This protocol is similar to `ValueWithContext` except you supply an `init(object:using:)` initializer with an `Extractable` parameter.

[Serializable](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/Extractable/Serializable.swift)  
This protocol is used for serializing types into an `Extractable` type.

[SerializableWithContext](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/Extractable/SerializableWithContext.swift)  
This protocol is similar to `Serializable` but you also have a context parameter. The context allows for conditional serializing or it can be used to serialize dependent objects (i.e. Core Data).

[Updatable](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/Extractable/Updatable.swift)  
This protocol is used when you already have an object and you just want to update it using an `Extractable` type.

[UpdatableWithContext](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/Extractable/UpdatableWithContext.swift)  
This protocol is similar to `Updatable` but you also have a context parameter. The context allows for conditional updating or it can be used to update dependent objects (i.e. Core Data).


## Extract Values using an Index (i.e. Array)
[Index](https://github.com/Molbie/Outlaw/blob/master/Sources/Core/IndexExtractable/Index.swift)  
This protocol is used to extract values using an "index" as a lookup. An `Int` already conforms to this protocol and so you will probably never need to use it directly.

[IndexExtractable](https://github.com/Molbie/Outlaw/blob/master/Sources/Core/IndexExtractable/IndexExtractable.swift)  
This is the main protocol used to extract values for a given `Index`. An `Array` already conforms to this protocol which will provide you with several `value(for:)` methods to extract values.

[IndexDeserializable](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/IndexExtractable/IndexDeserializable.swift)  
This protocol is similar to `Value` except you supply an `init(object:)` initializer with an `IndexExtractable` parameter.

[IndexDeserializableWithContext](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/IndexExtractable/IndexDeserializableWithContext.swift)  
This protocol is similar to `ValueWithContext` except you supply an `init(object:using:)` initializer with an `IndexExtractable` parameter.

[IndexSerializable](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/IndexExtractable/IndexSerializable.swift)  
This protocol is used for serializing types into an `IndexExtractable` type.

[IndexSerializableWithContext](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/IndexExtractable/IndexSerializableWithContext.swift)  
This protocol is similar to `IndexSerializable` but you also have a context parameter. The context allows for conditional serializing or it can be used to serialize dependent objects (i.e. Core Data).

[IndexUpdatable](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/IndexExtractable/IndexUpdatable.swift)  
This protocol is used when you already have an object and you just want to update it using an `IndexExtractable` type.

[IndexUpdatableWithContext](https://github.com/Molbie/Outlaw/blob/master/Sources/Protocols/IndexExtractable/IndexUpdatableWithContext.swift)  
This protocol is similar to `IndexUpdatable` but you also have a context parameter. The context allows for conditional updating or it can be used to update dependent objects (i.e. Core Data).


## JSON Helpers
[JSON](https://github.com/Molbie/Outlaw/blob/master/Sources/JSON/JSON.swift)  
This struct is a lightweight wrapper around `JSONSerialization` that allows you to validate, read and write JSON data.

[JSONCollection](https://github.com/Molbie/Outlaw/blob/master/Sources/JSON/JSONCollection.swift)  
This protocol provides a couple helpers to `Dictionary`, `Array` and `Set` to validate and serialize your JSON data.

[JSONSerializable](https://github.com/Molbie/Outlaw/blob/master/Sources/JSON/JSONSerializable.swift)  
This protocol is used if you would like to serialize an object into a `JSONCollection`.

