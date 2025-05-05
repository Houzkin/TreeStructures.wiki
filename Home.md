I will provide an example and specifications for the classes defined in this library.  

[日本語](https://github.com/Houzkin/TreeStructure/wiki/Home_ja)
# Useage
## Tutorial
  + [Building a Tree Structure](https://github.com/Houzkin/TreeStructure/wiki/AssembleTreeSample)
  + [Event Notification with ObservableTreeNode](https://github.com/Houzkin/TreeStructure/wiki/NotificationStructureChanged)
  + [Constructing an N-ary Tree](https://github.com/Houzkin/TreeStructure/wiki/AssembleNaryTreeSample)
  + [Wrapper](https://github.com/Houzkin/TreeStructure/wiki/WrapperSample)
  + [BindableWrapper](https://github.com/Houzkin/TreeStructure/wiki/BindableWrapperSample)
  + [Extension Methods](https://github.com/Houzkin/TreeStructures/wiki/ExtensionMethodsSample)
      * Enumeration
      * Navigatiion
      * Editing
      * Getting Parameters
      * Predicate
      * Conversion
      * Assembly
  + [Serialize/Deserialize](https://github.com/Houzkin/TreeStructures/wiki/SerializeDeserialize)
## Internal Design and Inheritance
  + [TreeNodeBase](https://github.com/Houzkin/TreeStructures/wiki/TreeNodeBase)
  + [HierarchyWrapper](https://github.com/Houzkin/TreeStructures/wiki/HierarchyWrapper)
  + [The specification of Dispose](https://github.com/Houzkin/TreeStructures/wiki/TheSpecificationOfDispose)

## Peripheral Objects
TreeStructures.Result;
  + [ResultWithValue](https://github.com/Houzkin/TreeStructures/wiki/ResultWithValue)  

TreeStructures.Utilities;
  + [UniqueOperationExcuter](https://github.com/Houzkin/TreeStructures/wiki/UniqueOperationExecutor)  

TreeStructures.Events;
  + [EventListener](https://github.com/Houzkin/TreeStructures/wiki/EventListener)  
  + [PropertyChangeProxy](https://github.com/Houzkin/TreeStructures/wiki/PropertyChangedProxy)  

TreeStructures.Collections;  
  + [ReadOnlyObservableProxyCollection](https://github.com/Houzkin/TreeStructures/wiki/ReadOnlyObservableProxyCollection)
  + [ReadOnlyObservableFilterSortCollection](https://github.com/Houzkin/TreeStructures/wiki/ReadOnlySortFilterObservableCollection)  
  + [ObservableCombinableCollection](https://github.com/Houzkin/TreeStructures/wiki/CombinableObservableCollection)
  + [ReadOnlyObservableTrackingCollection](https://github.com/Houzkin/TreeStructures/wiki/ReadOnlyObservableTrackingCollection)
  + [ImitableCollection](https://github.com/Houzkin/TreeStructures/wiki/ImitableCollection)
  + [ListAligner](https://github.com/Houzkin/TreeStructures/wiki/ListAligner_ja)

TreeStructures.Linq;  
TreeStructures.Internals;  

## Predefined Trees
  + [CategoryTree](https://github.com/Houzkin/TreeStructures/wiki/CategoryTree)
  + [ObservedPropertyTree](https://github.com/Houzkin/TreeStructures/wiki/ObservedPropertyTree)

# UML
![TreeStructures-UML-TreeNode継承図](https://github.com/user-attachments/assets/1d085a87-5e4a-44ed-bbc6-513e433f3a24)
![Index](https://github.com/user-attachments/assets/c2f81d8c-d91c-485b-8363-1884cfc70718)
![TreeStructures-UML-ObservableTreeNode](https://github.com/user-attachments/assets/d189891e-6ca0-45f0-89ad-9299e6501f84)
![TreeStructures-UML-HierarchyWrapper構成図](https://github.com/user-attachments/assets/5bfea799-d1b9-4c5c-b183-03de82c8d8a8)
![TreeStructures-UML-Collections](https://github.com/user-attachments/assets/3d76a6b5-fa97-4b35-84d0-f82c5f2eeaee)
![TreeStructures-UML-ObservedPropertyTree](https://github.com/user-attachments/assets/94599298-4388-4389-b555-e393077c5b26)
![TreeStructures-UML-CategoryTree](https://github.com/user-attachments/assets/5d17e949-cd80-4e6d-9159-18cced867368)