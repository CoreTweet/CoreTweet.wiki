## 유지보수가 활발하게 이루어지고 있습니다.

아시다시피, [Twitterizer는 죽었고](https://github.com/Twitterizer/Twitterizer/blob/develop/README.mediawiki), [TweetSharp는 2013년 8월부터 유지보수가 이루어지지 않고 있습니다.](https://github.com/danielcrenna/tweetsharp/blob/master/README.md)

[LinqToTwitter](http://linqtotwitter.codeplex.com/)는 좋은 라이브러리입니다. 저는 좋아합니다만, 어렵게 느껴지더군요.

그래서 우리들은 CoreTweet을 개발하고 있습니다.

Twitter API의 변경에 유연하게 대응합니다. Twitter가 새로운 API를 공개했을 때, 우리들은 그것을 빠르게 [구현합니다.](https://github.com/CoreTweet/CoreTweet/commit/564201594fb1e412554d0d5de8bd373f715899b2)

## 모던한 라이브러리입니다.

* 대부분의 API에서 LINQ를 사용할 수 있습니다.
* async/await로 비동기 REST API를 사용할 수 있습니다.
* 스트리밍에 Reactive Extensions를 사용할 수 있습니다.

C#의 최신 기능으로 Twitter를 조작할 수 있습니다.

## 간단하게 사용할 수 있습니다.

CoreTweet로 계정 인증은 너무나도 간단합니다.

```csharp
var session = OAuth.Authorize("consumer_key", "consumer_secret");
var tokens = OAuth.GetTokens(session, "PINCODE");
```

그리고 API 구조는 Twitter API와 비슷합니다.

```csharp
// GET statuses/home_timeline
var timeline = tokens.Statuses.HomeTimeline();
```

인수 지정은 간단합니다.

```csharp
tokens.Statuses.Update(status => "text");
```

그리고 IntelliSense가 인수 지정에 도움을 줍니다.

![IntelliSense](http://i.imgur.com/Au0mvYe.png)

따라서 **CoreTweet의 API을 익힐 필요는 없습니다. Twitter의 API를 익히기만 하면 됩니다.**

## 어떤 환경에서도 사용할 수 있습니다.

현재 .NET 3.5 ~ 4.5、 Mono 2.10 이상과 Windows 8 store app을 지원하고 있습니다.

CoreTweet은 Windows, GNU/Linux, Mac OS X, Windows Phone, Android, iOS 등 **.NET이 동작하는 어떠한 환경에서도 사용할 수 있습니다.**