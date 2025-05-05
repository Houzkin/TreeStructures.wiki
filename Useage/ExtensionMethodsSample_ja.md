# 拡張メソッド
詳細は[ソースコード](https://github.com/Houzkin/TreeStructures/tree/master/src/TreeStructuresStd/Linq)を参照


ほとんどの拡張メソッドはライブラリとして提供するメソッドですが、ライブラリの実装に使用する目的で定義したものもあります。  
それも含め、汎用的に使えそうなメソッド、または補足が必要と思うメソッドをいくつか取り上げて紹介します。

# IEnumerable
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
### ToCombinable
結合可能な状態にラップします。
```c#
public static CombinableObservableCollection<T> ToCombinable<T>(this IEnumerable<T> self, IEqualityComparer<T>? equality = null);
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

# ITreeNode
数が多いので、主要または複雑なメソッドをピックアップします。
### Traverse
```c#
/// <summary>
/// 現在のノードを起点としてツリー構造を展開し列挙します。  
/// 列挙の過程でノードを追加・更新するためのカスタムロジックを指定できます。
/// </summary>
/// <typeparam name="T">ノードの型。</typeparam>
/// <param name="startNode">列挙を開始する起点のノード。</param>
/// <param name="getNodes">
/// 指定したノードに基づいて追加すべきノードを決定する関数。  
/// 現在のノードを引数に取り、それに関連するノードのコレクションを返します。
/// </param>
/// <param name="updatePendingNodes">
/// 列挙中にまだ列挙されていないノードのリストを更新するための関数。  
/// この関数は以下の引数を取ります:
/// 第１引数：現在のノード。<paramref name="getNodes"/> に最初の引数として渡された値です。
/// 第２引数：現在のノードに対して追加された新しいノードのコレクション。<paramref name="getNodes"/> の戻り値です。
/// 第３引数：まだ列挙されていない残りのコレクション。  
/// 戻り値：このコレクションの先頭要素がまだ <paramref name="getNodes"/> に渡されていない場合、その要素が次に渡されます。
/// すでに <paramref name="getNodes"/> に渡された要素であれば、その要素は列挙されます。
/// </param>
public static IEnumerable<T> Traverse<T>(this ITreeNode<T> startNode, 
    Func<T, IEnumerable<T?>> getNodes, 
    Func<T, IEnumerable<T?>,IEnumerable<T?>, IEnumerable<T?>> updatePendingNodes)
    where T : ITreeNode<T> { }
```

### DescendArrivals
```c#
public static IEnumerable<T> DescendArrivals<T, Trc>(this ITreeNode<T> self, Func<T, Trc> selector, IEnumerable<Trc> trace, IEqualityComparer<Trc>? comparer = null) 
    where T : ITreeNode<T> ;

public static IEnumerable<T> DescendArrivals<T>(this ITreeNode<T> self,Func<T,bool> predicate)
    where T:ITreeNode<T>;

```
使用例：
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
使用例：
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