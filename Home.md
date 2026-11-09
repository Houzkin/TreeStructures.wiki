[日本語](/Houzkin/TreeStructures/wiki/Home.ja)
[日本語](../wiki/Home.ja)
[[日本語|Home.ja]]
# Tutorial
ver.3.0.0
## [Assembling and Converting Tree Structures](../wiki/Tutorial1.en)
+ Assembling a Tree Using the Add Methods
+ Assembling an N-ary Tree
+ Assembling a Tree Using NodeIndex
+ Assembling a Tree Using NodePath
+ Assembling Multiple Trees from Adjacency List
+ Assembling Other Hierarchical Structures (Types That Do Not Implement `ITreeNode`)
+ Converting Between Tree Structures and Other Hierarchical Structures
+ Serialization and Deserialization

## [Editing and Traversing Tree Structures](../wiki/Tutorial2.en)
+ Editing a Tree Structure
+ Traversing Nodes
+ Node Parameters
+ Retrieving Nodes
+ Searching Nodes

## [Customization by Deriving from the TreeNodeBase Hierarchy](../wiki/Tutorial3.en)
+ TreeNodeBase
+ GeneralTreeNode
+ ObservableGeneralTreeNode
+ NAryTreeNode
+ Dispose Behavior

## [Customization by Deriving from the Wrapper Hierarchy](../wiki/Tutorial4.en)
+ HierarchyWrapper / TreeNodeWrapper
+ BindableHierarchyWrapper / BindableTreeNodeWrapper
+ Dispose Behavior

## [Utilities](../wiki/Tutorial5.en)
+ ResultWithValue
+ UniqueOperatorExcuter
+ EventListener
+ PropertyAccessor
+ EqualityComparer
+ Comparer
+ ReusableCompositeDisposable

## [Collections](../wiki/Tutorial6.en)
+ ObservableMirrorCollection
+ ObservableFilterSortMirrorCollection
+ ObservableCombinableCollection
+ PropertyTrackingCollection
+ ImitableCollection
+ ListAligner
+ ICollectionAddRemoveObserver

## [Predefined Trees](../wiki/Tutorial7.en)
+ CategoryTree
+ ReactiveCategoryTree
+ ObservedPropertyTree

# [Internal Design](../wiki/InternalDesign1.en)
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

# [Caveats](../wiki/Caveat1.en)
+ Wrapping a Hierarchical Structure Containing a Cycle
+ Demonstrating a Cycle with TreeNode