CoreTweet provides Async methods, which return ```Task<T>```.

You can use these very easily:

```csharp
foreach(var status in await t.Statuses.HomeTimelineAsync(count => 10))
    Console.WriteLine("@{0}: {1}", status.User.ScreenName, status.Text);
```

Do you want to cancel your request?
As soon as you cancel, CoreTweet will stop your request:

```csharp
var tokenSource = new CancellationTokenSource();
t.Statuses.UpdateWithMediaAsync(
    new { status = "Yummy!", media = new FileInfo(@"C:\test.jpg") },
    tokenSource.Token
);
tokenSource.Cancel();
```