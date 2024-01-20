# CombinableObservableCollection
A class designed to combine collections implementing `INotifyCollectionChanged`.  
It can combine collections even if they do not implement `INotifyCollectionChanged`, but in such cases, collection change notifications are issued when a new collection is combined or removed.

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
The `SetupPublicChildCollection` method of `HierarchyWrapper` takes as its argument a class that inherits from this class, namely, `CombinableChildWrapperCollection`.
