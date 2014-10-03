# Start Streaming API #
You can connect to the streaming API by ```Tokens.Streaming.StartStream```.

## *type* parameter ##
Specify [StreamingType](http://coretweet.github.io/docs/namespaceCoreTweet_1_1Streaming.html#a8c5eb73c0291bd14af419ba8318ccbf7) enumerator to specify the Streaming API to use.
Each of enumerator values correspond to following APIs:

- User: [GET user](https://dev.twitter.com/docs/api/1.1/get/user)
- Site: [GET site](https://dev.twitter.com/docs/api/1.1/get/site)
- Filter: [POST statuses/filter](https://dev.twitter.com/docs/api/1.1/post/statuses/filter)（CoreTweet uses GET for this）
- Sample: [GET statuses/sample](https://dev.twitter.com/docs/api/1.1/get/statuses/sample)
- Firehose: [GET statuses/firehose](https://dev.twitter.com/docs/api/1.1/get/statuses/firehose)

## *parameters* parameter ##
To specify parameters in sending request, specify a instance of [StreamingParameters](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1StreamingParameters.html).
You can use it like:

```csharp
new StreamingParameters(track => "tea", locations => "-122.75,36.8,-121.75,37.8")
```

Instead of using ```Expression<Func<string, object>>``` like this, you can use ```IEnumerable<KeyValuePair<string, object>>``` or any types with using ```StreamingParameters.Create``` as parameters.
See [Specifying Pamameters](https://github.com/CoreTweet/CoreTweet/wiki/Specifying-Pamameters-Howto) for more information.

## Receiving Messages ##
The type of ```StartStream``` is ```IEnumerable<StreamingMessage>```.
```StreamingMessage``` is the super class to represent a message received in streaming.
```MessageType``` property shows which type of message this is and can be cast this instance to.

- DeleteStatus
	- [Status was deleted](https://dev.twitter.com/docs/streaming-apis/messages#Status_deletion_notices_delete)
	- [DeleteMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DeleteMessage.html)
- DeleteDirectMessage
	- DicectMessage was deleted
	- [DeleteMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DeleteMessage.html)
- ScrubGeo
	- [User requested to delete him/her location infomation](https://dev.twitter.com/docs/streaming-apis/messages#Location_deletion_notices_scrub_geo)
	- [ScrubGeoMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1ScrubGeoMessage.html)
- StatusWithheld
	- [Tweet has been withheld by geographical conditions](https://dev.twitter.com/docs/streaming-apis/messages#status_withheld)
	- [StatusWithheldMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1StatusWithheldMessage.html)
- UserWithheld
	- [User has been withheld by geographical conditions](https://dev.twitter.com/docs/streaming-apis/messages#user_withheld)
	- [UserWithheldMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1UserWithheldMessage.html)
- Disconnect
	- [Stream will be disconnected for some reason](https://dev.twitter.com/docs/streaming-apis/messages#Disconnect_messages_disconnect)
	- This message means Twitter notices the reason to be disconnected. You can be disconnected without receiving this message; for example, because of connection issues.
	- [DisconnectMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DisconnectMessage.html)
- Warning
	- [Warn the current connection status](https://dev.twitter.com/docs/streaming-apis/messages#Stall_warnings_warning)
	- [Too many following users to be streamed](https://dev.twitter.com/docs/streaming-apis/messages#Too_many_follows_warning)
	- [WarningMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1WarningMessage.html)
- Event
	- [Received a message that is not a status](https://dev.twitter.com/docs/streaming-apis/messages#Events_event)
	- [EventMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1EventMessage.html)
- Envelopes
	- [Received a message for one user](https://dev.twitter.com/docs/streaming-apis/messages#Envelopes_for_user) (SiteStreams)
	- [EnvelopesMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1EnvelopesMessage.html)
- Create
	- Received a status
	- [StatusMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1StatusMessage.html)
- DirectMessage
	- [Received a DirectMessage](https://dev.twitter.com/docs/streaming-apis/messages#Direct_Messages)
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

## Sample Code ##
This code outputs 10 tweets contains "tea", then disconnects.

```csharp
// using System;
// using System.Linq;
// using CoreTweet;
// using CoreTweet.Streaming;

foreach(var m in t.Streaming.StartStream(StreamingType.Filter, new StreamingParameters(track => "tea"))
            .OfType<StatusMessage>()
            .Select(x => x.Status)
            .Take(10))
    Console.WriteLine("Tweets about tea {0}: {1}", x.User.ScreenName, x.Text);
```

# Using Rx in streaming #
CoreTweet supports [Reactive Extensions](https://rx.codeplex.com/) to receiving streaming messages, without in .NET Framework 3.5.
You can use ```StartObservableStream``` instead of ```StartStream``` by adding ```CoreTweet.Streaming.Reactive``` to references.

Using ```StartObservableStream``` is the same as using ```StartStream```, without the return type is ```IObservable<StreamingMessage>``` となります。
You can disconnect the stream by calling ```Dispose()``` of a instance of ```IDisposable``` returned by ```Subscribe```.

## Sample Code ##
This code outputs following users and their tweet for 30 seconds, then disconnects.

```csharp
// using System;
// using System.Reactive.Linq;
// using System.Threading.Tasks;
// using CoreTweet;
// using CoreTweet.Streaming;
// using CoreTweet.Streaming.Reactive;

var stream = t.Streaming.StartObservableStream(StreamingType.User).Publish();

stream.OfType<FriendsMessage>()
    .Subscribe(x => Console.WriteLine("Following: " + string.Join(", ", x)));

stream.OfType<StatusMessage>()
    .Subscribe(x => Console.WriteLine("{0}: {1}", x.Status.User.ScreenName, x.Status.Text));

var disposable = stream.Connect();

await Task.Delay(30 * 1000);
disposable.Dispose();
```
