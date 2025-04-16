# ObservableCombinableCollection
`INotifyCollectionChanged`を実装したコレクションを結合するためのクラスです。  
`INotifyCollectionChanged`を実装していなくても結合できますが、その場合コレクションの変更は反映されません。
## Members
```c#
public class ObservableCombinableCollection<T> : ReadOnlyObservableProxyCollection<T>{

    //constructor
    public ObservableCombinableCollection(Action<T>? addAction = null, Action<T>? removedAction = null, IEqualityComparer<T>? comparer = null);

    public void AppendCollection(IEnumerable<T> collection);

    public void InsertCollection(int idx, IEnumerable<T> collection);

    public void RemoveCollection(IEnumerable<T> collection);

    public void ClearCollection();

    protected override IEnumerable<T> SourceItems{get;}

    protected override void Dispose(bool disposing);
}
```
## Sample
```c#
var obs1 = new ObservableCollection<string>();
var obs2 = new ObservableCollection<string>("abc".Select(x=>x.ToString()));
var lst3 = new List<string>("123".Select(x=>x.ToString()));
var obs4 = new ObservableCollection<string>("qwerty".Select(x => x.ToString()));

var cmb = new ObservableCombinableCollection<string>();
(cmb as INotifyCollectionChanged).CollectionChanged += (s, e) => {
    Console.WriteLine($"action:{e.Action}, StartIndex:{e.NewStartingIndex}, NewItems:{string.Join(" ",e.NewItems?.OfType<string>() ?? Array.Empty<string>())}, OldIndex:{e.OldStartingIndex}, OldItems:{string.Join(" ",e.OldItems?.OfType<string>() ?? Array.Empty<string>())}");
};
cmb.AppendCollection(obs1);
cmb.AppendCollection(obs2);
cmb.AppendCollection(lst3);
cmb.AppendCollection(obs4);

Console.WriteLine(string.Join(", ", cmb));
//a, b, c, 1, 2, 3, q, w, e, r, t, y

obs1.Add("A");
Console.WriteLine(string.Join(", ", cmb));
//A, a, b, c, 1, 2, 3, q, w, e, r, t, y

obs2.Remove("b");
Console.WriteLine(string.Join(", ", cmb));
//A, a, c, 1, 2, 3, q, w, e, r, t, y

lst3.Add("100");
Console.WriteLine(string.Join(", ", cmb));
//A, a, c, 1, 2, 3, q, w, e, r, t, y

obs4[1] = "D";
Console.WriteLine(string.Join(", ", cmb));
//A, a, c, 1, 2, 3, q, D, e, r, t, y

obs4.Move(4, 0);
Console.WriteLine(string.Join(", ", cmb));
//A, a, c, 1, 2, 3, t, q, D, e, r, y

cmb.RemoveCollection(obs4);
Console.WriteLine(string.Join(", ", cmb));
//A, a, c, 1, 2, 3

cmb.InsertCollection(1, obs4);
Console.WriteLine(string.Join(", ", cmb));
//A, t, q, D, e, r, y, a, c, 1, 2, 3

cmb.RemoveCollection(lst3);
Console.WriteLine(string.Join(", ", cmb));
//A, t, q, D, e, r, y, a, c

cmb.InsertCollection(0, lst3);
Console.WriteLine(string.Join(", ", cmb));
//1, 2, 3, 100, A, t, q, D, e, r, y, a, c

cmb.Dispose();
Console.WriteLine(string.Join(", ", cmb));
// (empty)
```

`HierarchyWrapper`の`SetupPublicChildCollection`メソッドは、このクラスを継承した`CombinableChidrenProxyCollection`を引数にとります。  
