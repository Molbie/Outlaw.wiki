Enums are automatically supported as long as they conform to `RawRepresentable`. There is no need to worry about adding additional protocols to your enum.

## Example
```swift
enum DayOfWeek: Int {
    case sunday
    case monday
    case tuesday
    case wednesday
    case thursday
    case friday
    case saturday
}

let today: DayOfWeek = try json.value(for: "today")
```


