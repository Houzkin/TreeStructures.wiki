[English](../wiki)
[[English|Home]]
# 使い方
ver.3.0.0
## [ツリー構造の構築・変換](../wiki/Tutorial1.ja)
+ 追加メソッドを使って組立てる
+ N分木として組立てる
+ NodeIndexを使って組立てる
+ NodePathを使って組立てる
+ 隣接リストから組立てる
+ 他階層構造（ITreeNode否実装）を組立てる
+ 他階層構造との相互変換
+ シリアライズ・デシリアライズ

## [編集・走査・探索](../wiki/Tutorial2.ja)
+ ツリー構造の編集
+ ノードの走査
+ ノードのパラメータ
+ ノードの取得
+ ノードの探索

## [TreeNode系譜からの派生によるカスタマイズ](../wiki/Tutorial3.ja)
+ TreeNodeBase
    + 子ノードコレクションのカスタマイズ
    + 追加・削除処理
    + 追加の可否
+ GeneralTreeNode
+ ObservableGeneralTreeNode
+ NAryTreeNode
    + nullを列挙・表示する
+ Disposeの挙動

## [Wrapper系譜からの派生によるカスタマイズ](../wiki/Tutorial4.ja)
+ HierarchyWrapper / TreeNodeWrapper
+ BindableHierarchyWrapper / BindableTreeNodeWrapper
+ Disposeの挙動

## [ユーティリティ](../wiki/Tutorial5.ja)
+ ResultWithValue
+ UniqueOperatorExcuter
+ EventListener
+ PropertyAccessor
+ EqualityComparer
+ Comparer
+ ReusableCompositeDisposable

## [コレクション](../wiki/Tutorial6.ja)
+ ObservableMirrorCollection
+ ObservableFilterSortMirrorCollection
+ ObservableCombinableCollection
+ PropertyTrackingCollection
+ ImitableCollection
+ ListAligner
+ ICollectionAddRemoveObserver

## [定義済みTree](../wiki/Tutorial7.ja)
+ CategoryTree
+ ObservedPropertyTree

# [内部設計](../wiki/InternalDesign1.ja)
+ ITreeNode
    + 列挙における`null`と重複への対応
+ TreeNodeBase系譜
    + IMutableTreeNodeのメンバーの戻り値
    + ツリー構造の変化を観測できるObservableGeneralTreeNode
        + 処理の重複を制御するUniqueOperationExecutor
        + ツリー構造の変更通知を発行するStructureChangedEventExecutor
+ HierarchyWrapper系譜
+ Collections
    + 連動状態を指定できるImitableCollection
    + 連動を担うObservableMirrorCollection
        + コレクションを結合するObservableCombinableCollection
        + ラッパーの子ノードコレクションを内包するCombinableMirroredChildrenCollection
        + フィルターとソート機能を持つObservableFilterSortMirrorCollection
    + 要素のプロパティを監視するPropertyTrackingCollection
+ 指定したプロパティを監視するObservedPropertyTree
+ ツリー内の位置を表すNodeIndexとNodePath 

# [留意点](../wiki/Caveat1.ja)
+ 循環のある階層構造をラップする
+ TreeNodeで循環を実演


