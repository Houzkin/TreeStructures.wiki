# ObservedPropertyTree
We will use a slightly different approach to the tree structure.   
While observable objects implement INotifyPropertyChanged, we use this in cases where the properties themselves refer to objects that implement INotifyPropertyChanged.  
This is useful when you want to observe objects that implement INotifyPropertyChanged, and even further, observe their properties, and so on.

As an example, let's observe the properties of a parent node. First, define the node and an object that implements INotifyPropertyChanged, which will be held as a property of the node.
```c#
public class ObservableItemNode : ObservableGeneralTreeNode<ObservableItemNode>{
	public ObservableItemNode() {
	}
	AdditionalObj _info;
	public AdditionalObj AdditionalInfo {
		get => _info;
		set => this.SetProperty(ref _info, value);
	}
	public string Name { get; set; }
}

public class AdditionalObj : INotifyPropertyChanged {
	PropertyChangeProxy proxy;
	public AdditionalObj() {
		proxy = new PropertyChangeProxy(this);
	}
	string title = string.Empty;

	public event PropertyChangedEventHandler? PropertyChanged {
		add { proxy.PropertyChanged += value; }
		remove { proxy.PropertyChanged -= value; }
	}
	public string Title {
		get { return title; }
		set { proxy.SetWithNotify(ref title, value); }
	}
}
```
Build a tree and observe the Title property of the AdditionalInfo property of the grandparent of node H.
```c#
var nodeList = "ABCDEFGH".ToCharArray().ToDictionary(x=>x,x=>new ObservableItemNode(){ Name = x.ToString() });
var tree = nodeList.Values.AssembleAsNAryTree(2);

var observingTree = new ObservedPropertyTree<ObservableItemNode>(nodeList['H']);
var listener = observingTree.Subscribe(
	x => x.Parent.Parent.AdditionalInfo.Title,
	ttl => Console.WriteLine($"Parent.Parent.AdditionalInfo.Title:{ttl}"));

Console.WriteLine(tree.ToTreeDiagram(x => x.Name));

Console.WriteLine("Set info");
nodeList.Values.ForEach(x => x.AdditionalInfo = new AdditionalObj() { Title = x.Name.ToLower() });

Console.WriteLine("\nSet title");
nodeList['B'].AdditionalInfo.Title = "bB" ;

Console.WriteLine("\nmode node H to be a child node of node C");
nodeList['C'].AddChild(nodeList['H']);

Console.WriteLine("\nremove node H");
nodeList['C'].RemoveChild(nodeList['H']);
```

![screenshot 38](https://github.com/Houzkin/TreeStructures/assets/12586097/7c256f62-d80f-47d5-b79b-99c7877d49b2)  

You can receive notifications not only when the Title property is changed but also when the values of the properties along the way are altered.  
Implementing INotifyPropertyChanged is mandatory for the properties along the way.  
If there is a null value along the way, it will be treated as the default value.  

Additionally, for ease of use with ReactiveProperty, a ToNotifyObject method has been prepared.
```c#
Console.WriteLine("\nA sample using ReactiveProperty");
var rp = observingTree
	.ToNotifyObject(x => x.Parent.AdditionalInfo.Title)
	.ObserveProperty(x => x.Value)
	.ToReadOnlyReactiveProperty();


nodeList['B'].AddChild(nodeList['H']);
Console.WriteLine($"ReactivePropertyValue:{rp.Value}");

```

![screenshot 39](https://github.com/Houzkin/TreeStructures/assets/12586097/1667ac52-6eaf-4ba8-adc7-ade1e86d8a8b)  

Since ObservedPropertyTree also forms a tree structure, you can display the observed property names as follows.
```c#
Console.WriteLine("sample tree");
Console.WriteLine(tree.ToTreeDiagram(x => x.Name));
Console.WriteLine("nodeH : observed property tree");
Console.WriteLine(observingTree.Root.ToTreeDiagram(x => x.NamedProperty));
```
![screenshot 40](https://github.com/Houzkin/TreeStructures/assets/12586097/49f18eaf-3d33-4e26-bee6-e4dffbf63b98)  

Please dispose of the ObservedPropertyTree after use.
```c#
overvingTree.Dispose();
```

# Where used
+ ReadOnlySortFilterObservableCollection