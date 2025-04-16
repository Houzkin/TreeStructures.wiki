# ReadOnlySortFilterObservableCollection
指定したObservableCollectionまたはReadOnlyObservableCollectionと同期する、ソートとフィルターを設定可能なコレクションです。  
HierarchyWrapperクラスのSetupPublicChildCollectionメソッド内で使用するために定義したクラスですが、
元のコレクションに変更を加えずにフィルターやソートをかけたい、といった場面で有用です。

# Members
```c#
public class ReadOnlyObservableFilterSortCollection<T> : ReadOnlyObservableProxyCollection<T>{
	//constructor
	public ReadOnlyObservableFilterSortCollection(IEnumerable<T> source, IEqualityComparer<T>? equality = null)
	: base(source, null, null, equality){ }

	protected override void ApplyCollectionChange(NotifyCollectionChangedEventArgs e);
	protected override void Dispose(bool disposing);

	public void FilterProperty(Expression<Func<T,bool>> filterProperty);
	public void FilterBy(Func<T, bool> filterFunc, Expression<Func<T, object>> triggerProperty, params Expression<Func<T, object>>[] triggerProperties);
	public void ClearFilter();

	public void SortProperty<TKey>(Expression<Func<T, TKey>> keyProperty, IComparer<TKey>? keyComparer = null);
	public void SortBy<TKey>(Func<T, TKey> getComparerKey, Expression<Func<T, object>> triggerProperty, params Expression<Func<T, object>>[] triggerProperties) 
		where TKey : IComparable<TKey>;
	public void SortBy<TKey>(Func<T, TKey> getComparerKey, IComparer<TKey>? keyComparer = null, params Expression<Func<T, object>>[] triggerProperties);
	public void ClearSort();
}

```
# Example
```c#
var rmd = new RandomDateTime(new DateTime(2023, 1, 1), new DateTime(2024, 12, 31));
var dtlist = new ObservableCollection<DateTime>() { rmd.Next(), rmd.Next(), rmd.Next(), };

var sfo = dtlist.ToSortFilterObservable();

Console.WriteLine("initial state");
Console.WriteLine(string.Join(", ", sfo.Select(x => x.ToString("yyyy/MM/dd"))));

Console.WriteLine("sort");
sfo.SortBy(x => x);
Console.WriteLine(string.Join(", ", sfo.Select(x => x.ToString("yyyy/MM/dd"))));

Console.WriteLine("add elements");
dtlist.Add(rmd.Next());
dtlist.Add(rmd.Next());
dtlist.Add(rmd.Next());
Console.WriteLine(string.Join(", ", sfo.Select(x => x.ToString("yyyy/MM/dd"))));
```
![screenshot 46](https://github.com/Houzkin/TreeStructures/assets/12586097/23bceceb-c8f2-41ef-84bd-da98f5fd01cb)


各要素のプロパティ変更により、ソート・フィルター結果の更新にも対応しています。  
INotifyPropertyChangedを実装したHeadOfStateクラスを使用して実行してみます。  
```c#
public class HeadOfState : NotificationObject {
	string name;
	public string Name {
		get { return name; }
		set { this.SetProperty(ref name, value); }
	}
	string _state;
	public string State {
		get { return _state; }
		set { this.SetProperty(ref _state, value); }
	}
	DateTime _date;
	public DateTime Birthday{
		get{ return _date; }
		set{ this.SetProperty(ref _date, value);}
	}
	bool _result;
	public bool IsRepublic {
		get { return _result; }
		set { this.SetProperty(ref _result, value); }
	}
	bool _isEmpress;
	public bool IsEmpress {
		get { return _isEmpress; }
		set { this.SetProperty(ref _isEmpress, value); }
	}
}
```
```c#
var heads = new ObservableCollection<HeadOfState>() {
	new HeadOfState{ Name = "Naruhito",State ="Japan", Birthday = new DateTime(1960,2,23), IsRepublic = false,IsEmpress = false },
	new HeadOfState{Name = "Elizabeth2nd",State="UK",Birthday = new DateTime(1926,4,21),IsRepublic = false,IsEmpress = true },
	new HeadOfState{Name = "Charlse3rd",State="UK",Birthday=new DateTime(1948,11,14), IsRepublic=false,IsEmpress=false },
	new HeadOfState{Name = "BidenJr",State = "USA",Birthday = new DateTime(1942,11,20),IsRepublic=true,IsEmpress = false },
	new HeadOfState{Name = "Putin",State="Russia",Birthday = new DateTime(1952,10,7),IsRepublic = true,IsEmpress=false },
	new HeadOfState{Name ="Raisi",State="Iran",Birthday = new DateTime(1960,12,14),IsRepublic = true,IsEmpress=false },
	new HeadOfState{Name = "Margrethe2nd",State="Danmark",Birthday = new DateTime(1940,4,16),IsRepublic =false,IsEmpress = true },
	new HeadOfState{Name = "Erdogan",State = "Turkey",Birthday =new DateTime(1954,2,26),IsRepublic=true,IsEmpress=false },
	new HeadOfState{Name = "Charlse3rd",State="Australia",Birthday=new DateTime(1948,11,14),IsRepublic=false, IsEmpress=false },
	new HeadOfState{Name = "Charlse3rd",State="Canada",Birthday=new DateTime(1948,11,14), IsRepublic=false,IsEmpress=false },
};

Console.WriteLine("\ninitial state");
var sfoheads = heads.ToSortFilterObservable();
Console.WriteLine(string.Join("\n", sfoheads.Select(x => $"State:{x.State}, Name:{x.Name}, Birthday:{x.Birthday.ToString("yyyy/MM/dd")}, IsRepublic:{x.IsRepublic}, IsEmpress:{x.IsEmpress}")));

Console.WriteLine("\nonly republic");
sfoheads.FilterProperty(x => x.IsRepublic);
Console.WriteLine(string.Join("\n", sfoheads.Select(x => $"State:{x.State}, Name:{x.Name}, Birthday:{x.Birthday.ToString("yyyy/MM/dd")}, IsRepublic:{x.IsRepublic}, IsEmpress:{x.IsEmpress}")));


Console.WriteLine("\nsort birthday");
sfoheads.SortProperty(x => x.Birthday);
Console.WriteLine(string.Join("\n", sfoheads.Select(x => $"State:{x.State}, Name:{x.Name}, Birthday:{x.Birthday.ToString("yyyy/MM/dd")}, IsRepublic:{x.IsRepublic}, IsEmpress:{x.IsEmpress}")));

Console.WriteLine("\nsort state");
sfoheads.SortBy(x => x.State.Length, x => x.State);
Console.WriteLine(string.Join("\n", sfoheads.Select(x => $"State:{x.State}, Name:{x.Name}, Birthday:{x.Birthday.ToString("yyyy/MM/dd")}, IsRepublic:{x.IsRepublic}, IsEmpress:{x.IsEmpress}")));

Console.WriteLine("\nClear filter");
sfoheads.ClearFilter();
Console.WriteLine(string.Join("\n", sfoheads.Select(x => $"State:{x.State}, Name:{x.Name}, Birthday:{x.Birthday.ToString("yyyy/MM/dd")}, IsRepublic:{x.IsRepublic}, IsEmpress:{x.IsEmpress}")));

Console.WriteLine("\nEdit state: UK -> UnitedKingdom");
foreach(var item in heads.Where(x=>x.State=="UK")){
	item.State = "UnitedKingdom";
}
Console.WriteLine(string.Join("\n", sfoheads.Select(x => $"State:{x.State}, Name:{x.Name}, Birthday:{x.Birthday.ToString("yyyy/MM/dd")}, IsRepublic:{x.IsRepublic}, IsEmpress:{x.IsEmpress}")));
```
![screenshot 47](https://github.com/Houzkin/TreeStructures/assets/12586097/0aeb895d-5fab-411a-84ca-227d8ff9f936)

フィルターまたはソートの関数は上書きされます。  
フィルターまたはソートの関数がプロパティをそのまま指定する場合は、指定したプロパティが変更された場合でもコレクションは更新されます。  
`x=>x.State.Length`のように、指定するプロパティがINotifyPropertyChangedを実装していない場合や、`x=>x.IsRepublic && x.IsEmpress`のようにプロパティの指定ではない場合、可変長引数でコレクションの更新のトリガーとなるプロパティを指定できます。  
ex: `sfoheads.FilterBy(x=>x.IsRepublic && x.IsEmpress,x=>x.IsRepublic,x=>x.IsEmpress);`