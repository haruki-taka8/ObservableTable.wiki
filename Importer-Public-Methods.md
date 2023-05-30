#### Import from Path
Convert a CSV file into an `ObservableTable<string>`
```csharp
public static ObservableTable<string> FromFilePath(string path, bool hasHeader = true)
```

| HasHeader | Behavior |
| --------- | -------- |
| True      | The first row of the CSV file becomes the headers of the Table. |
| False     | The first row of the CSV file becomes the first record. Columns will receive numbered headers. |