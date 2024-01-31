# UniqueOperationExcutor

指定した処理の再帰的な呼び出し、或いは重複を防止するためのクラスです。  
```c#
public class UniqueOperationExecutor{

    public void Register(string key, Action action){ }

    public IDisposable ExecuteUnique(string key){ }

    public IDisposable LateEvalute<TProp>(string key, Func<TProp> getPropertyValue){ }

    public IDisposable ExecuteUnique(Action operation){ }
}
```
Registerでキーとそれに対応する処理を設定します。  
メソッドの戻り値であるIDisposableをDisposeすることで、最後のIDisposableが破棄された時に処理が実行されます。

LateEvaluateは最初に呼び出された時と、最後のIDisposableが破棄されたときで、getPropertyValueの値が異なっていた場合のみ実行されます。

また、事前に登録が不要なメソッドとしてExecuteUnique(Action operation)メソッドも用意しています。  
キーの設定は必要ありませんが、代わりに`operation.Method.MetadataToken`の値によって判別します。

# StructureChangedEventExecutor
ツリー構造の変更通知を担うオブジェクトです。
```c#
public sealed class StructureChangedEventExecutor<TNode> : UniqueOperationExecutor
where TNode : class, IObservableTreeNode<TNode>{

    public StructureChangedEventExecutor(TNode node){ }

    public IDisposable LateEvaluateTree(){ }

}
```
LateEvaluateTreeは、LateEvaluateと同様、最初に呼び出された時と最後のIDisposableが破棄された時でツリーの構造が変化していた場合に変更通知を発行します。  
# 使用箇所
[ObservableGeneralTreeNode](https://github.com/Houzkin/TreeStructures/blob/master/src/TreeStructuresStd/TreeNode/ObservableGeneralTreeNode.cs)