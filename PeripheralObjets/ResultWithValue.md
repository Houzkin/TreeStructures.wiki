# ResultWithValue
Defining ResultWithValue to make the Try method more user-friendly.
```c#
public struct ResultWithValue<TValue>{
    public bool Result{get;}
    public TValue Valule{get;}

    public ResultWithValue<TValue> When(Action<TValue>? caseTrue = null, Action<TValue>? caseFalse = null){}
    public TOutput When<TOutput>(Func<TValue, TOutput> caseTrue, Func<TValue, TOutput> caseFalse) {}

    public ResultWithValue<TValue> EitherWay(Action<TValue> resultAction) {}
    public TOutput EitherWay<TOutput>(Func<TValue, TOutput> resultFunc) {}

    public static implicit operator Boolean(ResultWithValue<TValue> rwv){}
}
```
Using this, you can write something like the following:
```c#
treenodeA.TryAddChild(nodeX).When(
    o => o.TryRemoveChild(nodeY),
    x => treenodeB.TryAddChild(x)
);

treenodeC.TryRemoveOwn().When(o => list.Add(o));
```
Additionally, by using the following delegate and static method, you can also use it with the traditional Try method.
```c#
public delegate bool TryCallback<in TInput, TValue>(TInput input, [MaybeNullWhen(false)] out TValue value);

public delegate bool TryCallback<TValue>([MaybeNullWhen(false)] out TValue value);

public static class ResultWith<TValue>{

    public static ResultWithValue<TValue> Of<TInput>(TryCallback<TInput,TValue> tryMethod,TInput input){}
    
    public static ResultWithValue<TValue> Of<TValue>(TryCallback<TValue> tryMethod){}
}
```

```c#
var dic = new Dictionary<string,ItemObj>();
ResultWith<ItemObj>.Of(dic.TryGetValue,"key").When(
    o => { },
    x => { },
)
```
```c#
var stack = new Stack<ItemObj>();
var item = ResultWith<ItemObj>.Of(stack.TryPop).When(
    o => o,
    x => new ItemObj());
```

