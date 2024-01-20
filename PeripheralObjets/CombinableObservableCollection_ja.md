# CombinableObservableCollection
`INotifyCollectionChanged`を実装したコレクションを結合するためのクラスです。  
`INotifyCollectionChanged`を実装していなくても結合できますが、その場合コレクションの変更通知は、新たにコレクションが結合された時または削除された時に発行されます。  
```c#
public class CombinableObservableCollection<T> : ReadOnlyObservableCollection<T>{

    //constractor
    public CombinableObservableCollection(IEqualityComparer<T>? comparer = null);

    public void AppendCollection(IEnumerable<T> collection);

    public void InsertCollection(int idx, IEnumerable<T> collection);

    public void RemoveCollection(IEnumerable<T> collection);

    public void ClearCollection();

    public ReadOnlyObservableCollection<T> AsReadOnlyObservableCollection();
}
```

`HierarchyWrapper`の`SetupPublicChildCollection`メソッドは、このクラスを継承した`CombinableChidlWrapperCollection`を引数にとります。  
