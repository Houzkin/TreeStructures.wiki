# Extension Methods

For more details, refer to the [source code](https://github.com/Houzkin/TreeStructures/tree/master/src/TreeStructuresStd/Linq).

While most extension methods are provided as methods in the library, there are also some defined for the purpose of implementing the library.
Here, we introduce several methods that seem generally useful or require some explanation.

# IEnumerable
Here, we introduce extension methods for lists.

### AlignBy
An extension method for mutable lists, AlignBy compares each element sequentially from the beginning and aligns them similarly to the elements of the specified collection.
The `ObservableCollection<T>` uses the Move method when elements are moved.

```c#
public static void AlignBy<T>(this IList<T> self, IEnumerable<T> org, IEqualityComparer<T>? equality = null);

public static void AlignBy<T>(this ObservableCollection<T> self, IEnumerable<T> org, IEqualityComparer<T>? equality = null);
```
example:
```c#
var list = new List<int> { 10, 21, 32, 43, 5, 65, 70, 18, 29 };
list.AlignBy(list.OrderBy(x => x).TakeWile(x => x < 50));

Console.WriteLine(string.Join(", ", list));
// 5, 10, 18, 21, 29, 32, 43
```
### CombineDisposables
Aggregates IDisposable for each element.
```c#
public static IDisposable CombineDisposables<T>(this IEnumerable<T> enumerable) where T:IDisposable;
```
### ToCombinable
Wraps the collection into a combinable state.
```c#
public static CombinableObservableCollection<T> ToCombinable<T>(this IEnumerable<T> self, IEqualityComparer<T>? equality = null);
```
### ToSortFilterObservable
Wraps the collection into a state where sorting and filtering can be set.
```c#
public static ReadOnlySortFilterObservableCollection<T> ToSortFilterObservable<T>(this ObservableCollection<T> self,IEqualityComparer<T>? equality=null);

public static ReadOnlySortFilterObservableCollection<T> ToSortFilterObservable<T>(this ReadOnlyObservableCollection<T> self,IEqualityComparer<T>? equality = null);
```

# Comparer

Extension methods for Comparer:

### Invert
Inverts the result of the Comparer.

```c#
public static InvertibleComparer<T> Invert<T>(this IComparer<T> self);
```
example:
```c#
readonlySortFilterObservable.SortBy(x => x.Comment.Length, Comparer<int>.Default.Invert(), x => x.Comment);
```

# ITreeNode
### DescendArrivals
```c#
public static IEnumerable<T> DescendArrivals<T, Trc>(this ITreeNode<T> self, Func<T, Trc> selector, IEnumerable<Trc> trace, IEqualityComparer<Trc>? comparer = null) 
    where T : ITreeNode<T> ;

public static IEnumerable<T> DescendArrivals<T>(this ITreeNode<T> self,Func<T,bool> predicate)
    where T:ITreeNode<T>;

```
example:
```
A  
├ B  
│ ├ D  
│ │ ├ H  
│ │ └ I  
│ └ E  
│   ├ J  
│   └ K  
└ b  
  ├ F  
  └ d  
```
```c#
var nodes = root.DescendArrivals(
    x => x.Name, 
    new string[] { "A", "B", "D" },
    Equality<string>.ComparerBy(x=>x.ToUpper()));

Console.WriteLine(string.Join(",", nodes.Select(x => x.Name)));
// D,d
```
### DescendTraces
```c#
public static IReadOnlyList<IEnumerable<T>> DescendTraces<T,Trc>(this ITreeNode<T> self,Func<T,Trc> selector,IEnumerable<Trc> trace,IEqualityComparer<Trc>? comparer = null) 
    where T : ITreeNode<T> ;

public static IReadOnlyList<IEnumerable<T>> DescendTraces<T>(this ITreeNode<T> self, Func<T, bool> predicate)
    where T:ITreeNode<T>;
```
example:
```c#
var nodetraces = root.DescendTraces(
    x => x.Name, 
    new string[] { "A", "B", "D" }, 
    Equality<string>.ComparerBy(x => x.ToUpper()));

foreach(var trace in nodetraces)
	Console.WriteLine(string.Join(",", trace.Select(x => x.Name)));
// A,B,D
// A,b,d
```