# 为什么您应该使用 CoreTweet！

## 这是一个活跃的项目

众所周知，[Twitterizer 已经停止更新](https://github.com/Twitterizer/Twitterizer/blob/develop/README.mediawiki)， 并且 [TweetSharp 自从 2013 年十月也已停止维护](https://github.com/danielcrenna/tweetsharp/blob/master/README.md)。

[LinqToTwitter](http://linqtotwitter.codeplex.com/) 是一个优秀的项目。 我很喜欢，但是我认为它对于我来说太难使用了。

这就是我们开发 CoreTweet 的原因。

我们积极跟进推特 API。我们在推特发布新 API 之后快速[跟进](https://github.com/CoreTweet/CoreTweet/commit/564201594fb1e412554d0d5de8bd373f715899b2)。

## 这是一个现代化项目

我们支持

* 在大部分 API 中使用 LINQ
* 通过 async/await 异步化 REST APIs
* 使用推特的流式响应拓展

您可以利用 C# 中的大部分现代函数来使用推特。

## 这是一个简单易用的项目

如您所知，在 CoreTweet 中认证一个账户十分简单。

```csharp
var session = OAuth.Authorize("consumer_key", "consumer_secret");
var tokens = OAuth.GetTokens(session, "PINCODE");
```

并且 CoreTweet 的 API 结构类似于推特原始 API。

```csharp
// GET statuses/home_timeline
var timeline = tokens.Statuses.HomeTimeline();
```

指定参数十分容易。

```csharp
tokens.Statuses.Update(status => "text");
```

还有 IntelliSense 可帮助您指定参数。

![IntelliSense](http://i.imgur.com/Au0mvYe.png)

所以 **您不需要学习 CoreTweet 的 API，只需要学习 Twitter 的 API 就行了**。

## 这个项目可运行在任何地方

我们现已支持 .NET 3.5 ~ 4.5、Mono 2.10 及更新版本、Windows 8 商店 app.

您可以在 Windows、GNU/Linux、macOS、Windows Phone、Android、iOS， 以及 **任何有 .NET 的地方** 使用 CoreTweet。