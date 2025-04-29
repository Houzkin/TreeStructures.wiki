# PropertyChangedProxy
`INotifyPropertyChanged`の実装を補助することが目的です。
以下のように通知オブジェクトを実装できます。
```C#
public class PersonalInfo : INotifyPropertyChanged{
    public PersonalInfo() {
        this.propChangeProxy = new PropertyChangeProxy(this);
    }
    PropertyChangeProxy propChangeProxy { get;}
    public event PropertyChangedEventHandler? PropertyChanged {
        add { this.propChangeProxy.PropertyChanged += value; }
        remove { this.propChangeProxy.PropertyChanged -= value; }
    }
    int height;
    /// <summary>(cm)</summary>
    public int Height {
        get => height;
        set { if (propChangeProxy.SetWithNotify(ref height, value)) propChangeProxy.Notify(nameof(BMI)); }
    }
    int weight;
    /// <summary>(kg)</summary>
    public int Weight {
        get => weight;
        set { if (propChangeProxy.SetWithNotify(ref weight, value)) propChangeProxy.Notify(nameof(BMI)); }
    }
    public double BMI => Weight / Math.Pow(Height * 0.01, 2);

    string state = String.Empty;
    public string State {
        get => state; 
        set => propChangeProxy.SetWithNotify(ref state, value);
    }
    string job = String.Empty;
    public string Job {
        get => job; 
        set => propChangeProxy.SetWithNotify(ref job, value);
    }
}
```
当ライブラリでは以下のように使用しています。
```c#
public class ObservableGeneralTreeNode<TNode> : GeneralTreeNode<TNode>, IObservableTreeNode<TNode>, INotifyPropertyChanged
    where TNode : ObservableGeneralTreeNode<TNode> {
    /// <summary>
    /// Initializes a new instance.
    /// </summary>
    public ObservableGeneralTreeNode() { 
        this.PropertyChangeProxy = new PropertyChangeProxy(this);
    }
    PropertyChangeProxy PropertyChangeProxy;
    /// <summary>Raises the property changed notification.</summary>
    /// <param name="propName">The property name.</param>
    protected void OnPropertyChanged([CallerMemberName] string? propName = null) {
        PropertyChangeProxy.Notify(propName);
    }

    /// <summary>Performs value change and raises the change notification.</summary>
    protected virtual bool SetProperty<T>(ref T strage, T value, [CallerMemberName] string? propertyName = null) {
        return PropertyChangeProxy.SetWithNotify(ref strage, value, propertyName);
    }
    /// <inheritdoc/>
    public event PropertyChangedEventHandler? PropertyChanged {
        add { PropertyChangeProxy.PropertyChanged += value; }
        remove { PropertyChangeProxy.PropertyChanged -= value; }
    }
    ...
}
```