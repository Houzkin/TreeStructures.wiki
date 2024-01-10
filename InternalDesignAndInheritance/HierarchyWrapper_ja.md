# HierarchyWrapper
階層構造をなすオブジェクトをTreeNodeとしてラップするオブジェクトです。  
ITreeNodeで定義されたプロパティに加え、以下のメンバーを定義しています。  
```c#
public abstract class HierarchyWrapper<TSrc,TWrpr>
    : ITreeNode<TWrpr>, INotifyPropertyChanged, IEquatable<HierarchyWrapper<TSrc,TWrpr>>
    where TSrc : class
    where TWrpr : HierarchyWrapper<TSrc,TWrpr>{
    
    protected TSrc Source{get;}
    protected abstract IEnumerable<TSrc>? SourceChildren {get;}
    protected virtual IEnumerable<TWrpr> SetupPublicChildCollection(ImitableCollection<TWrpr> innerChildNodes);
    protected abstract TWrpr GenerateChild(TSrc sourceChildNode);
    protected virtual void HandleRemovedChild(TWrpr removedNode);

    //INotifyPropertyChanged
    public event PropertyChangedEventHandler? PropertyChanged;
    protected virtual bool SetProperty<T>(ref T storage, T value,[CallerMemberName] string? propertyName = null);
    protected void RaisePropertyChanged([CallerMemberName] string? propertyName = null);

    //IEquatable
    public bool Equals(HierarchyWrapper<TSrc, TWrpr>? other);
}
```
SourceChildrenプロパティをoverrideして、ソースの子ノードとなるコレクションを指定します。  
SetupPublicChildCollectionではSourceChildrenの各要素をWrapperに変換した連動可能なコレクションを引数に、外部に公開するコレクションをカスタマイズできます。  
GenerateChildメソッドはソース子ノードの要素からWrapperを生成します。  
ソース子ノードの変更により削除されたWrapperは、HandleRemovedChildメソッドで処理を記述できます。  

## INotifyPropertyChanged
WrapperはMVVMパターンにおけるViewModel