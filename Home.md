[日本語](/Houzkin/TreeStructures/wiki/Home.ja)
[日本語](../wiki/Home.ja)
[[日本語|Home.ja]]
# Usage
ver.3.0.0
## [Assembling and Converting Tree Structures](../wiki/Tutorial1.en)
+ [Assembling a Tree Using the Add Methods](../wiki/Tutorial1.en#assembling-a-tree-using-the-add-methods)
+ Assembling an N-ary Tree
+ Assembling a Tree Using NodeIndex
+ Assembling a Tree Using NodePath
+ Assembling Multiple Trees from Adjacency List
+ Assembling Other Hierarchical Structures (Types That Do Not Implement `ITreeNode`)
+ Converting Between Tree Structures and Other Hierarchical Structures
+ Serialization and Deserialization

## Editing and Traversing Tree Structures
+ Editing a Tree Structure
+ Traversing Nodes
+ Node Parameters
+ Retrieving Nodes
+ Searching Nodes

## Customization by Deriving from the `TreeNodeBase` Hierarchy
+ TreeNodeBase
+ GeneralTreeNode
+ ObservableGeneralTreeNode
+ NAryTreeNode
+ Dispose Behavior

## Customization by Deriving from the Wrapper Hierarchy
+ HierarchyWrapper / TreeNodeWrapper
+ BindableHierarchyWrapper / BindableTreeNodeWrapper
+ Dispose Behavior

## Utilities
+ ResultWithValue
+ UniqueOperatorExcuter
+ EventListener
+ PropertyAccessor
+ EqualityComparer
+ Comparer
+ ReusableCompositeDisposable

## Collections
+ ObservableMirrorCollection
+ ObservableFilterSortMirrorCollection
+ ObservableCombinableCollection
+ PropertyTrackingCollection
+ ImitableCollection
+ ListAligner
+ ICollectionAddRemoveObserver

## Predefined Trees
+ CategoryTree
+ ReactiveCategoryTree
+ ObservedPropertyTree

# Internal Design
+ ITreeNode
    + Handling null Values and Duplicates During Enumeration
+ The TreeNodeBase Hierarchy
    + Retrun Values of IMutableTreeNode Members
    + ObservableGeneralTreeNode, Which Observes Tree Structure Changes
        + UniqueOperationExecutor, Which Controls Duplicate Operations
        + StructureChangedEventExecutor, Which Raises Tree Structure Change Notifications
+ The HierarchyWrapper Hierarchy
+ Collections
    + ImitableCollection, Which Allows Synchronization to Be Controlled
    + ObservableMirrorCollection, Which Handles Synchronization
        + ObservableCombinableCollection, Which Combines Collections
        + CombinableMirroredChildrenCollection, Which Contains a Wrapper's Child-Node Collection
        + ObservableFilterSortMirrorCollection, Which Supports Filtering and Sorting
    + PropertyTrackingCollection, Which Monitors Element Properties
+ ObservedPropertyTree, Which Monitors Specified Properties
+ NodeIndex and NodePath, Which Represent Positions Within a Tree

# Caveats
+ Wrapping a Hierarchical Structure Containing a Cycle
+ Demonstrating a Cycle with TreeNode