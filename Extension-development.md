## Function list

### Function

> DESCRIPTION<br />
> blah

**Parameters**

|name|type|description|
|---|---|---|
|paramName|param type|param description|

**Example Implementation:**
```swift
public func respond(action: String, parameters: [String: Any]) -> Bool {
    if action == "funcName" {
        if let paramName = parameters["paramName"] as? String {
            // Do something
        }
    }

    return true
}
```

> To update this page run `swift generate.swift` from the ... repo
> Last update: 28-OCT-2022