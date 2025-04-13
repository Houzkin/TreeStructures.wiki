# ImitableCollection
HierarchyWrapperで使用されます。  
Sourceの子ノードと同期するコレクションとして使用し、CombinableObservableCollectionを継承したCombinableChildWrapperCollectionによって結合可能な状態で提供されます。  

# Where used 
+ HierarchyWrapper
+ ReadOnlySortFilterObservableCollection

# Members
```c#
public class ImitableCollection : INotifyCollectionChanged, INotifyPropertyChanged, IDisposable{

    public static ImitableCollection<TSrc,TConv> Create<TSrc,TConv>(IEnumerable<TSrc> collection,Func<TSrc,TConv> converter,Action<TConv>? removedAction = null, bool isImitate = true) 
    where TConv : class ;

 }

public class ImitableCollection<TConv> : ImitableCollection, IReadOnlyList<TConv> 
    where TConv : class {

    public bool IsImitating {get;}
    public void Imitate();
    public void ClearAndPause();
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