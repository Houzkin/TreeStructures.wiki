# 枝の数を固定するNAryTreeNode
NAryTreeNodeはBranchの数を初期化時に指定した数に固定します。  
空の枝には null が設定されています。  
AddChildしても子ノードコレクションの要素数は増えません。nullの枝に設定されていくだけです。  

NAryTreeNodeから派生したBinaryTreeNodeを使用してみます。
```c#
public class NamedBinaryNode : BinaryTreeNode<NamedBinaryNode> {
    public string Name { get; set; }
}
internal class SampleC {
    public static void Method1() {

        Console.WriteLine("Create a binary tree.");
        var A = new NamedBinaryNode() { Name = "A" };
        var B = new NamedBinaryNode() { Name = "B" };
        var C = new NamedBinaryNode() { Name = "C" };
        var D = new NamedBinaryNode() { Name = "D" };
        var E = new NamedBinaryNode() { Name = "E" };
        var F = new NamedBinaryNode() { Name = "F" };
        var G = new NamedBinaryNode() { Name = "G" };

        A.Left = B;
        A.Right = C;
        B.Right = D;
        D.Left = E;
        C.Right = F;
        F.Left = G;

        Console.WriteLine(A.ToTreeDiagram(x => x.Name));
        Console.WriteLine($"Inorder:{string.Join(",", A.Inorder().Select(x => x.Name))}");
```

NAryTreeNodeはGeneralTreeNodeと違い、既に用意された枝に要素を設定していくことになります。  
拡張メソッドのConvert()、AssembleTree()でツリーを組み立てる場合はインデックスを指定する必要があるので、以下のように、要求されるインデックスを引数にとるオーバーロードを使用します。
```c#
        Console.WriteLine("\nTransform each node into a different node and assemble them.");
        var convertedRoot = A.Convert(
            x => new NamedBinaryNode() { Name = x.Name },
            (i, p, c) => p.SetChild(i, c));

        Console.WriteLine(convertedRoot.ToTreeDiagram(x => $"({x.Name})"));
        Console.WriteLine($"Inorder:{string.Join(",", convertedRoot.Inorder().Select(x => x.Name))}");

        Console.WriteLine("\nConvert the value of each node into a node map represented by a Dictionary and assemble them.");
	//Convert to a Dictionary with NodeIndex as the key.
	var dic = A.ToNodeMap(x => x.Name);
	//Assemble using NodeIndex.
	var assembledRoot = dic.AssembleTree(
            x => new NamedBinaryNode() { Name = x },
            (i, p, c) => p.SetChild(i, c));

        Console.WriteLine(assembledRoot.ToTreeDiagram(x => $"[{x.Name}]"));
        Console.WriteLine($"Inorder:{string.Join(",", assembledRoot.Inorder().Select(x => x.Name))}");
```
![screenshot 26](https://github.com/Houzkin/TreeStructures/assets/12586097/cf8e83a8-8d13-468c-a4b2-c4883d59bb66)

比較のためGeneralTreeへ変換してみます。
```c#

        Console.WriteLine("\nReassemble into nodes without fixed branches (GeneralTreeNode) for comparison.");
        var exroot = A.Convert(x => new NamedNode() { Name = x.Name });
        Console.WriteLine(exroot.ToTreeDiagram(x => x.Name));

        Console.WriteLine($"Inorder:{string.Join(",", exroot.Inorder().Select(x => x.Name))}");
    }
}
```
![screenshot 27](https://github.com/Houzkin/TreeStructures/assets/12586097/6aa46167-44b9-442d-bf45-c17376dd734b)

ツリーの表示は同じですがGeneral Treeの場合はLeftがnullの状態というのを再現できないのでInorderの順序も再現できません。