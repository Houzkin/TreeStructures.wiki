I will provide an example and specifications for the classes defined in this library.  

[日本語](https://github.com/Houzkin/TreeStructure/wiki/Home_ja)
# Table of Contents
* Usage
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
* Internal Design and Inheritance
  + [TreeNodeBase](https://github.com/Houzkin/TreeStructures/wiki/TreeNodeBase)
  + [HierarchyWrapper](https://github.com/Houzkin/TreeStructures/wiki/HierarchyWrapper)
  + [The specification of Dispose](https://github.com/Houzkin/TreeStructures/wiki/TheSpecificationOfDispose)

* Peripheral Objects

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

TreeStructures.Linq;  
TreeStructures.Internals;  

* Predefined Trees
  + [CategoryTree](https://github.com/Houzkin/TreeStructures/wiki/CategoryTree_ja)
  + [ObservedPropertyTree](https://github.com/Houzkin/TreeStructures/wiki/ObservedPropertyTree)

# UML
![TreeStructures-UML-TreeNode継承図](https://github.com/user-attachments/assets/9b91917b-1770-4f74-9985-2f1c3345f9c5)
![TreeStructures-UML-ObservableTreeNode](https://github.com/user-attachments/assets/22b67800-e59b-43a2-ac64-ebc5eaee51d8)
![TreeStructures-UML-HierarchyWrapper構成図](https://github.com/user-attachments/assets/408d4c32-2282-430f-a414-f5fab4c38eb3)
![TreeStructures-UML-Collections](https://github.com/user-attachments/assets/30a9abd8-4722-4809-a57d-617dcf073944)
![IndexPath](https://github.com/user-attachments/assets/30dc7cb4-8ee5-4ce6-8dbe-ce8318f1cd3b)
![TreeStructures-UML-ObservedPropertyTree](https://github.com/user-attachments/assets/345479e8-d166-4bf7-820f-1cc88329da8a)
![TreeStructures-UML-CategoryTree](https://github.com/user-attachments/assets/3e4fa60e-9f5d-47fa-a326-feb2cefdd4a2)