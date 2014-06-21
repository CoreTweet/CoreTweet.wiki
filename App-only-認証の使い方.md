CoreTweet では、 App-only は難しいことではありません。 ```Tokens``` の代わりに ```OAuth2Token``` クラスを使うだけです。

App-only トークンは以下の簡単なコードで認証できます:

```csharp
OAuth2Token apponly = OAuth2.GetToken("consumer key", "consumer secret");
```

これだけで使えるようになります:
```csharp
foreach(var status in apponly.Search.Tweets(q => "tea"))
    Console.WriteLine("{0}: {1}", status.User.ScreenName, status.Text);
```

あとで使うために、トークンを保存しておいたほうが良いでしょう:
```csharp
string bearer = apponly.BearerToken;

// あとで
var apponly2 = OAuth2Token.Create(consumerKey, consumerSecret, bearer);
```