# ResultWithValue
Tryメソッドをより使いやすくするため、ResultWithValueを定義しています。  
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
これを使用を用いて、以下のような記述が可能となります。
```c#
treenodeA.TryAddChild(nodeX).When(
    o => o.TryRemoveChild(nodeY),
    x => treenodeB.TryAddChild(x)
);

treenodeC.TryRemoveOwn().When(o => list.Add(o));
```
また、以下のデリゲートとstatic methodを使うことで、従来のTryメソッドに対しても使用できます。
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
ResultWith<ItemObj>.Of(stack.TryPop).When(
    o => { },
    x => { },
);
```

