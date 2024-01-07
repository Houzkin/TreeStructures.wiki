# Example of Wrapping an Object that Does Not Implement ITreeNode

Define the source object.
```c#
public class OtherHierarchy{

	public OtherHierarchy(string name){ 
		Name = name;
	}
	public string Name { get; }

	public virtual IList<OtherHierarchy> Nests { get; } = new List<OtherHierarchy>();
}

public class ObservableOtherHierarchy : OtherHierarchy{

	public ObservableOtherHierarchy(string name):base(name){ }

	public override IList<OtherHierarchy> Nests { get; } = new ObservableCollection<OtherHierarchy>();
}
```
　　
Define the wrapper.
```c#
public class OtherHierarchyWrapper : HierarchyWrapper<OtherHierarchy, OtherHierarchyWrapper> {

	public OtherHierarchyWrapper(OtherHierarchy composite) : base(composite) { }

	protected override IEnumerable<OtherHierarchy>? SourceChildren => Source.Nests;

	protected override OtherHierarchyWrapper GenerateChild(OtherHierarchy sourceChildNode) {
		return new OtherHierarchyWrapper(sourceChildNode);
	}

	public string SourceName => Source.Name;
}
```
Assemble and wrap an object with a hierarchical structure from a Dictionary.
```c#
internal class SampleD {
	public static void Method(){
		
		var dic = new Dictionary<int[], string>() {
			[new int[] { }] = "A",
			[new int[] { 0 }] = "B",
			[new int[] { 0, 0 }] = "C",
			[new int[] { 0, 1 }] = "D",
			[new int[] { 1 }] = "E",
			[new int[] { 2 }] = "F",
			[new int[] { 2, 0 }]= "G",
		};
		//Assemble Hierarchy object
		var root = dic.AssembleTree(x=>new OtherHierarchy(x),(p,c)=>p.Nests.Add(c));

		//Wrapping
		var wrapRt = new OtherHierarchyWrapper(root);
		Console.WriteLine(wrapRt.ToTreeDiagram(x => x.SourceName));

```
![screenshot 28](https://github.com/Houzkin/TreeStructures/assets/12586097/44f2b69b-a299-4de5-a077-f2fb8c0eb8be)  

To synchronize with the hierarchical structure that serves as the source, convert it to an Observable collection, as the collection needs to be observable.
```c#
		//Assemble Observable Hierarchy object
		var obvableRt = wrapRt.Convert(x => new ObservableOtherHierarchy(x.SourceName), (p, c) => p.Nests.Add(c));
		// OR
		//var obvableRt =  dic.AssembleTree(x => new ObservableOtherHierarchy(x), (p, c) => p.Nests.Add(c));

		//Wrapping
		var wrappingObvableRt = new OtherHierarchyWrapper(obvableRt);
		Console.WriteLine("Before");
		Console.WriteLine(wrappingObvableRt.ToTreeDiagram(x=>x.SourceName));

		obvableRt.Nests.First().Nests.Clear();
		Console.WriteLine("After");
		Console.WriteLine(wrappingObvableRt.ToTreeDiagram(x => x.SourceName));

		//For simple data like in this example, you can also use the AsValuedTreeNode method.
		Console.WriteLine("used AsValuedTreeNode method");
		var valuedNode = (obvableRt as OtherHierarchy).AsValuedTreeNode(x => x.Nests, x => x.Name);
		Console.WriteLine(valuedNode.ToTreeDiagram(x => x.Value));

	}
}
```
![screenshot 29](https://github.com/Houzkin/TreeStructures/assets/12586097/5ac165d4-7b7e-4764-91d8-95b9aa5c43bc)

The wrapped descendant nodes are lazily evaluated.
```c#
	public static void Method2(){
		var root = "ABCDEFG".ToCharArray().Select(x=>x.ToString())
			.AssembleAsNAryTree(2,x=>new NamedNode(){ Name = x });

		var wrpRt = root.AsValuedTreeNode(x=>x.Name);

		root.Preorder().First(x => x.Name == "B").TryRemoveOwn();

		Console.WriteLine(root.ToTreeDiagram(x => x.Name));
	}
```
![screenshot 30](https://github.com/Houzkin/TreeStructures/assets/12586097/b7a06ee7-f239-445e-b727-45a013592fb5)

# Wrapping an Object Implementing ITreeNode

When wrapping a node implementing ITreeNode, you can use TreeNodeWrapper. This eliminates the need to override the `SourceChildren` property. There are no other differences.
