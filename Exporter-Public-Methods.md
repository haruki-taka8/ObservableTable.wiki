`hasHeader` has the following effects for all three methods below:

| HasHeader | Behavior |
| --------- | -------- |
| True      | Headers are included in the enumerable. |
| False     | Headers are skipped. |

---

#### Convert to IEnumerable<string>
```csharp
public static IEnumerable<string> ToIEnumerable(ObservableTable<string> table, bool hasHeader)
```

<br>

#### Convert to string
```csharp
public static string ToCsvString(ObservableTable<string> table, bool hasHeader = true)
```
This method returns a multiline string delimited by `Environment.ReadLine`.

<br>

#### Export to a File
```csharp
public static void ToFile(string path, ObservableTable<string> table, bool hasHeader = true)
```