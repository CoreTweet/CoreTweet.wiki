在 CoreTweet中，app-only 认证并不难，只需使用 ```OAuth2Token``` 来代替 ```Tokens``` 的位置即可。

您可以如以下简单的代码一般认证 app-only 令牌：

```csharp
OAuth2Token apponly = OAuth2.GetToken("consumer key", "consumer secret");
```

然后就可以开始使用了:)
```csharp
foreach(var status in apponly.Search.Tweets(q => "tea"))
    Console.WriteLine("{0}: {1}", status.User.ScreenName, status.Text);
```

相比保存 Bearer Token 然后再使用的方式，这种方式要好很多：
```csharp
string bearer = apponly.BearerToken;

// later
var apponly2 = OAuth2Token.Create(consumerKey, consumerSecret, bearer);
```