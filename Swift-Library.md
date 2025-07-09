# Swift Library

Swift port with basic support for parsing, creating, and modifying GBL files. SwiftPM-compatible for Apple platform development.

## Installation

### Swift Package Manager
```swift
.package(url: "https://github.com/Onix-Systems/GBL-NINJA-SDK-Multiplatform", branch: "main")
```

### Package.swift
```swift
dependencies: [
    .package(url: "https://github.com/Onix-Systems/GBL-NINJA-SDK-Multiplatform", branch: "main")
],
targets: [
    .target(
        name: "YourTarget",
        dependencies: ["GblNinja"]
    )
]
```

## Usage

### Parse GBL File
```swift
import Gbl

let gbl = Gbl()
let data: Data = ... // Load GBL file

let result = gbl.parseByteArray(data)
switch result {
case .success(let tags):
    print("Parsed \(tags.count) tags")
    // Process tags
case .fatal(let error):
    print("Error: \(error?.localizedDescription ?? "unknown")")
}
```

### Create GBL File
```swift
let builder = Gbl.GblBuilder.create()
    .application(type: 32, version: 0x10000)
    .prog(flashStartAddress: 0x1000, data: firmwareData)

let newFile = builder.buildToByteArray()
```

### Load from Bundle
```swift
if let path = Bundle.main.path(forResource: "firmware", ofType: "gbl"),
   let data = NSData(contentsOfFile: path) as Data? {
    let result = gbl.parseByteArray(data)
    // Process result
}
```

## Features

- Native Swift implementation
- iOS/macOS compatibility
- SwiftPM integration
- Basic parsing and creation support
- Memory efficient