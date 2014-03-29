You can use ```params Expression<Func<string, object>>[]```, anonymous-type object, IDictionary\<string, object\>, and your own class.

## Using ```params  Expression<Func<string, object>>[]```

This is the standard way for specifying.

Simplest, easiest, and might be faster than anonymous types and ```[TwitterParameters]``` classes.

```csharp
tokens.Statuses.Update(status => "hello");
```

## Using anonymous type

It is very easy; just write like this:

```csharp
tokens.Statuses.Update(new { status = "hello" });
```
## Using ID\<string, object\>

haha not so difficult:

```csharp
tokens.Statuses.Update(new Dictionary<string, object>()
{
    {"status", "hello"}
});
```

## Using your own class

Using TwitterParameter(s) Attribute allows you to use your own class as parameters.

```csharp
[TwitterParameters]
public class Tweet
```

## Performance

ID\<string, object\> is the fastest way.

```params Expression<Func<string, object>>``` is the best; easiest and not so slow.

Anonymous types are easy to write but a bit slow because of reflections.

```[TwitterParameters]``` classes are slowest, especially when parameters include value types(boxing cause processing slow down).