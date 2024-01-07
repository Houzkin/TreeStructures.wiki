# ObservableTreeNodeの通知内容
以下のコードを実行します。
```c#
public class ObservableNamedNode: ObservableGeneralTreeNode<ObservableNamedNode> {
    public string Name { get; set; }
    public override string ToString() {
        return this.Name;
    }
}

public static class SampleB {
    public static void Method() {
        Console.WriteLine("Building a collection as an N-ary tree.");

        var nodesDic = "ABCDEFGHI".ToCharArray().Select(x => x.ToString()).ToDictionary(x => x, x => new ObservableNamedNode() { Name = x });
        var root = nodesDic.Values.AssembleAsNAryTree(2);
        //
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

        foreach (var node in root.Preorder()) {
            node.StructureChanged += structreChangedHdlr;
            node.PropertyChanged += propertyChangedHdlr;
            node.Disposed += disposedHdlr;
        }

        Console.WriteLine("Remove node D\n");
        nodesDic["B"].RemoveChild(nodesDic["D"]);
        Console.WriteLine(root.ToTreeDiagram(x => x.Name));

        Console.WriteLine("Add node D as a child node to node E.\n");
        nodesDic["E"].AddChild(nodesDic["D"]);
        Console.WriteLine(root.ToTreeDiagram(x => x.Name));

        Console.WriteLine("Move node E to be a child node of node C.\n");
        nodesDic["C"].AddChild(nodesDic["E"]);
        Console.WriteLine(root.ToTreeDiagram(x => x.Name));

        Console.WriteLine("Dispose node E \n");
        nodesDic["E"].Dispose();
        Console.WriteLine(root.ToTreeDiagram(x => x.Name));
    }
}
```
## イベント引数の説明
全てのノード共通で通知される情報に加え、  
祖先ノードに変更があった場合は <font color="DeepPink">IsAncestorChanged = true</font> となり、AncestorInfoが格納。  
子孫ノードに変更があった場合は <font color="DodgerBlue">IsDescendantChanged = true</font> となり、DescendantInfoが格納されています。

## 削除時の通知

node A,B、node C,E,F,G、node D,H,I はそれぞれ同じ通知内容になっています。  

**node A,B** は <font color="DodgerBlue">IsDescendantChanged が true</font> となって DescendantInfo が表示。  
**node C,E,F,G** は、変更のあった node D の、祖先でも子孫でもないので IsAncestorChanged、IsDescendantChanged ともに False。  
切り離された **node D,H,I** は <font color="DeepPink">IsAncestorChanged が true</font> となり AncestorInfo が表示されています。  

## 追加時の通知
次は先ほど削除した node D を node E の子ノードに加えます。  


**node A,B,E** は子孫に変更があったので <font color="DodgerBlue">IsDescendantChanged が true</font> となり、  
**node C,F,G** は共にfalse、  
**node D,H,I** は祖先に変更があったので <font color="DeepPink">IsAncestorChanged が true</font> です。  

## 移動時の通知
node E を node C の子ノードに移動します。




ツリー全体(node A)から見てnode E がツリー内を移動したので TreeAction は <font color="MediumSeaGreen">Move</font>  
node B から見てSubTreeから離れたので SubTreeAction は <font color="MediumPurple">Deviate</font>  
node C から見てSubTree外から加わったので SubTreeAction は <font color="OrangeRed">Join</font>  

ツリー内の移動なのでnode E,D,H,Iから見て <font color="Red">RootWasChanged は False</font> となります。