# ImitableCollection

A Synchronizable collection that can link to a specified collection.  
It differs from `ReadOnlyObservableProxyCollection<T,U>` in two ways:  
1. Synchronization can be started and stopped manually.
1. No comparison is required between source items and linked items.

# Members
```c#
public class ImitableCollection : INotifyCollectionChanged, INotifyPropertyChanged, IDisposable{

    public static ImitableCollection<TSrc,TDst> CreateFrom<TSrc,TDst>(
        IEnumerable<TSrc> collection,
        Func<TSrc,TDst> converter,
        Action<TDst>? removedAction = null,
        bool isImitate = true){ }
 }

public class ImitableCollection<TDst> : ImitableCollection, IReadOnlyList<TDst> {

    public abstract bool IsImitating {get;}
    public abstract void Imitate();
    public abstract void Pause();
    public abstract void ClearAndPause();
 }

public class ImitableCollection<TSrc,TDst> : ImitableCollection<TDst> { 
    
    //constructor
    public ImitableCollection(IEnumerable<TSrc> collection, 
        Func<TSrc, TDst> converter, 
        Action<TDst>? removedAction = null, 
        bool isImitate = true){ }
}
```
```c#
public static class Extensions{
    public static ImitableCollection<U> ToImitable<T, U>(this IEnumerable<T> self, Func<T, U> convert, Action<U>? removedAction = null, bool isImitate = true) {
        return ImitableCollection.CreateFrom(self, convert, removedAction, isImitate);
    }
}
```
## Example
```c#
public static void MethodMMM() {

    var rnd = new RandomDateTime(new DateTime(2001,1,1),new DateTime(2100,12,31));
    var collection = new ObservableCollection<char>("abcd");

    var imit = collection.ToImitable(x => rnd.Next().Year);

    Console.WriteLine(string.Join("   , ", collection));
    Console.WriteLine(string.Join(", ", imit.Select(x => x.ToString())));
    //a   , b   , c   , d
    //2094, 2044, 2005, 2002

    collection.Insert(2, 'a');
    collection.Insert(4, 'c');
    Console.WriteLine(string.Join("   , ", collection));
    Console.WriteLine(string.Join(", ", imit.Select(x => x.ToString())));
    //a   , b   , a   , c   , c   , d
    //2094, 2044, 2008, 2005, 2096, 2002

    collection[3] = 'f';
    collection.Move(2, 0);
    Console.WriteLine(string.Join("   , ", collection));
    Console.WriteLine(string.Join(", ", imit.Select(x => x.ToString())));
    //a   , a   , b   , f   , c   , d
    //2008, 2094, 2044, 2029, 2096, 2002

}
```
# Where used 
+ HierarchyWrapper
+ ObservableCombinableProxyCollection
