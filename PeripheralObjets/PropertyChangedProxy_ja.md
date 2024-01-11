# PropertyChangedProxy
`INotifyPropertyChanged`の実装を補助することが目的です。
以下のように通知オブジェクトを実装できます。
```C#
public abstract class NotificationObject : INotifyPropertyChanged {
    protected NotificationObject() {
        PropChangeProxy = new PropertyChangeProxy(this);
    }
    readonly PropertyChangeProxy PropChangeProxy;

    public event PropertyChangedEventHandler? PropertyChanged {
        add { this.PropChangeProxy.PropertyChanged += value; }
        remove { this.PropChangeProxy.PropertyChanged -= value; }
    }
    protected virtual bool SetProperty<T>(ref T storage, T value, [CallerMemberName] string? propertyName = null)
        => PropChangeProxy.SetWithNotify(ref storage, value, propertyName);

    protected void RaisePropertyChanged([CallerMemberName] string? propertyName = null) 
        => PropChangeProxy.Notify(propertyName);
}
```