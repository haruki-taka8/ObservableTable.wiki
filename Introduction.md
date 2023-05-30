## What is ObservableTable
ObservableTable is a 2D data structure. It is meant to be bound to a WPF DataGrid or other UI elements but can also be used independently.

It supports basic editing. Modifying rows, columns, and cells is made possible with public methods. There are also some auxiliary methods, such as renaming and reordering. In total, ObservableTable exposes a total of 18 public methods (as of late May 18), of which three are constructors. Methods involving multiple rows/columns/cells come with different parameter sets (IEnumerable vs. params) to suit consumers' needs. 

An outstanding feature of ObservableTable is its support for undo and redo. All modifications done to a Table through public methods (except constructors) are reversible with `Undo()` and `Redo()`. The library does not limit the number of undo's/redo's stored. The number of operations storable is constrained by platform and memory availability.

Internal testing shows that ObservableTable is adequately performant despite large data sets. It is capable of importing, editing, and exporting tables of size over 140,000 cells within milliseconds.


## Why (not) ObservableTable
Take [RowsSharp](https://github.com/haruki-taka8/rowsSharp/) as an example use case.

Use an ObservableTable when
* data is meant to be bound to a UI element
* INotifyPropertyChanged/INotifyCollectionChanged is required
* undo/redo is required


Don't use an ObservableTable when
* evaluating expressions inside cells is required
* the number of columns is fixed (prefer a [DataTable](https://learn.microsoft.com/en-us/dotnet/api/system.data.datatable?view=net-7.0))
