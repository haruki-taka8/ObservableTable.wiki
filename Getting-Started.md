## Installation
The class library is available at the [releases](https://github.com/haruki-taka8/ObservableTable/releases) page. Alternatively, you can opt to compile ObservableTable yourself. The official binaries are built in Visual Studio 2022 using the "release" configuration.

Upon downloading the library, follow these steps:
- Right-click your project
- Press `Add`
- Press `Project Reference`
- Press `Browse`
- Import the downloaded DLL file.


## Initializing an ObservableTable
#### From Scratch
1. Initializing an empty ObservableTable
```csharp
ObservableTable<T> table = new();
```

2. Initializing an ObservableTable with existing headers and records
```csharp
ObservableTable<T> table = new(headers, records);
```

#### From a CSV file
```csharp
ObservableTable<T> table = Importer.FromFilePath(path);
```
