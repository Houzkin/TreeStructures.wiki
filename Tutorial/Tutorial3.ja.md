# `TreeNodeBase`系譜からの派生によるカスタマイズ

ツリー構造の挙動や公開するメンバーをカスタマイズできるように、抽象クラスとして提供しています。  

* [TreeNodeBase](#treenodebase)  
    * [子ノードコレクションのカスタマイズ](#子ノードコレクションのカスタマイズ)
    * [追加・削除処理](#追加削除処理)
    * [追加の可否](#追加の可否)
* [GeneralTreeNode](#generaltreenode)
* [ObservableGeneralTreeNode](#observablegeneraltreenode)
* [NAryTreeNode](#narytreenode)
    * [nullを列挙・表示する](#nullを列挙表示する)
* [Disposeの挙動](#disposeの挙動)

## `TreeNodeBase`
`ITreeNode`で定義されているプロパティのみが公開されており、ReadOnlyな状態のクラスです。  
ノードの追加・削除による、親ノードとの相互参照の設定を担うため、protectedメンバーを定義しています。  
派生先でこれらのメンバーをオーバーライドすることでカスタマイズできます。  
また必要に応じて、操作するためのメソッドを公開できます。  
[ITreeNodeBase.cs](https://github.com/Houzkin/TreeStructures/blob/master/src/TreeStructuresStd/TreeNode/TreeNodeBase.cs)
```c#
public abstract class TreeNodeBase<TNode> : ITreeNode<TNode>
    where TNode:TreeNodeBase<TNode>,ITreeNode<TNode>{

    protected TreeNodeBase() { }

    #region ITreeNode interface
    public TNode? Parent { get; }
    public IEnumerable<TNode> Children { get; }
    #endregion
    
    protected IEnumerable<TNode> ChildNodes;
    
    protected abstract IEnumerable<TNode> SetupInnerChildCollection();

    protected virtual IEnumerable<TNode> SetupPublicChildCollection(IEnumerable<TNode> innerCollection)
        => innerCollection.AsReadOnly();

    protected virtual bool CanAddChildNode(TNode child) { ...}

    protected virtual void InsertChildCore(int index, TNode child,Action<IEnumerable<TNode>,int,TNode>? action = null) {...}

    protected virtual void SetChildCore(int index, TNode child, Action<IEnumerable<TNode>, int, TNode>? action = null) {...}

    protected virtual void RemoveChildCore(TNode child,Action<IEnumerable<TNode>,TNode>? action = null) {...}
    
    protected virtual void ShiftChildCore(int oldIndex,int newIndex,Action<IEnumerable<TNode>,int,int>? action = null) {...}

    protected virtual void ClearChildCore(Action<IEnumerable<TNode>>? action = null) {...}

    protected virtual void Dispose(bool disposing) {...}
}
```
### 子ノードコレクションのカスタマイズ
1. `SetupInnerChildCollection`メソッドで指定したコレクションが`ChildNodes`プロパティとして設定されます。  
1. `ChildNodes`プロパティが内部処理で直接操作されるコレクションです。
1. `SetupPublicChildCollection`メソッドは引数に`ChildNodes`をとり、戻り値が`Children`として外部に公開されます。

内部コレクションと公開用コレクションを分けることで以下のメリットがあります。  
+ 内部コレクションに、`HashSet`、`LinkedList`、`ObservableCollection`など最適なコレクションを指定できる 
+ ダウンキャストによる、意図しない子ノードコレクションの変更を回避

カスタマイズ例を二つ示します。

#### 例１. 内部コレクションに`ObservableCollection`、公開用コレクションに`ReadOnlyObservableCollection`を指定する。
```c#
public class Example1TreeNode : TreeNodeBase<Example1TreeNode> {
    
    protected override IEnumerable<Example1TreeNode> SetupInnerChildCollection() 
        => new ObservableCollection<Example1TreeNode>();

    protected override IEnumerable<Example1TreeNode> SetupPublicChildCollection(IEnumerable<Example1TreeNode> innerCollection) 
        => new ReadOnlyObservableCollection<Example1TreeNode>((innerCollection as ObservableCollection<Example1TreeNode>)!);

    public new ReadOnlyObservableCollection<Example1TreeNode> Children 
        => (base.Children as ReadOnlyObservableCollection<Example1TreeNode>)!;
}
```
公開用コレクションは`ITreeNode.Children`プロパティを通して公開されるので`IEnumerable`型にアップキャストされます。  
`ReadOnlyObservableCollection`のまま公開するには、`Children`プロパティを隠蔽することで可能です。

#### 例２. 内部コレクションに`HashSet`を指定する。
```c#
public class Example2TreeNode : TreeNodeBase<Example2TreeNode> {
	protected override IEnumerable<Example2TreeNode> SetupInnerChildCollection()
		=> new HashSet<Example2TreeNode>();
}
```

### 追加・削除処理
子ノードコレクションの追加・削除を行うにあたり、内部コレクションの型に合わせた操作方法を指定できます。  
デフォルトの処理過程では、`ChildNodes`を`ICollection`型や`IList`型にダウンキャストしています。
もし`SetupInnerChildCollection`メソッドで指定したコレクションがこれらのインターフェイスを実装していない場合、変更が必要です。  
引数`action`によって変更可能で、`null`指定でデフォルトの操作が実行されます。（デフォルトの操作はXMLコメントに記載）

![alt text](Images/image.png)

`InsertChildCore`メソッドの引数`action`は、デフォルトでは内部コレクションを`IList`型にダウンキャストします。  
よって上記のように、内部コレクションに`HashSet`型を指定した場合は、以下のようにカスタマイズします。
```c#
public class Example2TreeNode : TreeNodeBase<Example2TreeNode> {
	protected override IEnumerable<Example2TreeNode> SetupInnerChildCollection()
		=> new HashSet<Example2TreeNode>();

	protected override void InsertChildCore(int index, Example2TreeNode child, Action<IEnumerable<Example2TreeNode>, int, Example2TreeNode>? action = null) {
		action ??= (collection, idx, node) => ((ICollection<Example2TreeNode>)collection).Add(node); 
		base.InsertChildCore(index, child, action);
	}
	public Example2TreeNode AddChild(Example2TreeNode child) {
		this.InsertChildCore(0, child);
		return this;
	}
}
```
`HashSet`型でも処理できるように`ICollection`へダウンキャストして追加処理を行うよう、デフォルトの処理方法を変更しています。  
`action ??= (collection, idx, node) =>...`としている理由は、他のメソッドや派生した先にて、個別に指定した操作方法を優先させるためです。  

### 追加の可否
`CanAddChildNode`メソッドは、追加することによって循環または兄弟ノードとの重複が発生するかどうかをチェックします。  
`InsertChildCore`、`SetChildCore`の処理過程で呼び出されます。

## `GeneralTreeNode`
追加・削除メソッドを公開している多分木です。  
以下のように`CanAddChildNode`メソッドをオーバーライドしており、子ノードコレクションに`null`を追加できません。  
```c#
protected override bool CanAddChildNode(TNode child) {
    if (child == null) return false;
    return base.CanAddChildNode(child);
}
```
`IMutableTreeNode`の実装によって、Tryメソッドなどの編集に関する拡張メソッドが利用可能です。  
ツリー構造のデータを扱うとき、最も使いやすいクラスかと思います。

## `ObservableGeneralTreeNode`
`IObservableTreeNode`を実装した多分木です。  
`GeneralTreeNode`同様、子ノードコレクションに`null`の追加はできません。  
`ObservableGeneralTreeNode.Children`プロパティは`IEnumerable`型を返しますが、インスタンス自体は`ReadOnlyObservableCollection`型です。  

各ノードにて`Structurechanged`イベントを購読でき、ツリー内の、どのノードがどう変化したかを観測できます。  
イベント引数は、全てのノード共通で受け取れる情報に加え、購読したノードから見て祖先ノードに変更があった場合は`AncestorInfo`、子孫ノードに変更があった場合は`DescendantInfo`を取得できます。  
[ITreeNode.cs](https://github.com/Houzkin/TreeStructures/blob/master/src/TreeStructuresStd/TreeNode/ITreeNode.cs#L51)
```c#
public interface IObservableTreeNode<TNode> : ITreeNode<TNode>
    where TNode : IObservableTreeNode<TNode> {
    /// <summary>Called by <see cref="StructureChangedEventExecutor{TNode}"/> when the tree structure changes.</summary>
    void OnStructureChanged(StructureChangedEventArgs<TNode> e);
    /// <summary>Notification event for when the tree structure changes.</summary>
    event EventHandler<StructureChangedEventArgs<TNode>>? StructureChanged;
}
```
簡易的なクラスを定義して、どういった通知が受け取れるのか示します。  
```c#
public class ObservableNamedNode: ObservableGeneralTreeNode<ObservableNamedNode> {
    public string Name { get; set; }
    public override string ToString() => this.Name;
}
```
サンプルとして使用するツリー構造を組立て、各ノードを購読します。
```c#
var nodesDic = "ABCDEFGHI".ToCharArray().Select(x => x.ToString()).ToDictionary(x => x, x => new ObservableNamedNode() { Name = x });
var root = nodesDic.Values.AssembleAsNAryTree(2);
Console.WriteLine(root.ToTreeDiagram(x => x.Name));
/*
A
├ B
│ ├ D
│ │ ├ H
│ │ └ I
│ └ E
└ C
  ├ F
  └ G
*/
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

PropertyChangedEventHandler propertyChangedHdlr = (s, e) => {
    if(e.PropertyName == "Parent")
        Console.WriteLine($"sender:{s} Parent Changed.\n");
};

foreach (var node in root.PreOrder()) {
    node.StructureChanged += structreChangedHdlr;
    node.PropertyChanged += propertyChangedHdlr;
}
```
### 削除時の通知
```c#
Console.WriteLine("Remove node D");
nodesDic["B"].RemoveChild(nodesDic["D"]);
Console.WriteLine(root.ToTreeDiagram(x => x.Name));
```
![alt text](Images/remove_nodeD.jpg)  
![alt text](Images/remove_nodeD_Console.jpg)  

node A,B、node C,E,F,G、node D,H,I はそれぞれ同じ通知内容になっています。  

**node A,B** は <font color="DodgerBlue">IsDescendantChanged が true</font> となって DescendantInfo を表示。  
**node C,E,F,G** は、変更のあった node D の、祖先でも子孫でもないので IsAncestorChanged、IsDescendantChanged ともに False。  
切り離された **node D,H,I** は <font color="DeepPink">IsAncestorChanged が true</font> となり AncestorInfo を表示しています。  

### 追加時の通知
```c#
Console.WriteLine("Add node D as a child node to node E.");
nodesDic["E"].AddChild(nodesDic["D"]);
Console.WriteLine(root.ToTreeDiagram(x => x.Name));
```
![alt text](Images/add_nodeD.jpg)  
![alt text](Images/add_nodeD_Console.jpg)  

**node A,B,E** は子孫に変更があったので <font color="DodgerBlue">IsDescendantChanged が true</font> となり、  
**node C,F,G** は共にfalse、  
**node D,H,I** は祖先に変更があったので <font color="DeepPink">IsAncestorChanged が true</font> です。  

### 移動時の通知
```c#
Console.WriteLine("Move node E to be a child node of node C.");
nodesDic["C"].AddChild(nodesDic["E"]);
Console.WriteLine(root.ToTreeDiagram(x => x.Name));
```
![alt text](Images/move_nodeE.jpg)  
![alt text](Images/move_nodeE_Console.jpg)  
ツリー全体(node A)から見てnode E がツリー内を移動したので TreeAction は <font color="MediumSeaGreen">Move</font>  
node B から見てSubTreeから離れたので SubTreeAction は <font color="MediumPurple">Leave</font>  
node C から見てSubTree外から加わったので SubTreeAction は <font color="OrangeRed">Join</font>  

ツリー内の移動なのでnode E,D,H,Iから見て <font color="Red">IsRootChanged は False</font> となります。

## `NAryTreeNode`
子ノードコレクションの要素数を、初期化時またはコンストラクタで指定した数に固定します。  
```c#
public class CustomNaryTreeNode : NAryTreeNode<CustomNaryTreeNode> {
	public CustomNaryTreeNode(int nary) : base(nary) { }
	public CustomNaryTreeNode() : base(2) { }
	public string Name { get; set; }
}
```
デフォルトでは内部コレクションに配列を使用していますが、  
`protected override IEnumerable<TNode> SetupChildCollection() => new List<TNode>();`  
とすることで子ノードコレクションをリスト型で初期化できます。  

要素数を固定するにあたり、２つ注意点があります。
+ 追加・削除によって子ノードコレクションの長さは変化しない
+ `null`の要素は列挙されない

空の要素にはデフォルトで`null`が設定されています。  
要素を追加すると`null`の位置に追加されていき、削除すると`null`に置き換えられます。  
`null`の要素がない状態で`AddChild`メソッドで追加しようとしても追加できません。  
追加できたかどうか、結果を取得したい場合は`TryAddChild`メソッドを使用してください。  

要素数を2つに固定して、三分木の組立てを試みます。
```c#
var lst = "ABCDEFGH".ToCharArray().Select(x => new CustomNaryTreeNode(2) { Name = x.ToString()});
var root = lst.AssembleAsNAryTree(3);
Console.WriteLine(root.ToTreeDiagram(x => $"{x.Name}, BranchIndex: {x.BranchIndex()}"));
/*
A, BranchIndex: -1
├ B, BranchIndex: 0
│ ├ E, BranchIndex: 0
│ └ F, BranchIndex: 1
└ C, BranchIndex: 1
  └ H, BranchIndex: 0
*/
```
3つ目の要素は追加できないので、ノードD、G は追加されていません。  
次のコードで、ノードBを削除します。
```c#
root.RemoveAllChild(x=>x.Name == "B");
Console.WriteLine(root.ToTreeDiagram(x => $"{x.Name}, BranchIndex: {x.BranchIndex()}"));
Console.WriteLine("In-Order:" + string.Join(",", root.InOrder().Select(x=>x.Name)));
/*
A, BranchIndex: -1
└ C, BranchIndex: 1
  └ H, BranchIndex: 0

In-Order:A,H,C
*/
```
ノードBが削除されても、ノードCのインデックスは1のままです。  

`Convert`メソッドで`NAryTree`へ変換する、または`AssembleTree`メソッドで`NaryTree`を組立てる時は、インデックスも指定する必要があります。
```c#
var dic = root.ToNodeMap(x=>x.Name);
foreach(var pair in dic) 
    Console.WriteLine($"key:{pair.Key}, value:{pair.Value}");
/*
key:[], value:A
key:[1], value:C
key:[1,0], value:H
*/

var root1 = dic.AssembleTree(
    x => new CustomNaryTreeNode(2) { Name = x.ToString() }, 
    (p, c, i) => p.SetChild(i, c));
Console.WriteLine(root1.ToTreeDiagram(x => $"{x.Name}, BranchIndex: {x.BranchIndex()}"));
Console.WriteLine("In-Order:" + string.Join(",", root1.InOrder().Select(x=>x.Name)));
/*
A, BranchIndex: -1
└ C, BranchIndex: 1
  └ H, BranchIndex: 0

In-Order:A,H,C
*/

```
比較として、インデックスを指定しなかった結果と、`GeneralTree`に変換した結果も示します。
```c#
var root2 = dic.AssembleTree(x => new CustomNaryTreeNode(2) { Name = x});
Console.WriteLine(root2.ToTreeDiagram(x => $"{x.Name}, BranchIndex: {x.BranchIndex()}"));
Console.WriteLine("In-Order:" + string.Join(",", root2.InOrder().Select(x=>x.Name)));
/*
A, BranchIndex: -1
└ C, BranchIndex: 0
  └ H, BranchIndex: 0

In-Order:H,C,A
*/

// NAry tree -> General tree
var root3 = root.Convert(x => new NamedNode() { Name = x.Name });
Console.WriteLine(root3.ToTreeDiagram(x => $"{x.Name}, BranchIndex: {x.BranchIndex()}"));
Console.WriteLine("In-Order:" + string.Join(",", root3.InOrder().Select(x=>x.Name)));
/*
A, BranchIndex: -1
└ C, BranchIndex: 0
  └ H, BranchIndex: 0

In-Order:H,C,A
*/
```
インデックスを指定しない場合、先頭から順に子ノードを追加していくため`BranchIndex`を再現できません。  
`GeneralTree`は、インデックス0の要素が`null`、という状態を表現できません。


### `null`を列挙・表示する

前述にて、`null`は列挙しないとしましたが、表示または列挙する方法は用意しています。  
以下のツリーを使って説明します。  
```c#
var root = new Dictionary<NodeIndex, CustomNaryTreeNode>() {
    [new NodeIndex()] = new CustomNaryTreeNode(3) { Name = "A" },
    [new NodeIndex(0)] = new CustomNaryTreeNode(2) { Name = "B" },
    [new NodeIndex(1)] = new CustomNaryTreeNode(2) { Name = "C" },
    [new NodeIndex(0, 1)] = new CustomNaryTreeNode(0) { Name = "D" },
    [new NodeIndex(1, 1)] = new CustomNaryTreeNode(2) { Name = "E" },
}.AssembleTree((p, c, i) => p.SetChild(i, c));

Console.WriteLine(root.ToTreeDiagram(x => $"{x.Name} branchIndex:{x.BranchIndex()}"));
/*
A branchIndex:-1
├ B branchIndex:0
│ └ D branchIndex:1
└ C branchIndex:1
  └ E branchIndex:1
*/
```
表示する方法としては、`ToTreeDiagram`メソッドの引数にて、`null`だった時の表示を指定します。
```c#
Console.WriteLine(root.ToTreeDiagram(x => x.Name,"empty"));
/*
A
├ B
│ ├ empty
│ └ D
├ C
│ ├ empty
│ └ E
│   ├ empty
│   └ empty
└ empty
*/
```
列挙する方法としては、`ReadOnlyValuedTreeNode`を経由することで列挙できます。
```c#
Console.WriteLine(root.AsValuedTreeNode(x => x).ToTreeDiagram(x => x.Value?.Name ?? "null"));
/*
A
├ B
│ ├ null
│ └ D
├ C
│ ├ null
│ └ E
│   ├ null
│   └ null
└ null
*/
Console.WriteLine($"InOrder(do not ignore null): {string.Join(',', root.AsValuedTreeNode(x => x).InOrder().Select(x => x.Value?.Name ?? "null"))}");
Console.WriteLine($"InOrder(ignore null)       : {string.Join(',', root.InOrder().Select(x => x.Name))}");
/*
InOrder(do not ignore null): null,B,D,A,null,C,null,E,null,null
InOrder(ignore null)       : B,D,A,C,E
*/
```

## Disposeの挙動
派生先にて破棄処理が必要になった場合は、  
`protected virtual void Dispose(bool disposing)`を使用してください。  
対象となったノードとその子孫ノードが破棄されます。
```c#
public class DisposableNode 
    : ObservableGeneralTreeNode<DisposableNode>, IDisposable {

	public string Name { get; set; }

	public override string ToString() => this.Name;

	private bool disposedValue;
	protected override void Dispose(bool disposing) {
		if (disposedValue) return;
		if (disposing) {
			Console.WriteLine($"Start disposing {this.Name}.");
		}
		base.Dispose(disposing);
		Console.WriteLine($"Finished disposing {this.Name}.");
		disposedValue = true;
	}
	public void Dispose() {
		Dispose(disposing: true);
		GC.SuppressFinalize(this);
	}
}
```
次のコードで破棄処理の過程を示します。
```c#
var nodesDic = "ABCD".ToCharArray().Select(x => x.ToString()).ToDictionary(x => x, x => new DisposableNode() { Name = x });
var root = nodesDic.Values.AssembleAsNAryTree(1);

EventHandler<StructureChangedEventArgs<DisposableNode>> structreChangedHdlr = (s, e) => {
    if (s == e.Target && e.IsAncestorChanged) {
        Console.WriteLine($"sender:{e.Target} ,TreeAction:{e.TreeAction}");
    }
};
foreach (var node in root.PreOrder()) {
    node.StructureChanged += structreChangedHdlr;
}
Console.WriteLine(root.ToTreeDiagram(x => x.Name));
/*
A
└ B
  └ C
    └ D
*/

nodesDic["B"].Dispose();
/*
Start disposing B.
Start disposing D.
sender:D ,TreeAction:Leave
Finished disposing D.
Start disposing C.
sender:C ,TreeAction:Leave
Finished disposing C.
sender:B ,TreeAction:Leave
Finished disposing B.
*/

Console.WriteLine(root.ToTreeDiagram(x => x.Name));
/*
A
*/
```
ノードBの破棄処理の過程で、子孫ノードを末端から順に破棄・切り離し処理が実行されました。  
+ ノードB：破棄開始
    + ノードD：破棄開始
    + ノードD：親ノードから離脱
    + ノードD：破棄完了
    + ノードC：破棄開始
    + ノードC：親ノードから離脱
    + ノードC：破棄完了
+ ノードB：親ノードから離脱
+ ノードB：破棄完了

|処理過程|処理範囲|順序|
|--:|:--:|:--:|
|破棄開始|対象と子孫（レベルオーダーの逆順）|B,D,C|
|切り離し|子孫（レベルオーダーの逆順）と対象|D,C,B|
|破棄完了|子孫（レベルオーダーの逆順）と対象|D,C,B|

`Dispose`が呼ばれる順はB,D,C（`Dispose`を直接呼ばれたノード、レベルオーダーの逆順）、  
切り離される順はD,C,B（レベルオーダーの逆順）、  
`Dispose`処理が完了する順もD,C,Bとなります。

派生先にて`IDisposable`を実装している場合、子孫に`IDisposable`を実装していないノードが存在するツリー構造が組み上がることも考えられます。  
その場合は祖先ノードが破棄されると、`IDisposable`を実装していないノードは切り離し処理のみ実行されます。
```c#
public class DspObsNamedNode : ObservableNamedNode, IDisposable {
	private bool disposedValue;
	protected override void Dispose(bool disposing) {
		if (disposedValue) return;
		if (disposing) {
			Console.WriteLine($"Start disposing {this.Name}.");
		}
		base.Dispose(disposing);
		Console.WriteLine($"Finished disposing {this.Name}.");
		disposedValue = true;
	}
	public void Dispose() {
		Dispose(disposing: true);
		GC.SuppressFinalize(this);
	}
}
```
```c#
var dic = new List<ObservableNamedNode>() {
	new DspObsNamedNode(){ Name = "A" },
	new DspObsNamedNode(){ Name = "B" },
	new ObservableNamedNode(){ Name = "C" },
	new ObservableNamedNode(){ Name = "D" },
	new DspObsNamedNode(){ Name = "E" },
}.ToDictionary(x => x.Name, x => x);

var root = dic.Values.AssembleAsNAryTree(1);

EventHandler<StructureChangedEventArgs<ObservableNamedNode>> structreChangedHdlr = (s, e) => {
	if (s == e.Target && e.IsAncestorChanged) {
		Console.WriteLine($"sender:{e.Target} ,TreeAction:{e.TreeAction}");
	}
};
foreach (var node in root.PreOrder()) {
	node.StructureChanged += structreChangedHdlr;
}
Console.WriteLine(root.ToTreeDiagram(x => x.Name));
/*
A
└ B
  └ C
    └ D
      └ E
*/
(dic["B"] as DspObsNamedNode)?.Dispose();
/*
Start disposing B.
Start disposing E.
sender:E ,TreeAction:Leave
Finished disposing E.
sender:D ,TreeAction:Leave
sender:C ,TreeAction:Leave
sender:B ,TreeAction:Leave
Finished disposing B.
*/

Console.WriteLine(root.ToTreeDiagram(x => x.Name));
/*
A
*/
```