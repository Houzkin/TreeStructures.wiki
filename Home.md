[日本語](./Home.ja)
# Tutorial
ver.3.0.0
## [Assembling and Converting Tree Structures](Tutorial1.en)
+ Assembling a Tree Using the Add Methods
+ Assembling an N-ary Tree
+ Assembling a Tree Using NodeIndex
+ Assembling a Tree Using NodePath
+ Assembling Multiple Trees from Adjacency List
+ Assembling Other Hierarchical Structures (Types That Do Not Implement `ITreeNode`)
+ Converting Between Tree Structures and Other Hierarchical Structures
+ Flattening a Tree to a Dictionary
+ Serialization and Deserialization

## [Editing and Traversing Tree Structures](Tutorial2.en)
+ Editing a Tree Structure
+ Traversing Nodes
+ Node Parameters
+ Retrieving Nodes
+ Searching Nodes

## [Customization by Deriving from the TreeNodeBase Hierarchy](Tutorial3.en)
+ TreeNodeBase
    + Customizing the Child Node Collection
    + Add and Remove Operations
    + Whether a Child Can Be Added
+ GeneralTreeNode
+ ObservableGeneralTreeNode
+ NAryTreeNode
    + Enumerating and Displaying null Values
+ Dispose Behavior

## [Customization by Deriving from the Wrapper Hierarchy](Tutorial4.en)
+ HierarchyWrapper / TreeNodeWrapper
+ BindableHierarchyWrapper / BindableTreeNodeWrapper
+ Dispose Behavior

## [Utilities](Tutorial5.en)
+ ResultWithValue
+ UniqueOperatorExcuter
+ EventListener
+ PropertyAccessor
+ EqualityComparer
+ Comparer
+ ReusableCompositeDisposable

## [Collections](Tutorial6.en)
+ ObservableMirrorCollection
+ ObservableFilterSortMirrorCollection
+ ObservableCombinableCollection
+ PropertyTrackingCollection
+ ImitableCollection
+ ListAligner
+ ICollectionAddRemoveObserver

## [Predefined Trees](Tutorial7.en)
+ CategoryTree
+ ReactiveCategoryTree
+ ObservedPropertyTree

# [Internal Design](InternalDesign1.en)
+ ITreeNode
    + NodeIndex and NodePath, Which Represent Positions Within a Tree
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

# [Caveats](Caveat1.en)
+ Wrapping a Hierarchical Structure Containing a Cycle
+ Demonstrating a Cycle with TreeNode