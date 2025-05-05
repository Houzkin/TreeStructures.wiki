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

TreeStructures.Linq;  
TreeStructures.Internals;  
## 定義済みTree
TreeStructures.Tree;  
  + [CategoryTree](https://github.com/Houzkin/TreeStructures/wiki/CategoryTree_ja)
  + [ObservedPropertyTree](https://github.com/Houzkin/TreeStructures/wiki/ObservedPropertyTree_ja)　　
  

# UML図
![TreeStructures-UML-TreeNode継承図](https://github.com/user-attachments/assets/1d085a87-5e4a-44ed-bbc6-513e433f3a24)
![Index](https://github.com/user-attachments/assets/c2f81d8c-d91c-485b-8363-1884cfc70718)
![TreeStructures-UML-ObservableTreeNode](https://github.com/user-attachments/assets/d189891e-6ca0-45f0-89ad-9299e6501f84)
![TreeStructures-UML-HierarchyWrapper構成図](https://github.com/user-attachments/assets/5bfea799-d1b9-4c5c-b183-03de82c8d8a8)
![TreeStructures-UML-Collections](https://github.com/user-attachments/assets/3d76a6b5-fa97-4b35-84d0-f82c5f2eeaee)
![TreeStructures-UML-ObservedPropertyTree](https://github.com/user-attachments/assets/94599298-4388-4389-b555-e393077c5b26)
![TreeStructures-UML-CategoryTree](https://github.com/user-attachments/assets/5d17e949-cd80-4e6d-9159-18cced867368)