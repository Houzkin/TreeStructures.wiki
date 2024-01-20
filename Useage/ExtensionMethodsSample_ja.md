# 拡張メソッド
詳細は[ソースコード](https://github.com/Houzkin/TreeStructures/tree/master/src/TreeStructure/Linq)を参照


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