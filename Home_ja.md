このライブラリで定義されているクラスの使用例と仕様について説明します。  
ver2.2.1


# Useage
## Tutorial
  + [ツリー構造の構築](https://github.com/Houzkin/TreeStructures/wiki/AssembleTreeSample_ja)
  + [ObservableTreeNodeのイベント通知](https://github.com/Houzkin/TreeStructures/wiki/NotificationStructureChanged_ja)
  + [NaryTreeの構築](https://github.com/Houzkin/TreeStructures/wiki/AssembleNaryTreeSample_ja)
  + [Wrapper](https://github.com/Houzkin/TreeStructures/wiki/WrapperSample_ja)
  + [BindableWrapper](https://github.com/Houzkin/TreeStructures/wiki/BindableWrapperSample_ja)
  + [Extension Methods](https://github.com/Houzkin/TreeStructures/wiki/ExtensionMethodsSample_ja)
      * 列挙
      * 移動
      * 編集
      * パラメータの取得
      * 判定
      * 変換
      * 組立
  + [シリアライズ/デシリアライズ](https://github.com/Houzkin/TreeStructures/wiki/SerializeDeserialize_ja)
## 内部設計と継承
  + [TreeNodeBase](https://github.com/Houzkin/TreeStructures/wiki/TreeNodeBase_ja)
  + [HierarchyWrapper](https://github.com/Houzkin/TreeStructures/wiki/HierarchyWrapper_ja)
  + [Disposeの仕様](https://github.com/Houzkin/TreeStructures/wiki/TheSpecificationOfDispose_ja)

## 周辺オブジェクト
TreeStructures.Result;
  + [ResultWithValue](https://github.com/Houzkin/TreeStructures/wiki/ResultWithValue_ja)  

TreeStructures.Utilities;
  + [UniqueOperationExcuter](https://github.com/Houzkin/TreeStructures/wiki/UniqueOperationExecutor_ja)  

TreeStructures.Events;
  + [EventListener](https://github.com/Houzkin/TreeStructures/wiki/EventListener_ja)  
  + [PropertyChangeProxy](https://github.com/Houzkin/TreeStructures/wiki/PropertyChangedProxy_ja)  

TreeStructures.Collections;  
  + [ReadOnlyObservableProxyCollection](https://github.com/Houzkin/TreeStructures/wiki/ReadOnlyObservableProxyCollection_ja)
  + [ReadOnlyObservableFilterSortCollection](https://github.com/Houzkin/TreeStructures/wiki/ReadOnlySortFilterObservableCollection_ja)  
  + [ObservableCombinableCollection](https://github.com/Houzkin/TreeStructures/wiki/CombinableObservableCollection_ja)
  + [ReadOnlyObservableTrackingCollection](https://github.com/Houzkin/TreeStructures/wiki/ReadOnlyObservableTrackingCollection_ja)
  + [ImitableCollection](https://github.com/Houzkin/TreeStructures/wiki/ImitableCollection_ja)
  + [ListAligner](https://github.com/Houzkin/TreeStructures/wiki/ListAligner_ja)  
  + [Comparer/EqualityComparer]()

TreeStructures.Linq;  
  + [EnumerableExtensions](https://github.com/Houzkin/TreeStructures/wiki/EnumerableExtensions_ja)  

TreeStructures.Internals;  
## 定義済みTree
TreeStructures.Tree;  
  + [CategoryTree](https://github.com/Houzkin/TreeStructures/wiki/CategoryTree_ja)
  + [ObservedPropertyTree](https://github.com/Houzkin/TreeStructures/wiki/ObservedPropertyTree_ja)　　
  

# UML図
![TreeStructures-UML-TreeNode継承図](https://github.com/user-attachments/assets/86934f3f-07c6-46cf-951e-a71ad376cf2a)
![Index](https://github.com/user-attachments/assets/1e8c3510-e97c-4484-b8ef-05093b46113f)
![TreeStructures-UML-ObservableTreeNode](https://github.com/user-attachments/assets/340866b2-dc40-4c7c-9348-3f7d571d7a98)
![TreeStructures-UML-HierarchyWrapper構成図](https://github.com/user-attachments/assets/aca9b6b9-9214-4768-91f6-36df0e2055aa)
![TreeStructures-UML-Collections](https://github.com/user-attachments/assets/643b1a20-57cc-434f-b4a1-6aa8f26ee421)
![TreeStructures-UML-ObservedPropertyTree](https://github.com/user-attachments/assets/1f8d0622-fa25-4d8e-93ed-e5b259b03a53)
![TreeStructures-UML-CategoryTree](https://github.com/user-attachments/assets/9db1a0db-1b53-475e-bc55-7aa849f160b0)