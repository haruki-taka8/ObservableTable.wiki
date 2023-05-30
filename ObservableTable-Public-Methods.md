## Constructors
Initialize a new ObservableTable with no column headers and no records (rows).
```csharp
public ObservableTable<T>()
```

<br>

Initialize a new ObservableTable with the given column headers and records.
```csharp
public ObservableTable(IEnumerable<T> headers, IEnumerable<IList<T?>> records)
```
```csharp
public ObservableTable(IEnumerable<T> headers, params IList<T?>[] records)
```

<br>

## Events
While technically not a method, ObservableTable offers the following event:
```csharp
public event EventHandler? TableModified
```
It is triggered after any of the following methods are invoked. Event arguments are not implemented currently.

<br>

## Rows
Rows can be accessed by `ObservableTable.Records[index]`. **Only** modify rows with the following methods.

#### Insert Rows
Insert `rows` after position `index`.
```csharp
public void InsertRow(int index, IEnumerable<IList<T?>> rows)
```
```csharp
public void InsertRow(int index, params IList<T?>[] rows)
```

<br>

#### Remove `rows`
```csharp
public void RemoveRow(IEnumerable<ObservableCollection<T?>> rows)
```
```csharp
public void RemoveRow(params ObservableCollection<T?>[] rows)
```

<br>

#### Move a row
Move row `oldIndex` to `newIndex`
```csharp
public void ReorderRow(int oldIndex, int newIndex)
```

<br>

## Columns
Columns cannot be accessed directly. **Only** modify columns with the following methods.

#### Insert columns
Insert `columns` after `index`
```csharp
public void InsertColumn(int index, params Column<T>[] columns)
```
```csharp
public void InsertColumn(int index, IEnumerable<Column<T>> columns)
```

<br>

#### Remove `columns`
```csharp
public void RemoveColumn(IEnumerable<T> headers)
```
```csharp
public void RemoveColumn(params T[] headers)
```

<br>

#### Move a column
Move column `oldIndex` to `newIndex`
```csharp
public void ReorderColumn(int oldIndex, int newIndex)
```

<br>

#### Rename a column
Rename column `index` to `header`
```csharp
public void RenameColumn(int index, T header)
```

<br>

## Cells
Cells can be accessed directly by `ObservableTable.Records[row][column]`.

#### Set cell content
```csharp
public void SetCell(IEnumerable<Cell<T>> cells)
```
```csharp
public void SetCell(params Cell<T>[] cells)
```

It is also possible to change the cell content by
```
ObservableTable.Records[row][column] = <new content>;
```
However, it is recommended that the `SetCell` methods be prioritized. Use the assignment statement for external code that you do not maintain exclusively (e.g. a DataGrid).

<br>

## History

#### Undo/Redo
```csharp
public void Undo()
```
```csharp
public void Redo()
```
Undo/redo the previous transaction. Rows and columns added through the constructor cannot be undone/redone. If the initial records must be undo-able, obtain a new instance of ObservableTable using the empty constructor, then manually invoke the [`InsertColumns`](#Insertcolumns) and [`InsertRows`](#Insertrows) methods.

ObservableTable exposes two properties, `undoCount` and `redoCount`, that shows how many operations can be undone/redone.