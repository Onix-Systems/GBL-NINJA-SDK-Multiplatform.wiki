# Java Library
Core Java implementation for parsing and creating GBL files. Full-featured with advanced container management and JSON serialization support.

## Installation

### Gradle
```gradle
dependencies {
    implementation files('libs/gbl-ninja-java.jar')
}
```

### Maven
```xml
<dependency>
    <groupId>com.gbl.ninja</groupId>
    <artifactId>gbl-ninja-java</artifactId>
    <version>1.0.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/libs/gbl-ninja-java.jar</systemPath>
</dependency>
```

## Usage

### Parse GBL File
```java
import com.gbl.ninja.Gbl;
import com.gbl.ninja.results.ParseResult;
import com.gbl.ninja.results.ParseSuccess;
import com.gbl.ninja.results.ParseFatal;

Gbl parser = new Gbl();
ParseResult result = parser.parseByteArray(gblFileBytes);

if (result instanceof ParseSuccess) {
    ParseSuccess success = (ParseSuccess) result;
    System.out.println("Parsed " + success.getResultList().size() + " tags");
    // Process tags
    success.getResultList().forEach(tag -> {
        System.out.println("Tag type: " + tag.getType());
    });
} else if (result instanceof ParseFatal) {
    ParseFatal fatal = (ParseFatal) result;
    System.out.println("Parse error: " + fatal.getError());
}
```

### Create GBL File
```java
import com.gbl.ninja.Gbl.GblBuilder;

GblBuilder builder = GblBuilder.create()
    .application(32L, 0x10000L)  // type, version
    .prog(0x1000L, firmwareData); // flashStartAddress, data

byte[] gblBytes = builder.buildToByteArray();
```

### Advanced Usage
```java
// Parse from file
ParseResult fileResult = parser.parseFile("firmware.gbl");

// Parse from InputStream
try (FileInputStream fis = new FileInputStream("firmware.gbl")) {
    ParseResult streamResult = parser.parseInputStream(fis);
}

// Builder with multiple tags
GblBuilder advancedBuilder = GblBuilder.create()
    .application(32L, 0x10000L)
    .prog(0x1000L, applicationData)
    .bootloader(0x0L, bootloaderData)
    .metadata("version", "1.2.3")
    .end();

// Build to file
advancedBuilder.buildToFile("output.gbl");
```

### Error Handling
```java
try {
    ParseResult result = parser.parseByteArray(gblBytes);
    
    switch (result.getType()) {
        case SUCCESS:
            ParseSuccess success = (ParseSuccess) result;
            processGblTags(success.getResultList());
            break;
            
        case FATAL:
            ParseFatal fatal = (ParseFatal) result;
            handleError(fatal.getError(), fatal.getErrorCode());
            break;
            
        default:
            throw new IllegalStateException("Unknown result type");
    }
} catch (Exception e) {
    System.err.println("Unexpected error: " + e.getMessage());
}
```

### JSON Serialization
```java
import com.gbl.ninja.serialization.JsonSerializer;

// Serialize parsed GBL to JSON
ParseSuccess success = (ParseSuccess) parser.parseByteArray(gblBytes);
String json = JsonSerializer.toJson(success.getResultList());

// Deserialize from JSON
List<GblTag> tags = JsonSerializer.fromJson(json);
```

## Features
- Full parsing and creation capabilities
- Advanced container management  
- JSON serialization support
- Thread-safe operations
- Comprehensive error handling
- Stream and file I/O support
- Builder pattern for GBL creation
- Type-safe tag handling

## API Overview

### Core Classes
- `Gbl` - Main parser class
- `GblBuilder` - Fluent builder for creating GBL files
- `ParseResult` - Result wrapper for parsing operations
- `GblTag` - Represents individual GBL tags

### Tag Types
- Application tags
- Bootloader tags  
- Program data tags
- Metadata tags
- Security tags
- End tags

### Supported Operations
- Parse existing GBL files
- Create new GBL files
- Modify existing files
- Validate CRC checksums
- Handle compression (LZ4, LZMA)
- Process security features (ECDSA, encryption)