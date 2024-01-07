# DisposableWrapperサンプル

DisposableWrapperはDisposeされることで子孫ノードも含めてDisposeされます。  
また、`HandleRemovedChild`メソッドをoverrideしており、削除された子ノードに対してもDisposeメソッドを呼び出しています。  
これにより、派生先でリソースの開放が必要な場合でも、`protected void Dispose(bool disposing)`をoverrideすることで対処可能です。

DisposeされたWrapperノードは全て分解された状態になります。 
以下、Wrapperの比較。
```c#
public interface IMemberNode {
	string MemberName { get; }
	int Followers { get; }
}
public class ObservableMemberNode : ObservableGeneralTreeNode<ObservableMemberNode>, IMemberNode {
	public ObservableMemberNode(string name){
		MemberName = name;
		this.StructureChanged += Member_StructureChanged;
	}

	private void Member_StructureChanged(object? sender, StructureChangedEventArgs<ObservableMemberNode> e) {
		if(e.IsDescendantChanged && e.DescendantInfo!.SubTreeAction != TreeNodeChangedAction.Move){
			this.RaisePropertyChanged(nameof(Followers));
		}
	}

	public string MemberName { get; }
	public int Followers => this.Preorder().Count() - 1;
}
```

上記クラスを定義したうえで、WrapperクラスとDisposableWrapperクラスの挙動を比較してみます。
```c#
public class MemberWrapper<TSrc> : TreeNodeWrapper<TSrc,MemberWrapper<TSrc>> where TSrc:class,ITreeNode<TSrc>,IMemberNode{

	public MemberWrapper(TSrc member) : base(member) { }

	protected override MemberWrapper<TSrc> GenerateChild(TSrc sourceChildNode) {
		return new MemberWrapper<TSrc>(sourceChildNode);
	}

	public string MemberName=>Source.MemberName;

	public int Followers => Source.Followers;

	public int WrappingFollowers => this.Preorder().Count() - 1;
}
public class DisposableMemberWrapper<TSrc>:DisposableTreeNodeWrapper<TSrc,DisposableMemberWrapper<TSrc>>
where TSrc:class, ITreeNode<TSrc>,IMemberNode{ 

	public DisposableMemberWrapper(TSrc member):base(member){ }

	protected override DisposableMemberWrapper<TSrc> GenerateChild(TSrc sourceChildNode) {
		return new DisposableMemberWrapper<TSrc>(sourceChildNode);
	}

	public string MemberName => Source.MemberName;

	public int Followers => Source.Followers;

	public int WrappingFollowers => this.Preorder().Count() - 1;
}

internal class SampleE {
	public static void Method(){
		var members = "ABCDEFGHIJ".ToCharArray().Select(x=>x.ToString()).ToDictionary(x => x, x => new ObservableMemberNode(x));

		var memberRoot = members.Values.AssembleAsNAryTree(2);

		var wrpMemberRt = new MemberWrapper<ObservableMemberNode>(memberRoot);

		var dispoWrpMemberRt = new DisposableMemberWrapper<ObservableMemberNode>(memberRoot);

		Console.WriteLine("initial state of Wrapper");
		Console.WriteLine(wrpMemberRt.ToTreeDiagram(x => $"name:{x.MemberName}, Followers:{x.Followers}"));

		Console.WriteLine("initial state of DisposableWrapper.");
		Console.WriteLine(dispoWrpMemberRt.ToTreeDiagram(x => $"name:{x.MemberName}, Followers:{x.Followers}, IsDisposed:{x.IsDisposed}"));

		var wrpB = wrpMemberRt.Preorder().First(x => x.MemberName == "B");
		var dspWrpB = dispoWrpMemberRt.Preorder().First(x=> x.MemberName == "B");

		Console.WriteLine("remove node B\n");
		memberRoot.Levelorder().First(x => x.MemberName == "B").TryRemoveOwn();

		Console.WriteLine("each root wrappers");
		Console.WriteLine(wrpMemberRt.ToTreeDiagram(x => $"name:{x.MemberName}, Followers:{x.Followers}"));
		Console.WriteLine(dispoWrpMemberRt.ToTreeDiagram(x => $"name:{x.MemberName}, Followers:{x.Followers}, IsDisposed:{x.IsDisposed}"));


		Console.WriteLine("each nodeB wrappers");
		Console.WriteLine(wrpB.ToTreeDiagram(x => $"name:{x.MemberName}, Followers:{x.Followers}"));
		Console.WriteLine(dspWrpB.ToTreeDiagram(x => $"name:{x.MemberName}, Followers:{x.Followers}, IsDisposed:{x.IsDisposed}"));


		Console.WriteLine("Dispose nodeC wrapper");
		dispoWrpMemberRt.Preorder().First(x => x.MemberName == "C").Dispose();
		Console.WriteLine(dispoWrpMemberRt.ToTreeDiagram(x => $"name:{x.MemberName}, Followers:{x.Followers}, IsDisposed:{x.IsDisposed}"));
	}
}
```
![screenshot 31](https://github.com/Houzkin/TreeStructures/assets/12586097/e9615c5c-a2e4-4d93-8db0-3a35ad495af8)
![screenshot 32](https://github.com/Houzkin/TreeStructures/assets/12586097/b3369cb8-0270-40b2-8357-71f7a1e34b08)


破棄されたWrapperノードはソースとの連動も停止します。
