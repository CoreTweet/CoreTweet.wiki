I like to tell you why you should use CoreTweet!

## This library is actively maintained

You should know that [Twitterizer is dead](https://github.com/Twitterizer/Twitterizer/blob/develop/README.mediawiki), and [TweetSharp is not maintained since Oct. 2013](https://github.com/danielcrenna/tweetsharp/blob/master/README.md).

[LinqToTwitter](http://linqtotwitter.codeplex.com/) is a good library. I like it but I think it is hard to use for me.

So we have been developing CoreTweet.

We are flexible to changes of Twitter API. As soon as Twitter published new API, we [implemented it](https://github.com/CoreTweet/CoreTweet/commit/564201594fb1e412554d0d5de8bd373f715899b2).

## This library is modern

We supports

* Using LINQ for most of APIs
* Using REST APIs asynchronously with async/await
* Using Reactive Extensions for Twitter streaming

You can use most modern functions of C# for using Twitter.

## This library is easy to use

You know authorizing an account in CoreTweet is very simple.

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

For do this, IntelliSense helps you specifying parameters.

![IntelliSense](http://i.imgur.com/6p8oeI6.png)

So you don't have to learn about CoreTweet's API; just learn about Twitter's API.

## This library works everywhere

We currently support .NET 3.5 ~ 4.5, Mono 2.10 and above, and Windows 8 store app.

And we are going to support Windows Phone 8, Xamarin.Android/iOS, Sliverlight 5.

You can use CoreTweet in Windows, GNU/Linux, Mac OS X, Windows Phone, Android, iOS, and everywhere .NET runs.