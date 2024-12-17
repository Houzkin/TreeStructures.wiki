# TreeNodeBase.DisposeProcess()
GeneralTreeとその派生型では、TreeNodeBase.DisposeProcessメソッドを使用してDisposeします。  
以下のコードを使ってDispose処理を追っていきます。
```c#
public class DisposingObservableNamedNode : ObservableNamedNode{
    protected override void Dispose(bool disposing) {
        Console.WriteLine($"sender : {this} Disposing");
        base.Dispose(disposing);
    }
}
```
```c#
Console.WriteLine("Building a collection as an N-ary tree.");

var nodesDic = "ABCDEFGHI".ToCharArray().Select(x => x.ToString()).ToDictionary(x => x, x => new DisposingObservableNamedNode() { Name = x } as ObservableNamedNode);
var root = nodesDic.Values.AssembleAsNAryTree(2);
//before
Console.WriteLine(root.ToTreeDiagram(x => x.Name));

EventHandler<StructureChangedEventArgs<ObservableNamedNode>> structreChangedHdlr = (s, e) => {
    Console.WriteLine($"sender:{s} \nTarget:{e.Target} TreeAction:{e.TreeAction} PreviousParentOfTarget:{e.PreviousParentOfTarget} OldIndex:{e.OldIndex} IsAncestorChanged:{e.IsAncestorChanged} IsDescendantChanged:{e.IsDescendantChanged}");
    if (e.IsAncestorChanged) {
        var info = e.AncestorInfo!;
        Console.WriteLine($"MovedTarget:{info.MovedTarget} OldIndex:{info.OldIndex} PreviousParentOfTarget:{info.PreviousParentOfTarget} IsRootChanged:{info.IsRootChanged}");
    } 
    if (e.IsDescendantChanged) {
        var info = e.DescendantInfo!;
        Console.WriteLine($"Target:{info.Target} SubtreeAction:{info.SubTreeAction} OldIndex:{info.OldIndex} PreviousParentOfTarget:{info.PreviousParentOfTarget}");
    }
    Console.Write("\n");
};
PropertyChangedEventHandler propertyChangedHdlr = (s, e) => { Console.WriteLine($"sender:{s} Parent Changed.\n"); };

EventHandler disposedHdlr = (s, e) => { Console.WriteLine($"sender:{s} Disposed.\n"); };

foreach (var node in new ObservableNamedNode[]{nodesDic["A"],nodesDic["B"],nodesDic["D"],nodesDic["H"],nodesDic["I"],nodesDic["E"] }){
    node.StructureChanged += structreChangedHdlr;
    node.PropertyChanged += propertyChangedHdlr;
    node.Disposed += disposedHdlr;
}
nodesDic["B"].Dispose();
//after
Console.WriteLine(root.ToTreeDiagram(x => x.Name));
```

![screenshot 41](https://github.com/Houzkin/TreeStructures/assets/12586097/57aa200a-da69-42cf-883e-00deb13faca9)
![screenshot 42](https://github.com/Houzkin/TreeStructures/assets/12586097/e8acb8bb-f23b-48c6-8c1a-e120d4a3814d)


Dispose時、各ノードは末裔から順に、親ノードから切り離され子孫ノードを全て破棄してDisposeが完了します。  
nodeB も含め、Disposeされたノードは全て切り離された状態になります。  
1. nodeB Disposing
2. nodeB Removed -> Notify ParentProperty and Structure Changed
    1. nodeI Disposing
    2. nodeI Removed -> Notify ParentProperty and Structure Changed
    3. nodeI Disposed
    ---
    1. nodeH Disposing
    2. nodeH Removed -> Notify ParentProperty and Structure Changed
    3. nodeH Disposed
    ---
    1. nodeE Disposing
    2. nodeE Removed -> Notify ParentProperty and Structure Changed
    3. nodeE Disposed
    ---
    1. nodeD Disposing
    2. nodeD Removed -> Notify ParentProperty and Structure Changed
    3. nodeD Disposed
3. Disposed nodeB
## Disposeの対象
~~このDispose処理は、`ITreeNode.Children`プロパティに対して実行されます。  
そのため、以下のようにフィルターをかけるなどして隠蔽した子ノードに対しては実行されません。~~  
ver1.8.0以降は隠蔽された子ノードに対してもDispose処理が実行されます。  
上記のDisposingObservableNamedNodeを以下のように変更して実行すると、nodeHからの変更通知はありませんが、Dispose処理が実行されたことがわかります。
```c#
public class DisposingObservableNamedNode : ObservableNamedNode{
	protected override IEnumerable<ObservableNamedNode> SetupPublicChildCollection(IEnumerable<ObservableNamedNode> innerCollection) {
        var flitered = (innerCollection as ObservableCollection<ObservableNamedNode>).ToSortFilterObservable();
        flitered.FilterBy(x => x.Name != "H", x => x.Name);
        return flitered;
        //return base.SetupPublicChildCollection(innerCollection);
	}
	protected override void Dispose(bool disposing) {
        Console.WriteLine($"sender : {this} Disposing");
		base.Dispose(disposing);
	}
}
```

# WrapperにおけるRemovedChildNodeHandlerとDispose
BindableTreeNodeWrapperのDispose過程を追っていきます。  
以下のようにWrapperを定義して実行してみます。
```c#
public class NamedNodeWrapper : BindableTreeNodeWrapper<ObservableNamedNode,NamedNodeWrapper>{
    //constructor
    public NamedNodeWrapper(ObservableNamedNode node) : base(node) { }

    protected override NamedNodeWrapper GenerateChild(ObservableNamedNode sourceChildNode) 
        => new NamedNodeWrapper(sourceChildNode);
	
    public virtual string Name => Source.Name;

    protected override void HandleRemovedChild(NamedNodeWrapper removedNode) {
        Console.WriteLine($"{removedNode.Name} : Removed");
        base.HandleRemovedChild(removedNode);
    }
    protected override void Dispose(bool disposing) {
        Console.WriteLine($"{this.Name} : Disposing");
        base.Dispose(disposing);
    }
}
```
```c#
var sources = "ABCDEFGHIJKLMN".ToCharArray().Select(x => x.ToString()).ToDictionary(x => x, x => new ObservableNamedNode() { Name = x });
//assemble source tree.
var SrcRoot = sources.Values.AssembleAsNAryTree(2);
sources["H"].AddChild(sources["F"]);

//wrapping source tree.
var WrprRoot = new NamedNodeWrapper(SrcRoot);
Console.WriteLine(WrprRoot.ToTreeDiagram(x => $"{x.Name}, IsDisposed : {x.IsDisposed}"));


//dispose node D wrapper.
Console.WriteLine("Dispose node D Wrapper.");
WrprRoot.Preorder().First(x => x.Name == "D").Dispose();
Console.WriteLine(WrprRoot.ToTreeDiagram(x => $"{x.Name}, IsDisposed : {x.IsDisposed}"));

//remove node D.
Console.WriteLine("Remove node D.");
sources["D"].TryRemoveOwn();
Console.WriteLine(WrprRoot.ToTreeDiagram(x => $"{x.Name}, IsDisposed : {x.IsDisposed}"));

//remove node B.
Console.WriteLine("Remove node B");
sources["B"].TryRemoveOwn();
Console.WriteLine(WrprRoot.ToTreeDiagram(x => $"{x.Name}, IsDisposed : {x.IsDisposed}"));
```
![screenshot 43](https://github.com/Houzkin/TreeStructures/assets/12586097/4f29f308-6124-4c01-87f2-485c169dc81b)


nodeDのラッパーをDisposeした場合、その子孫ノードも含めてDisposeされますが、nodeDのラッパー自体は親ノードからは削除されません。  
また、既に破棄されているラッパーは`HandleRemovedChild`メソッドでハンドルされません。

## Disposeの対象
BindableWrapperのDispose対象となるノードは、CombinableChildWrapperCollectionに結合されたラッパーとなります。  
故に、フィルターをかけて隠蔽したノードもDisposeの対象となります。  
先ほど定義した`NamedNodeWrapper`を以下のように追記して実行してみます。  
```c#
public class NamedNodeWrapper : BindableTreeNodeWrapper<ObservableNamedNode,NamedNodeWrapper>{
    //...

    ObservableCollection<NamedNodeWrapper> artificals = new();
    ReadOnlySortFilterObservableCollection<NamedNodeWrapper> filterable;

    protected override IEnumerable<NamedNodeWrapper> SetupPublicChildCollection(CombinableChildWrapperCollection<NamedNodeWrapper> children) {
        children.AppendCollection(artificals);
        filterable = children.ToSortFilterObservable();
        return filterable;
    }
    public void Hide(string name){
        filterable.FilterBy(x => x.Name != name, x => x.Name);
    }
    public void AddArtificalChild(string name){
        this.artificals.Add(new AnnonymousNamedWrapper(name));
    }
}

public class AnnonymousNamedWrapper : NamedNodeWrapper{
    public AnnonymousNamedWrapper(string name) : base(null) { 
        this.Name = name;
    }
    public override string Name { get; }
}
```

実行するコード
```c#
var sources = "ABCDEFGHIJKL".ToCharArray().Select(x => x.ToString()).ToDictionary(x => x, x => new ObservableNamedNode() { Name = x });
//assemble source tree.
var SrcRoot = sources.Values.AssembleAsNAryTree(2);

//wrapping source tree.
var WrprRoot = new NamedNodeWrapper(SrcRoot);
Console.WriteLine(WrprRoot.ToTreeDiagram(x => $"{x.Name}, IsDisposed : {x.IsDisposed}"));

//hide nodeB and add dummy wrapper child.
WrprRoot.Hide("B");
WrprRoot.AddArtificalChild("Dmy");
Console.WriteLine(WrprRoot.ToTreeDiagram(x => $"{x.Name}, IsDisposed : {x.IsDisposed}"));

WrprRoot.Dispose();
```
![screenshot 45](https://github.com/Houzkin/TreeStructures/assets/12586097/ef5dcaed-5b8f-4c2c-9068-76dab90b4271)

隠蔽したnodeBとダミーのDisposeメソッドも呼び出されています。