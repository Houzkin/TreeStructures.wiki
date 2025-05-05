# CategoryTree
初期化時に指定した分類方法で、追加された要素を分類します。
## Members
```c#
public class CategoryTree<TItm, TCtg> {

    //constructor
    public CategoryTree(Func<TItm, TCtg> lv1Category, params Func<TItm, TCtg>[] nestsLvCategories)
        : this(Array.Empty<TItm>(), lv1Category, nestsLvCategories) { }

    public CategoryTree(IEqualityComparer<TCtg> equality, Func<TItm, TCtg> lv1Category, params Func<TItm, TCtg>[] nestsLvCategories)
        : this(Array.Empty<TItm>(), equality, lv1Category, nestsLvCategories) { }

    public CategoryTree(IEnumerable<TItm> items, Func<TItm, TCtg> lv1Category, params Func<TItm, TCtg>[] nestsLvCategories)
        : this(items, EqualityComparer<TCtg>.Default, lv1Category, nestsLvCategories) { }

    /// <summary>Initializes a new instance.</summary>
    /// <param name="items">The collection of items to be categorized.</param>
    /// <param name="equality">The comparer to determine category equivalence.</param>
    /// <param name="lv1Category">The function to determine the first-level category.</param>
    /// <param name="nestsLvCategories">Functions to determine categories at subsequent levels.</param>
    public CategoryTree(IEnumerable<TItm> items, IEqualityComparer<TCtg> equality, Func<TItm, TCtg> lv1Category, params Func<TItm, TCtg>[] nestsLvCategories) { }

    //protected members
    /// <summary>The equality comparer used to determine category equivalence.</summary>
    protected IEqualityComparer<TCtg> CategoryEquality;
    /// <summary>Functions that determine categories at each hierarchical level.</summary>
    protected ListScroller<Func<TItm, TCtg>> CategorySelectors;

    protected virtual Node CreateRoot() => new Node();
    protected virtual Node CreateNode(TCtg ctg) => new Node(ctg);
    protected virtual Node CreateLeaf(TItm item, TCtg ctg) => new Node(item, ctg);

    protected virtual void AddItem(TItm item,Func<TItm,TCtg,Node>? create = null) { ...}
    protected virtual void RemoveItem(TItm item) { ...}

    //public members
    /// <summary>Represents the root node of the category tree.</summary>
    public Node Root { get; }
    public void Add(TItm item){ }
    public void Remove(TItm item){ }

    //inner class
    public class Node : TreeNodeBase<Node> {
        /// <summary>Initializes a new instance as the root node.</summary>
        public Node() { }
        /// <summary>Initializes a new instance as a category node with the specified category.</summary>
        /// <param name="category">The category assigned to this node.</param>
        public Node(TCtg category) { }
        /// <summary>Initializes a new instance as an item node with the specified item and category.</summary>
        ///<param name="item">The item represented by this node.</param>
        ///<param name="category">The category assigned to this node.</param>
        public Node(TItm item, TCtg category) { }

        /// <summary>Gets the category assigned at the corresponding level.</summary>
        public TCtg Category { get; }
        /// <summary>Indicates whether this node represents an item or a category.</summary>
        public bool HasItem { get; }
        /// <summary>Gets the item represented by this node, if <see cref="HasItem"/> is true. Otherwise, returns the default value.</summary>
        public TItm Item { get; }
    }
}
```
## Example
```c#
    var numbersTree = new CategoryTree<int, int>(x => x == 0 ? 1 : ((int)MathF.Log10(x) + 1), x => x % 2);
    numbersTree.Add(new int[] { 61, 8, 3, 9, 50, 75, 300, 502 });
    Console.WriteLine(numbersTree.Root.ToTreeDiagram(x=>x.HasItem ? x.Item.ToString(): x.Category.ToString()));
/*
0
├ 1
│ ├ 0
│ │ └ 8
│ └ 1
│   ├ 3
│   └ 9
├ 2
│ ├ 0
│ │ └ 50
│ └ 1
│   ├ 61
│   └ 75
└ 3
  └ 0
    ├ 300
    └ 502
*/

    var ctmAnys = new List<Anniversary>() {
        new Anniversary() { Name = "A", Date = new DateTime(2020, 2, 4) },
        new Anniversary() { Name = "B", Date = new DateTime(2020, 9, 15) },
        new Anniversary() { Name = "C", Date = new DateTime(2020, 2, 5) },
        new Anniversary() { Name = "D", Date = new DateTime(2020, 2, 3) },
        new Anniversary() { Name = "E", Date = new DateTime(2020, 2, 3) },
    };
    var ctgTree = new CategoryTree<Anniversary, int>(x=>x.Date.Year,x=>x.Date.Month,x=>x.Date.Day);
    foreach (var anv in ctmAnys) {
        ctgTree.Add(anv);
    }
    Console.WriteLine(ctgTree.Root.ToTreeDiagram(x => x.HasItem ? x.Item.ToString() : x.Category.ToString()));
/*
0
└ 2020
  ├ 2
  │ ├ 3
  │ │ ├ D : 2020/2/3(Mon)
  │ │ └ E : 2020/2/3(Mon)
  │ ├ 4
  │ │ └ A : 2020/2/4(Tue)
  │ └ 5
  │   └ C : 2020/2/5(Wed)
  └ 9
    └ 15
      └ B : 2020/9/15(Tue)
*/
    ctgTree.Remove(ctmAnys[1]);
    Console.WriteLine(ctgTree.Root.ToTreeDiagram(x => x.HasItem ? x.Item.ToString() : x.Category.ToString()));
/*
0
└ 2020
  └ 2
    ├ 3
    │ ├ D : 2020/2/3(Mon)
    │ └ E : 2020/2/3(Mon)
    ├ 4
    │ └ A : 2020/2/4(Tue)
    └ 5
      └ C : 2020/2/5(Wed)
*/
```
ラップする場合は以下のように`CategoryTree<TItm,TCtg>.Node`クラスに対するラッパーを定義してください。
```c#
public class DateCategoryWrapper : TreeNodeWrapper<CategoryTree<Anniversary, int>.Node, DateCategoryWrapper> {
	public DateCategoryWrapper(CategoryTree<Anniversary, int>.Node sourceNode) : base(sourceNode) { }

	protected override DateCategoryWrapper GenerateChild(CategoryTree<Anniversary, int>.Node sourceChildNode) {
		return new DateCategoryWrapper(sourceChildNode);
	}
	public string HeaderString {
		get {
			if (this.Source.HasItem) return this.Source.Item.ToString();
			var str = this.Source.Depth() switch {
				0 => string.Empty,
				1 => $"FY{Source.Category}",
				2 => toMonth(Source.Category > 12 ? Source.Category - 12 : Source.Category),
				3 => Source.Category.ToString() + "th",
				_ => Source.ToString()
			};
			return str;
		}
	}
	string toMonth(int month) {
		string str = month switch {
			1 => "Jan.",
			2 => "Feb.",
			3 => "Mar.",
			4 => "Apr.",
			5 => "May ",
			6 => "Jun.",
			7 => "Jul.",
			8 => "Aug.",
			9 => "Sep.",
			10 => "Oct.",
			11 => "Nov.",
			12 => "Dec.",
			_ => string.Empty,
		};
		return str;
	}
}
```
```c#
    var rdm = new RandomDateTime(new DateTime(2021, 1, 1), new DateTime(2022, 1, 1));
    var anys = "ABCDEFG".ToCharArray().Select(x => new Anniversary() { Name = x.ToString(), Date = rdm.Next() });
    var ctgTree = new CategoryTree<Anniversary, int>(
        anys,
        x => x.Date.Month < 4 ? x.Date.Year - 1 : x.Date.Year,
        x =>x.Date.Month < 4 ? x.Date.Month + 12 : x.Date.Month,
        x =>x.Date.Day);
    Console.WriteLine(ctgTree.Root.ToTreeDiagram(x => x.HasItem ? x.Item.ToString() : x.Category.ToString()));
/*
0
├ 2020
│ ├ 13
│ │ └ 30
│ │   └ G : 2021/1/30(Sat)
│ ├ 14
│ │ └ 1
│ │   └ C : 2021/2/1(Mon)
│ └ 15
│   ├ 10
│   │ └ F : 2021/3/10(Wed)
│   └ 12
│     └ B : 2021/3/12(Fri)
└ 2021
  ├ 4
  │ └ 20
  │   └ A : 2021/4/20(Tue)
  ├ 7
  │ └ 11
  │   └ D : 2021/7/11(Sun)
  └ 12
    └ 4
      └ E : 2021/12/4(Sat)
*/
    var ctgWrpr = new DateCategoryWrapper(ctgTree.Root);
    Console.WriteLine(ctgWrpr.ToTreeDiagram(x => x.HeaderString));
/*

├ FY2020
│ ├ Jan.
│ │ └ 30th
│ │   └ G : 2021/1/30(Sat)
│ ├ Feb.
│ │ └ 1th
│ │   └ C : 2021/2/1(Mon)
│ └ Mar.
│   ├ 10th
│   │ └ F : 2021/3/10(Wed)
│   └ 12th
│     └ B : 2021/3/12(Fri)
└ FY2021
  ├ Apr.
  │ └ 20th
  │   └ A : 2021/4/20(Tue)
  ├ Jul.
  │ └ 11th
  │   └ D : 2021/7/11(Sun)
  └ Dec.
    └ 4th
      └ E : 2021/12/4(Sat)
*/
```
`CategoryTree<TItm,TCtg>.Node.Children`プロパティで取得したコレクションは`INotifyCollectionChanged`を実装しています。  
変更を適宜更新する必要がある場合は`BindableTreeNodeWrapper`を継承したラッパーを使用できます。

# ReactiveCategoryTree
初期化時に指定したプロパティの変更によって、CategoryTreeの分類を更新します。


## Example
`PersonNode`、`PersonalInfo`は共に`INotifyPropertyChanged`を実装したクラスです。
```c#
    var persons = new List<PersonNode>() {
        new PersonNode() {
            Name = "A", PersonalData = new PersonalInfo(){ Height = 160, Weight = 70, Job = "Writer" } },
        new PersonNode() {
            Name = "B", PersonalData = new PersonalInfo(){Height = 180, Weight = 55, Job = "Comedian" } },
        new PersonNode() {
            Name = "C", PersonalData = new PersonalInfo(){Height = 150, Weight = 60, Job = "Writer" } },
        new PersonNode() {
            Name = "D", PersonalData = new PersonalInfo(){Height = 175, Weight = 90, Job = "Writer" } },
        new PersonNode() {
            Name = "E", PersonalData = new PersonalInfo(){Height = 170, Weight = 60 , Job = "Writer"} },
    };
    //create instance
    var ctgTree = new ReactiveCategoryTree<PersonNode, string>(
        persons,
        new(x => x.PersonalData.Job, x=>x.PersonalData.BMI),
        x => x.PersonalData.Job, x => ((int)x.PersonalData.BMI).ToString());

    Console.WriteLine(ctgTree.Root.ToTreeDiagram(x => x.HasItem ? $"Name:{x.Item.Name}, H:{x.Item.PersonalData.Height}, W:{x.Item.PersonalData.Weight}, BMI:{x.Item.PersonalData.BMI}" : x.Category));
/*
├ Comedian
│ └ 16
│   └ Name:B, H:180, W:55, BMI:16.975308641975307
└ Writer
  ├ 20
  │ └ Name:E, H:170, W:60, BMI:20.761245674740486
  ├ 26
  │ └ Name:C, H:150, W:60, BMI:26.666666666666668
  ├ 27
  │ └ Name:A, H:160, W:70, BMI:27.343749999999996
  └ 29
    └ Name:D, H:175, W:90, BMI:29.387755102040817
*/

    persons[0].PersonalData.Job = "Animator";
    persons[4].PersonalData.Weight = 100;
    Console.WriteLine(ctgTree.Root.ToTreeDiagram(x => x.HasItem ? $"Name:{x.Item.Name}, H:{x.Item.PersonalData.Height}, W:{x.Item.PersonalData.Weight}, BMI:{x.Item.PersonalData.BMI}" : x.Category));
/*
├ Animator
│ └ 27
│   └ Name:A, H:160, W:70, BMI:27.343749999999996
├ Comedian
│ └ 16
│   └ Name:B, H:180, W:55, BMI:16.975308641975307
└ Writer
  ├ 26
  │ └ Name:C, H:150, W:60, BMI:26.666666666666668
  ├ 29
  │ └ Name:D, H:175, W:90, BMI:29.387755102040817
  └ 34
    └ Name:E, H:170, W:100, BMI:34.602076124567475
*/
    //after use
    ctgTree.Dispose();
```