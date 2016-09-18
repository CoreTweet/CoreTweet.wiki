You can use C#'s optional parameter, ```params Expression<Func<string, object>>[]```, anonymous-type object, IDictionary\<string, object\>, and your own class.

## Using optional parameter

This is the standard way for specifying.

```csharp
tokens.Statuses.Update("hello");
tokens.Statuses.Update(status: "hello");
```

## Using ```params  Expression<Func<string, object>>[]```

Simple, easy to write, and faster than anonymous types and ```[TwitterParameters]``` classes in most cases.

```csharp
tokens.Statuses.Update(status => "hello");
```

## Using anonymous type

It is very easy; just write like this:

```csharp
tokens.Statuses.Update(new { status = "hello" });
```
## Using ID\<string, object\>

not so difficult:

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
{
    [TwitterParameter("status")]
    public string Status { get; set; }

    [TwitterParameter("in_reply_to_status_id")]
    public long? InReplyToStatusId { get; set; }
}
```

You can use it like:

```csharp
var t = new Tweet(){ Status = "hello" };
tokens.Statuses.Update(t);
```

When the field or property is null, it will be ignored. You can specify the default value of parameters.

```csharp
[TwitterParameter("include_entities", true)]
public bool? IncludeEntities { get; set; }
```

This only works when the value is set to false.

## Performance

ID\<string, object\> is the fastest way, and optional parameter comes second.

```params Expression<Func<string, object>>``` can be a good choice; easy and not so slow.

Anonymous types are easy to write but a bit slow because of reflections.

```[TwitterParameters]``` classes are slowest, especially when parameters include value types(boxing cause processing slow down).