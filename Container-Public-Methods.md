## Column\<T>

Represents a column with only a header
```csharp
public Column(T header)
```

Represents a column with both a header and the cell content of the column
```csharp
public Column(T header, IList<T?> values)
```

<br>

## Row\<T>

Represents an empty row
```csharp
public Row()
```

Represents a row and the cell content of the row
```csharp
public Row(IList<T?> values)
```

<br>

## Cell\<T>

Represents a cell of `ObservableTable[rowIndex][columnIndex]` having a value of `value`
```csharp
public Cell(int rowIndex, int columnIndex, T? value)
```
