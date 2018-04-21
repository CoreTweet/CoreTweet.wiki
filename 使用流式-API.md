# 开始使用流式 API #
您可以通过 `Tokens.Streaming` 连接到流式 API。
[StreamingApi](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1StreamingApi.html) 类所含之方法与以下 API 对应：

- User: [GET user](https://dev.twitter.com/docs/api/1.1/get/user)
- Site: [GET site](https://dev.twitter.com/docs/api/1.1/get/site)
- Filter: [POST statuses/filter](https://dev.twitter.com/docs/api/1.1/post/statuses/filter) (CoreTweet uses GET for this)
- Sample: [GET statuses/sample](https://dev.twitter.com/docs/api/1.1/get/statuses/sample)
- Firehose: [GET statuses/firehose](https://dev.twitter.com/docs/api/1.1/get/statuses/firehose)

## 收取消息 ##
每个方法的类型都是 ```IEnumerable<StreamingMessage>```。
```StreamingMessage``` 被用于代表一条在流中收取的消息。
```MessageType``` property shows which type of message this is and can be cast this instance to.

- DeleteStatus
	- [推文已被删除](https://dev.twitter.com/docs/streaming-apis/messages#Status_deletion_notices_delete)
	- [DeleteMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DeleteMessage.html)
- DeleteDirectMessage
	- 私信已被删除
	- [DeleteMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DeleteMessage.html)
- ScrubGeo
	- [用户请求删除其地理信息](https://dev.twitter.com/docs/streaming-apis/messages#Location_deletion_notices_scrub_geo)
	- [ScrubGeoMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1ScrubGeoMessage.html)
- StatusWithheld
	- [推文已被 geographical 条件所扣留](https://dev.twitter.com/docs/streaming-apis/messages#status_withheld)
	- [StatusWithheldMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1StatusWithheldMessage.html)
- UserWithheld
	- [用户已被 geographical 条件所扣留](https://dev.twitter.com/docs/streaming-apis/messages#user_withheld)
	- [UserWithheldMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1UserWithheldMessage.html)
- Disconnect
	- [因为某些原因，流会被断开](https://dev.twitter.com/docs/streaming-apis/messages#Disconnect_messages_disconnect)
	- 此信息意味着推特注意到断开的原因。您可以在不收到此消息的情况下断开，如：连接问题。
	- [DisconnectMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DisconnectMessage.html)
- Warning
	- [警告当前连接状态](https://dev.twitter.com/docs/streaming-apis/messages#Stall_warnings_warning)
	- [需要流的用户过多](https://dev.twitter.com/docs/streaming-apis/messages#Too_many_follows_warning)
	- [WarningMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1WarningMessage.html)
- Event
	- [收到一条不是 status 的消息](https://dev.twitter.com/docs/streaming-apis/messages#Events_event)
	- [EventMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1EventMessage.html)
- Envelopes
	- [收到来自一位用户的信息](https://dev.twitter.com/docs/streaming-apis/messages#Envelopes_for_user) (SiteStreams)
	- [EnvelopesMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1EnvelopesMessage.html)
- Create
	- 收到了 status
	- [StatusMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1StatusMessage.html)
- DirectMessage
	- [收到了私信](https://dev.twitter.com/docs/streaming-apis/messages#Direct_Messages)
	- [DirectMessageMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DirectMessageMessage.html)
- Friends
	- [Received a list of following users](https://dev.twitter.com/docs/streaming-apis/messages#Friends_lists_friends)
	- [FriendsMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1FriendsMessage.html)
- Limit
	- [Messages-count overs the limit](https://dev.twitter.com/docs/streaming-apis/messages#Limit_notices_limit)
	- [LimitMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1LimitMessage.html)
- Control
	- [URI that is used to modify Site Streams connection](https://dev.twitter.com/docs/streaming-apis/messages#Control_messages_control)
	- [ControlMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1ControlMessage.html)
- UserDelete
	- User is deleted (This message is not in official documents)
	- [UserMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1UserMessage.html)
- RawJson
	- Unknown message
	- [RawJsonMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1RawJsonMessage.html)

## 示例代码 ##
此代码输出 10 条包含“tea”的推文，然后断开连接。

```csharp
// using System;
// using System.Linq;
// using CoreTweet;
// using CoreTweet.Streaming;

foreach(var m in t.Streaming.Filter(track: "tea")
            .OfType<StatusMessage>()
            .Select(x => x.Status)
            .Take(10))
    Console.WriteLine("Tweets about tea {0}: {1}", m.User.ScreenName, m.Text);
```

# Using Rx in streaming #
CoreTweet supports [Reactive Extensions](https://rx.codeplex.com/) to receive streaming messages, but in .NET Framework 3.5.
You can use Rx version methods by adding `CoreTweet.Streaming.Reactive` to references and adding `using CoreTweet.Streaming.Reactive;` to your code.

Using Rx version is the same as using IE&lt;T&gt; version, except the return type is ```IObservable<StreamingMessage>```.
You can disconnect the stream by calling ```Dispose()``` of a instance of ```IDisposable``` returned by ```Subscribe```.

## 示例代码 ##
此代码输出30秒关注的用户和他们的推文，然后断开连接。

```csharp
// using System;
// using System.Reactive.Linq;
// using System.Threading.Tasks;
// using CoreTweet;
// using CoreTweet.Streaming;
// using CoreTweet.Streaming.Reactive;

var stream = t.Streaming.UserAsObservable().Publish();

stream.OfType<FriendsMessage>()
    .Subscribe(x => Console.WriteLine("Following: " + string.Join(", ", x)));

stream.OfType<StatusMessage>()
    .Subscribe(x => Console.WriteLine("{0}: {1}", x.Status.User.ScreenName, x.Status.Text));

var disposable = stream.Connect();

await Task.Delay(30 * 1000);
disposable.Dispose();
```