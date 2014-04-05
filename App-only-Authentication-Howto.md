In CoreTweet, app-only authentication is not so difficult; just use ```OAuth2Token``` class instead of ```Tokens```.

You can authorize app-only token by this easy code:

```csharp
OAuth2Token apponly = OAuth2.GetToken("consumer key", "consumer secret");
```

And just use :)
```csharp
foreach(var status in apponly.Search.Tweets(q => "tea"))
    Console.WriteLine("{0}: {1}", status.User.ScreenName, status.Text);
```

It is better to save the bearer token to use it later:
```csharp
string bearer = apponly.BearerToken;

// later
var apponly2 = OAuth2Token.Create(consumerKey, consumerSecret, bearer);
``` 