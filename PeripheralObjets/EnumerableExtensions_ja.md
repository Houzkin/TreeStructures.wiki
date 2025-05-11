
リストに対する拡張メソッドを紹介します。

### AlignBy
書き換え可能なリストに対する拡張メソッドで、各要素を先頭から順に比較し、指定されたコレクションの要素と同じように整列させるメソッドです。  
`ObservableCollection<T>`は要素の移動時にMoveメソッドを使用します。
```c#
public static void AlignBy<T>(this IList<T> self, IEnumerable<T> org, IEqualityComparer<T>? equality = null);

public static void AlignBy<T>(this ObservableCollection<T> self, IEnumerable<T> org, IEqualityComparer<T>? equality = null);
```
使用例：
```c#
var list = new List<int> { 10, 21, 32, 43, 5, 65, 70, 18, 29 };
list.AlignBy(list.OrderBy(x => x).TakeWile(x => x < 50));

Console.WriteLine(string.Join(", ", list));
// 5, 10, 18, 21, 29, 32, 43
```
### CombineDisposables
各要素のIDisposableをまとめます。
```c#
public static IDisposable CombineDisposables<T>(this IEnumerable<T> enumerable) where T:IDisposable;
```

### ToSortFilterObservable
ソート・フィルターを設定可能な状態にラップします。
```c#
public static ReadOnlySortFilterObservableCollection<T> ToSortFilterObservable<T>(this ObservableCollection<T> self,IEqualityComparer<T>? equality=null);

public static ReadOnlySortFilterObservableCollection<T> ToSortFilterObservable<T>(this ReadOnlyObservableCollection<T> self,IEqualityComparer<T>? equality = null);
```

# Comparer
Comparerに対する拡張メソッド
### Invert
Comparerの結果を反転させる。
```c#
public static InvertibleComparer<T> Invert<T>(this IComparer<T> self);
```
使用例：
```c#
readonlySortFilterObservable.SortBy(x => x.Comment.Length, Comparer<int>.Default.Invert(), x => x.Comment);
```