# 为什么您应该使用 CoreTweet！

## 这是一个活跃的项目

众所周知，[Twitterizer 已经停止更新](https://github.com/Twitterizer/Twitterizer/blob/develop/README.mediawiki)， 并且 [TweetSharp 自从 2013 年十月也已停止维护](https://github.com/danielcrenna/tweetsharp/blob/master/README.md)。

[LinqToTwitter](http://linqtotwitter.codeplex.com/) 是一个优秀的项目。 我很喜欢，但是我认为它对于我来说太难使用了。

所以我们开发了 CoreTweet。

我们积极跟进推特 API。我们在推特发布新 API 之后快速[跟进](implemented-it)(https://github.com/CoreTweet/CoreTweet/commit/564201594fb1e412554d0d5de8bd373f715899b2)。

## 这是一个现代化项目

我们支持

* 在大部分 API 中使用 LINQ
* 通过 async/await 异步化 REST APIs
* 使用推特的流式响应拓展

您可以利用 C# 大部分的现代函数来使用推特。

## 这是一个简单易用的项目

如您所知，在 CoreTweet 中认证一个账户是非常简单的。

```csharp
var session = OAuth.Authorize("consumer_key", "consumer_secret");
var tokens = OAuth.GetTokens(session, "PINCODE");
```

And the structure of API methods is similar to the original Twitter's API.

```csharp
// GET statuses/home_timeline
var timeline = tokens.Statuses.HomeTimeline();
```

Parameter specifying is very easy to write.

```csharp
tokens.Statuses.Update(status => "text");
```

And IntelliSense helps you specifying parameters.

![IntelliSense](http://i.imgur.com/Au0mvYe.png)

So **you don't have to learn about CoreTweet's API; just learn about Twitter's API**.

## This library works everywhere

We currently support .NET 3.5 ~ 4.5, Mono 2.10 and above, and Windows 8 store app.

You can use CoreTweet in Windows, GNU/Linux, Mac OS X, Windows Phone, Android, iOS, and **everywhere .NET runs**.