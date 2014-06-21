# なぜ CoreTweet を使うべきか?

## 活発にメンテナンスされています

ご存知のように、 [Twitterizer は死に](https://github.com/Twitterizer/Twitterizer/blob/develop/README.mediawiki)、 [TweetSharp は 2013年8月からメンテナンスされていません](https://github.com/danielcrenna/tweetsharp/blob/master/README.md)。

[LinqToTwitter](http://linqtotwitter.codeplex.com/) は良いライブラリです。私は好きですが、難しく感じます。

そのため私たちは CoreTweet を開発しています。

Twitter API の変更には柔軟に対応します。 Twitter が新たな API を公開したとき、私たちはそれを速やかに[実装しました](https://github.com/CoreTweet/CoreTweet/commit/564201594fb1e412554d0d5de8bd373f715899b2)。

## モダンなライブラリです

* ほとんどの API に LINQ が使えます
* async/await で非同期に REST API を使えます
* ストリーミングに Reactive Extensions が使えます

C# の最新の機能で Twitter を操作できます。

## 簡単に使えます

CoreTweet でのアカウントの認証はとても簡単です。

```csharp
var session = OAuth.Authorize("consumer_key", "consumer_secret");
var tokens = OAuth.GetTokens(session, "PINCODE");
```

そして、 API の構造は Twitter API のものに似ています。

```csharp
// GET statuses/home_timeline
var timeline = tokens.Statuses.HomeTimeline();
```

パラメータの指定は簡単です。

```csharp
tokens.Statuses.Update(status => "text");
```

IntelliSense がパラメータの指定を助けます。

![IntelliSense](http://i.imgur.com/Au0mvYe.png)

**CoreTweet の API について学ぶ必要はありません。 Twitter の API について学べば良いのです。**

## どんな環境でも使えます

現在 .NET 3.5 ~ 4.5、 Mono 2.10 以上と Windows 8 store app をサポートしています。

CoreTweet は Windows 、 GNU/Linux 、 Mac OS X 、 Windows Phone 、 Android 、 iOS など、 **.NET が動作するどんな環境でも使えます**。
