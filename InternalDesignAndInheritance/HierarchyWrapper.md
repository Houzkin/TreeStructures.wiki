# HierarchyWrapper
This is an object that wraps an object forming a hierarchical structure as a `TreeNode`.   
In addition to the properties defined in `ITreeNode<TNode>`, it defines the following members.
```c#
public abstract class HierarchyWrapper<TSrc,TWrpr>
    : ITreeNode<TWrpr>, INotifyPropertyChanged, IEquatable<HierarchyWrapper<TSrc,TWrpr>>
    where TSrc : class
    where TWrpr : HierarchyWrapper<TSrc,TWrpr>{
    
    protected TSrc Source{get;}
    protected abstract IEnumerable<TSrc>? SourceChildren {get;}
    protected virtual IEnumerable<TWrpr> SetupPublicChildCollection(CombinableChildWrapperCollection<TWrpr> innerChildNodes);
    protected abstract TWrpr GenerateChild(TSrc sourceChildNode);
    protected virtual void HandleRemovedChild(TWrpr removedNode);

    //IEquatable
    public bool Equals(HierarchyWrapper<TSrc, TWrpr>? other);
}
```
Override the `SourceChildren` property to specify the collection that represents the source's child nodes.  
With `SetupPublicChildCollection`, you can customize the externally exposed collection by providing a synchronized collection of converted wrappers for each element in `SourceChildren`.  
The `GenerateChild` method creates a wrapper from the elements of the source's child nodes.   
You can handle removed wrappers due to changes in the source's child nodes with the `HandleRemovedChild` method.

## CombinableChildWrapperCollection
The mutual references between the wrapper nodes' parent and child nodes are established by the CombinableChildWrapperCollection.  

This collection inherits from CombinableObservableCollection.  
The intention behind this design is to enable adding or removing nodes separately from the wrapped child nodes.  
This allows for scenarios such as consistently setting the last item to be displayed when bound as a TreeView or MenuItem, providing flexibility for node additions or removals.
```c#
private ObservableCollection<TWrpr> headList = new ();
private ObservableCollection<TWrpr> tailList = new ();

protected override IEnumerable<TWrpr> SetupPublicChildCollection(CombinableChildWrapperCollection<TWrpr> innerChidlNodes){
	innerChildNodes.InsertCollection(0, headList);
	innerChildNodes.AppendCollection(tailList);
	return innerChildNodes.AsReadOnlyObservableCollection();
}
```

## IEquatable
This class implements `IEquatable<TWrpr>` and compares identity based on the wrapped `Source`.   
One thing to note is when `HierarchyWrapper` wraps `null`.  
As shown below, wrappers of different instances wrapping `null` will always be treated as distinct objects.
```c#
var nodeA = new MemberNode("A");
var wrprA = new MemberWrapper<MemberNode>(nodeA);
var wrprAA = new MemberWrapper<MemberNode>(nodeA);

var NullWrpr1 = new MemberWrapper<MemberNode>(null);
var NullWrpr2 = new MemberWrapper<MemberNode>(null);
var NullWrpr3 = NullWrpr2;

var result1 = wrprA == wrprAA;
Console.WriteLine(result1);//true

var result2 = NullWrpr1 == NullWrpr2;
Console.WriteLine(result2);//false

var result3 = NullWrpr2 == NullWrpr3;
Console.WriteLine(result3);//true
```
**Drawbacks of this specification:**
- Depending on the implementation, it may lead to an infinite loop.

**Advantages:**
- When wrapping, if a node wrapping `null` is considered as a node with a special role, such as a dummy root node, even if there are nodes wrapping `null` in the descendants, they will be enumerated.
- Similarly, when wrapping an `NAryTreeNode` and generating an `EmptyNode` for `null`, each `EmptyNode` will be enumerated in methods like `Levelorder()`.

All of these are due to the specification of the `Evolve()` extension method, ensuring that "the same node is not enumerated multiple times".

## Creating an Infinite Loop at the Wrapper Level
Let's demonstrate creating an infinite loop using the NamedBinary wrapper defined in the example of using NAryTreeNode.

```c#
public class BinaryWrpr : TreeNodeWrapper<NamedBinaryNode, BinaryWrpr> {
	public BinaryWrpr(NamedBinaryNode namedBinaryNode) : base(namedBinaryNode) { }
	protected BinaryWrpr() : base(null) { }
	protected override BinaryWrpr GenerateChild(NamedBinaryNode sourceChildNode) {
		if(sourceChildNode != null) return new BinaryWrpr(sourceChildNode);
		return new InfiniteLoopEmptyNode();
	}
	public virtual string Name => Source.Name;
}
public class InfiniteLoopEmptyNode : BinaryWrpr{
	public InfiniteLoopEmptyNode() { }
	protected override IEnumerable<BinaryWrpr> SetupPublicChildCollection(ImitableCollection<BinaryWrpr> children) {
		var appendlist = new ObservableCollection<BinaryWrpr>();
		appendlist.Add(new InfiniteLoopEmptyBinaryWrpr());//cycle
		children.AppendCollection(appendlist);
		return children.AsReadOnlyObservableCollection();
	}
	public override string Name => "Empty";
}
```
Running the following code will result in an infinite loop.
```c#
public static void MethodF2() {
	var ndA = new NamedBinaryNode() { Name = "A" };
	ndA.Right = new NamedBinaryNode() { Name = "B" };

	var wpr = new BinaryWrpr(ndA);

	Console.WriteLine(wpr.ToTreeDiagram(x => x.Name));//infinite loop
}
```
## Wrapping a cyclic hierarchical structure
Wrapping a hierarchy with cycles using the OtherHierarchy object from the Wrapper sample.

```c#
var hrcyA = new OtherHierarchy("A");
var hrcyB = new OtherHierarchy("B");
var hrcyC = new OtherHierarchy("C");
var hrcyD = new OtherHierarchy("D");

hrcyA.Nests.Add(hrcyB);
hrcyA.Nests.Add(hrcyC);
hrcyA.Nests.Add(hrcyD);

hrcyC.Nests.Add(hrcyA);//cycle

var wrprRoot = hrcyA.AsValuedTreeNode(x => x.Nests, x => x.Name);
Console.WriteLine(wrprRoot.ToTreeDiagram(x => x.Value));
Console.WriteLine($"Preorder : {string.Join(',', wrprRoot.Preorder().Select(x => x.Value))}");
Console.WriteLine($"Levelorder : {string.Join(',', wrprRoot.Preorder().Select(x => x.Value))}");
Console.WriteLine($"Postorder : {string.Join(',', wrprRoot.Postorder().Select(x => x.Value))}");
Console.WriteLine($"Inorder : {string.Join(',', wrprRoot.Inorder().Select(x => x.Value))}");
Console.WriteLine($"Leafs : {string.Join(',',wrprRoot.Leafs().Select(x=>x.Value))}\n");

var wrprC = hrcyC.AsValuedTreeNode(x => x.Nests, x => x.Name);
Console.WriteLine(wrprC.ToTreeDiagram(x => x.Value));
Console.WriteLine($"Preorder : {string.Join(',', wrprC.Preorder().Select(x => x.Value))}");
Console.WriteLine($"Levelorder : {string.Join(',', wrprC.Preorder().Select(x => x.Value))}");
Console.WriteLine($"Postorder : {string.Join(',', wrprC.Postorder().Select(x => x.Value))}");
Console.WriteLine($"Inorder : {string.Join(',', wrprC.Inorder().Select(x => x.Value))}");
Console.WriteLine($"Leafs : {string.Join(',',wrprC.Leafs().Select(x=>x.Value))}\n");

Console.WriteLine("Enumeration is not performed, but access is allowed.");
Console.WriteLine($"wrprC.Children.First().Children.ElementAt(1).Value : {wrprC.Children.First().Children.ElementAt(1).Value}");
```
![screenshot 34](https://github.com/Houzkin/TreeStructures/assets/12586097/0ce4eb03-739e-4aef-a641-143f454dffd3)

No infinite loop occurs, but the enumeration of Posorder, Inorder, and Leafs is incorrect.
You can correct it by reconstructing it with Convert or ToNodeMap → AssembleTree as follows.
```c#
var conRt = wrprRoot.Convert(x => new NamedNode() { Name = x.Value });
Console.WriteLine(conRt.ToTreeDiagram(x => x.Name));
Console.WriteLine($"Preorder : {string.Join(',', conRt.Preorder().Select(x => x.Name))}");
Console.WriteLine($"Levelorder : {string.Join(',', conRt.Preorder().Select(x => x.Name))}");
Console.WriteLine($"Postorder : {string.Join(',', conRt.Postorder().Select(x => x.Name))}");
Console.WriteLine($"Inorder : {string.Join(',', conRt.Inorder().Select(x => x.Name))}");
Console.WriteLine($"Leafs : {string.Join(',', conRt.Leafs().Select(x => x.Name))}\n");

var conC = wrprC.ToNodeMap(x => x.Value).AssembleTree(x => new NamedNode() { Name = x });
Console.WriteLine(conC.ToTreeDiagram(x=>x.Name));
Console.WriteLine($"Preorder : {string.Join(',', conC.Preorder().Select(x => x.Name))}");
Console.WriteLine($"Levelorder : {string.Join(',', conC.Preorder().Select(x => x.Name))}");
Console.WriteLine($"Postorder : {string.Join(',', conC.Postorder().Select(x => x.Name))}");
Console.WriteLine($"Inorder : {string.Join(',', conC.Inorder().Select(x => x.Name))}");
Console.WriteLine($"Leafs : {string.Join(',', conC.Leafs().Select(x => x.Name))}\n");
```

![screenshot 35](https://github.com/Houzkin/TreeStructures/assets/12586097/ac9e2125-5a8c-4631-8825-1f37996e8fa0)
