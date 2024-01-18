# HierarchyWrapper
階層構造をなすオブジェクトをTreeNodeとしてラップするオブジェクトです。  
ITreeNodeで定義されたプロパティに加え、以下のメンバーを定義しています。  
```c#
public abstract class HierarchyWrapper<TSrc,TWrpr>
    : ITreeNode<TWrpr>, IEquatable<HierarchyWrapper<TSrc,TWrpr>>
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
SourceChildrenプロパティをoverrideして、ソースの子ノードとなるコレクションを指定します。  
SetupPublicChildCollectionではSourceChildrenの各要素をWrapperに変換した連動可能なコレクションを引数に、外部に公開するコレクションをカスタマイズできます。  
GenerateChildメソッドはソース子ノードの要素からWrapperを生成します。  
ソース子ノードの変更により削除されたWrapperは、HandleRemovedChildメソッドで処理を記述できます。  

## CombinableChildWrapperCollection
ラッパーノードの親ノードと子ノードの相互参照はCombinableChildWrapperCollectionで設定されます。  
CombinableChildWrapperCollectionは、CombinableObservableCollectionを継承しています。  
この仕様にした意図としては、TreeViewやMenuItemとしてバインドした時、常に最後尾に表示される項目を設定するなど、
ラップしている子ノードとは別に、ノードの追加または削除を可能にすることが目的です。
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
このクラスは`IEquatable<TWrpr>`を実装しており、ラップしているSourceで同一性を比較しています。  
注意点としては、HierarchyWrapperがnullをラップしていた場合です。  
下記に示す通り、nullをラップしている異なるインスタンスのラッパーは必ず異なるオブジェクトとして扱われます。  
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
この仕様によるデメリット：  
実装次第で無限ループが生じる。  
メリット：  
ラップ時、ダミーのルートノードなど特殊な役割を持ったノードをnullをラップするノードとした場合、子孫ノードにnullをラップするノードがあっても列挙される。  
同様に、NAryTreeNodeをラップ時、nullであったらEmptyNodeを生成するとした場合、Levelorder()などでそれぞれのEmptyNodeが列挙される。

何れも、拡張メソッドEvolve()で「同一のノードは複数回列挙されない」という仕様によるものです。

## ラッパーレベルで無限ループを発生させてみる
NAryTreeNodeの使用例で定義したNamedBinaryのラッパーで実演してみます。  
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
以下のコードを実行すると無限ループが発生します。
```c#
public static void MethodF2() {
	var ndA = new NamedBinaryNode() { Name = "A" };
	ndA.Right = new NamedBinaryNode() { Name = "B" };

	var wpr = new BinaryWrpr(ndA);

	Console.WriteLine(wpr.ToTreeDiagram(x => x.Name));//infinite loop
}
```
## 循環のある階層構造をラップしてみる
Wrapperサンプルで使用したOtherHierarchyオブジェクトを使って、循環のある階層構造をラップした場合を示してみます。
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


無限ループは発生しませんが、Posorder,Inorder,Leafsの列挙は間違っています。  
以下のように、ConvertまたはToNodeMap→AssembleTreeによって再構築することで正しく表示することができます。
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
