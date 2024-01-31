# ImitableCollection
Used in HierarchyWrapper.
Utilized as a collection synchronized with the child nodes of the Source, it is provided in a combinable state through the CombinableChildWrapperCollection, which inherits from CombinableObservableCollection.

```c#
public class ImitableCollection : INotifyCollectionChanged, INotifyPropertyChanged, IDisposable{

    public static ImitableCollection<TSrc,TConv> Create<TSrc,TConv>(IEnumerable<TSrc> collection,Func<TSrc,TConv> converter,Action<TConv>? removedAction = null, bool isImitate = true) 
    where TConv : class ;
 }

public class ImitableCollection<TConv> : ImitableCollection, IReadOnlyList<TConv> 
    where TConv : class {

    public bool IsImitating {get;}
    public void Imitate();
    public void PauseImitateAndClear();
    public ReadOnlyObservableCollection<TConv> AsReadOnlyObservableCollection();
 }

public class ImitableCollection<TSrc,TConv> : ImitableCollection<TConv>
    where TSrc : class where TConv : class{ 
    
    //constructor
    public ImitableCollection(IEnumerable<TSrc> collection, 
    Func<TSrc, TConv> converter, 
    Action<TConv>? removedAction = null, 
    bool isImitate = true);
}
```
# Where used 
+ HierarchyWrapper
+ ReadOnlySortFilterObservableCollection