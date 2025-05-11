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
![TreeStructures-UML-TreeNode継承図](https://github.com/user-attachments/assets/f5254e1c-9e0c-41d3-b4a2-fc49ee9473af)
![Index](https://github.com/user-attachments/assets/1e8c3510-e97c-4484-b8ef-05093b46113f)
![TreeStructures-UML-ObservableTreeNode](https://github.com/user-attachments/assets/9629b35c-1f23-4c83-87dc-4ea28e33f29d)
![TreeStructures-UML-HierarchyWrapper構成図](https://github.com/user-attachments/assets/09e25f38-6a1d-4943-8473-2bfe026cdc4b)
![TreeStructures-UML-Collections](https://github.com/user-attachments/assets/7c44575f-1c39-44b4-9163-7bfd98a2bb33)
![TreeStructures-UML-ObservedPropertyTree](https://github.com/user-attachments/assets/e1835d18-27a0-4722-be7d-f9051db5326f)
![TreeStructures-UML-CategoryTree](https://github.com/user-attachments/assets/5a8b65a0-1339-4672-9129-e8ce36e58f1d)