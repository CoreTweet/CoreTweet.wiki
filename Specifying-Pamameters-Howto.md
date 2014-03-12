WARNING: this page is for **the upcoming release of CoreTweet**. Not for the latest version v0.1-8.

Recently you've used ```params Expression<Func<string, object>>``` to specify parameters for using CoreTweet's  methods.
Now, especially for F# users, there is a good news.
You can also use anonymous-type object, IDictionary\<string, object\>, and **your own class**!

## Using anonymous type howto

It is very easy; just write like this:

```csharp
tokens.Statuses.Update(new { status = "hello" });
```
## Using ID\<string, object\> howto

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
{
    [TwitterParameter("status")]
    public string Status { get; set; }

    [TwitterParameter("in_reply_to_status_id")]
    public long InReplyToStatusId { get; set; }
}
```

You can use it like:
```csharp
var t = new Tweet(){ Status = "hello" };
tokens.Statuses.Update(t);
```

When the field or property has the default value of its type (value type: 0, other: null), it will be ignored.