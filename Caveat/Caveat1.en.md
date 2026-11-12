# Caveats

+ [Wrapping a Hierarchical Structure Containing a Cycle](#wrapping-a-hierarchical-structure-containing-a-cycle)
+ [Demonstrating a Cycle with TreeNode](#demonstrating-a-cycle-with-treenode)

## Wrapping a Hierarchical Structure Containing a Cycle

The following code wraps the hierarchy while `layerA` and `layerC` form a cycle, using each of them in turn as the root of a wrapper node.

```c#
var layerA = new NamedLayer() { Name = "A" };
var layerB = new NamedLayer() { Name = "B" };
var layerC = new NamedLayer() { Name = "C" };
var layerD = new NamedLayer() { Name = "D" };

layerA.ChildLayers.Add(layerB);
layerA.ChildLayers.Add(layerC);
layerA.ChildLayers.Add(layerD);
layerC.ChildLayers.Add(layerA);//cycle

var wrpr1 = layerA.AsValuedTreeNode(x => x.ChildLayers, x => x);
Console.WriteLine(wrpr1.ToTreeDiagram(x => x.Value.Name));
Console.WriteLine($"PreOrder: {string.Join(',', wrpr1.PreOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"PostOrder: {string.Join(',', wrpr1.PostOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"LevelOrder: {string.Join(',', wrpr1.LevelOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"InOrder: {string.Join(',', wrpr1.InOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"Leafs: {string.Join(',', wrpr1.Leafs().Select(x => x.Value.Name))}");
Console.WriteLine($"Upstream: {string.Join(',', wrpr1.Upstream().Select(x => x.Value.Name))}");
/*
A
├ B
├ C
└ D

PreOrder: A,B,C,D
PostOrder: B,A,C,D   <- Discrepancy with the tree diagram
LevelOrder: A,B,C,D
InOrder: B,A,C,D
Leafs: B,A,D   <- Discrepancy with the tree diagram
Upstream: A
*/

var wrpr2C = layerC.AsValuedTreeNode(x => x.ChildLayers, x => x);
Console.WriteLine(wrpr2C.ToTreeDiagram(x => x.Value.Name));
Console.WriteLine($"PreOrder: {string.Join(',', wrpr2C.PreOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"PostOrder: {string.Join(',', wrpr2C.PostOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"LevelOrder: {string.Join(',', wrpr2C.LevelOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"InOrder: {string.Join(',', wrpr2C.InOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"Leafs: {string.Join(',', wrpr2C.Leafs().Select(x => x.Value.Name))}");
Console.WriteLine($"Upstream: {string.Join(',', wrpr2C.Upstream().Select(x => x.Value.Name))}");
/*
C
└ A
  ├ B
  └ D

PreOrder: C,A,B,D
PostOrder: B,C,D,A   <- Discrepancy with the tree diagram
LevelOrder: C,A,B,D
InOrder: B,A,C,D   <- Discrepancy with the tree diagram
Leafs: B,C,D   <- Discrepancy with the tree diagram
Upstream: C
*/
```

Duplicate nodes are excluded during node enumeration, so an infinite loop does not occur.  
However, the results of `PostOrder`, `InOrder`, and `Leafs` enumeration differ from the tree diagram.  
The `ToTreeDiagram` method enumerates nodes internally by using `PreOrder`. These differences arise from which node is accessed first during traversal in each method.

Also, as shown below, you can access a wrapper at a position that was excluded from the enumeration by accessing it through the `Children` property or by starting enumeration from the wrapper for `layerA`.

```c#
Console.WriteLine(string.Join(",",
    wrpr2C.LevelOrder().First(x => x.Value.Name == "A")
    .Children.Select(x => x.Value.Name)));
//B,C,D

var wrpr2A = wrpr2C.LevelOrder().First(x=>x.Value.Name == "A");
Console.WriteLine(wrpr2A.ToTreeDiagram(x => x.Value.Name));
Console.WriteLine($"PreOrder: {string.Join(',', wrpr2A.PreOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"PostOrder: {string.Join(',', wrpr2A.PostOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"LevelOrder: {string.Join(',', wrpr2A.LevelOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"InOrder: {string.Join(',', wrpr2A.InOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"Leafs: {string.Join(',', wrpr2A.Leafs().Select(x => x.Value.Name))}");
Console.WriteLine($"Upstream: {string.Join(',', wrpr2A.Upstream().Select(x => x.Value.Name))}");
/*
A
├ B
├ C
└ D

PreOrder: A,B,C,D
PostOrder: B,A,C,D   <- Discrepancy with the tree diagram
LevelOrder: A,B,C,D
InOrder: B,A,C,D
Leafs: B,A,D   <- Discrepancy with the tree diagram
Upstream: A,C   <- Discrepancy with the tree diagram
*/
```

Possible ways to address this include converting the structure with `Convert()` or reconstructing it by using `ToNodeMap().AssembleTree()`.

```c#
var newWrpr1 = wrpr1
  .Convert(x => new NamedLayer() { Name = x.Value.Name }, (p, c) => p.ChildLayers.Add(c))
  .AsValuedTreeNode(x => x.ChildLayers, x => x);

Console.WriteLine(newWrpr1.ToTreeDiagram(x => x.Value.Name));
Console.WriteLine($"PreOrder: {string.Join(',', newWrpr1.PreOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"PostOrder: {string.Join(',', newWrpr1.PostOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"LevelOrder: {string.Join(',', newWrpr1.LevelOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"InOrder: {string.Join(',', newWrpr1.InOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"Leafs: {string.Join(',', newWrpr1.Leafs().Select(x => x.Value.Name))}");
Console.WriteLine($"Upstream: {string.Join(',', newWrpr1.Upstream().Select(x => x.Value.Name))}");
/*
A
├ B
├ C
└ D

PreOrder: A,B,C,D
PostOrder: B,C,D,A
LevelOrder: A,B,C,D
InOrder: B,A,C,D
Leafs: B,C,D
Upstream: A
*/

var newWrpr2C = wrpr2C
  .ToNodeMap(x => x.Value.Name)
  .AssembleTree(x => new NamedLayer() { Name = x }, (p, c) => p.ChildLayers.Add(c))
  .AsValuedTreeNode(x => x.ChildLayers, x => x);

Console.WriteLine(newWrpr2C.ToTreeDiagram(x => x.Value.Name));
Console.WriteLine($"PreOrder: {string.Join(',', newWrpr2C.PreOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"PostOrder: {string.Join(',', newWrpr2C.PostOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"LevelOrder: {string.Join(',', newWrpr2C.LevelOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"InOrder: {string.Join(',', newWrpr2C.InOrder().Select(x => x.Value.Name))}");
Console.WriteLine($"Leafs: {string.Join(',', newWrpr2C.Leafs().Select(x => x.Value.Name))}");
Console.WriteLine($"Upstream: {string.Join(',', newWrpr2C.Upstream().Select(x => x.Value.Name))}");
/*
C
└ A
  ├ B
  └ D

PreOrder: C,A,B,D
PostOrder: B,D,A,C
LevelOrder: C,A,B,D
InOrder: B,A,D,C
Leafs: B,D
Upstream: C
*/
```
The `Convert` and `ToNodeMap` methods use `LevelOrder` internally.

## Demonstrating a Cycle with TreeNode

Nodes in the `TreeNodeBase` hierarchy check for cycles and duplicate nodes in the `CanAddChildNode` method when a child is added.  
If you override this method, be sure to call the base class implementation.  
Otherwise, cycles and duplicate nodes may be allowed, potentially compromising the consistency of the bidirectional references between parent and child nodes.  
```c#
public class LoopNode : NamedNode {
	protected override bool CanAddChildNode(NamedNode child) {
		if (child is null) return false;
		else return true;
	}
}
```

```c#
var nodeA = new LoopNode() { Name = "A" };
var nodeB = new LoopNode() { Name = "B" };
var nodeC = new LoopNode() { Name = "C" };
var nodeD = new LoopNode() { Name = "D" };

nodeA.AddChild(nodeB)
  .AddChild(nodeC)
  .AddChild(nodeD);

nodeC.AddChild(nodeA);

Console.WriteLine(nodeA.ToTreeDiagram(x => x.Name));
/*
A
├ B
├ C
└ D
*/
Console.WriteLine(nodeC.ToTreeDiagram(x => x.Name));
/*
C
└ A
  ├ B
  └ D
*/
```

