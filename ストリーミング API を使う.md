# StartStream #
```Tokens.Streaming.StartStream``` でストリーミング API に接続できます。

## type 引数 ##
ストリーミング API を [StreamingType](http://coretweet.github.io/docs/namespaceCoreTweet_1_1Streaming.html#a8c5eb73c0291bd14af419ba8318ccbf7) 列挙体の値で指定します。
この列挙体の値はそれぞれ次の API に対応します。

- User: [GET user](https://dev.twitter.com/docs/api/1.1/get/user)
- Site: [GET site](https://dev.twitter.com/docs/api/1.1/get/site)
- Filter: [POST statuses/filter](https://dev.twitter.com/docs/api/1.1/post/statuses/filter)（CoreTweet では GET メソッドでリクエストします）
- Sample: [GET statuses/sample](https://dev.twitter.com/docs/api/1.1/get/statuses/sample)
- Firehose: [GET statuses/firehose](https://dev.twitter.com/docs/api/1.1/get/statuses/firehose)

## parameters 引数 ##
リクエストを送信するときにパラメータを指定したいなら、この引数に [StreamingParameters](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1StreamingParameters.html) のインスタンスを指定しましょう。このようにパラメータを指定することが出来ます。

```csharp
new StreamingParameters(track => "茶", locations => "-122.75,36.8,-121.75,37.8")
```

また、このように ```Expression<Func<string, object>>``` を指定する以外にも、 ```IEnumerable<KeyValuePair<string, object>>``` をコンストラクタに渡したり、 ```StreamingParameters.Create``` で任意の型をパラメータとして使用できます。
詳しくは[パラメーターの指定方法](https://github.com/CoreTweet/CoreTweet/wiki/%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%83%BC%E3%81%AE%E6%8C%87%E5%AE%9A%E6%96%B9%E6%B3%95)を参照してください。

## メッセージを処理する ##
```StartStream``` の戻り値は ```IEnumerable<StreamingMessage>``` です。
```StreamingMessage``` はストリーミングで受信するメッセージを表す基底クラスです。
```MessageType``` プロパティでメッセージの種類を確認でき、メッセージのインスタンスを以下のクラスにキャストできることが保証されます。

- DeleteStatus
	- [ツイートが削除されました。](https://dev.twitter.com/docs/streaming-apis/messages#Status_deletion_notices_delete)
	- [DeleteMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DeleteMessage.html)
- DeleteDirectMessage
	- ダイレクトメッセージが削除されました。
	- [DeleteMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DeleteMessage.html)
- ScrubGeo
	- [ユーザが位置情報の削除をリクエストしました。](https://dev.twitter.com/docs/streaming-apis/messages#Location_deletion_notices_scrub_geo)
	- [ScrubGeoMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1ScrubGeoMessage.html)
- StatusWithheld
	- [ツイートの表示が地理的条件によって規制されました。](https://dev.twitter.com/docs/streaming-apis/messages#status_withheld)
	- [StatusWithheldMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1StatusWithheldMessage.html)
- UserWithheld
	- [ユーザが地理的条件によって規制されました。](https://dev.twitter.com/docs/streaming-apis/messages#user_withheld)
	- [UserWithheldMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1UserWithheldMessage.html)
- Disconnect
	- [ストリームが何らかの理由で切断されます。](https://dev.twitter.com/docs/streaming-apis/messages#Disconnect_messages_disconnect)
	- これは Twitter から切断の理由を示すメッセージが送られてきたことを表すものであり、実際に切断されたことを表すものではありません。またこのメッセージなしで切断されることもあるので注意してください。
	- [DisconnectMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DisconnectMessage.html)
- Warning
	- [現在のコネクションの状態を通知します。](https://dev.twitter.com/docs/streaming-apis/messages#Stall_warnings_warning)
	- [フォロー中のユーザが多すぎて配信しきれません。](https://dev.twitter.com/docs/streaming-apis/messages#Too_many_follows_warning)
	- [WarningMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1WarningMessage.html)
- Event
	- [ツイート以外の通知を受信しました。](https://dev.twitter.com/docs/streaming-apis/messages#Events_event)
	- [EventMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1EventMessage.html)
- Envelopes
	- [1 ユーザに対するメッセージです。](https://dev.twitter.com/docs/streaming-apis/messages#Envelopes_for_user) (SiteStreams)
	- [EnvelopesMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1EnvelopesMessage.html)
- Create
	- ツイートを受信しました。
	- [StatusMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1StatusMessage.html)
- DirectMessage
	- [ダイレクトメッセージを受信しました。](https://dev.twitter.com/docs/streaming-apis/messages#Direct_Messages)
	- [DirectMessageMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1DirectMessageMessage.html)
- Friends
	- [フォロー中のユーザ一覧を受信しました。](https://dev.twitter.com/docs/streaming-apis/messages#Friends_lists_friends)
	- [FriendsMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1FriendsMessage.html)
- Limit
	- [配信できるメッセージ量を超えました。](https://dev.twitter.com/docs/streaming-apis/messages#Limit_notices_limit)
	- [LimitMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1LimitMessage.html)
- Control
	- [Site Streams の設定に使用する URI です。](https://dev.twitter.com/docs/streaming-apis/messages#Control_messages_control)
	- [ControlMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1ControlMessage.html)
- UserDelete
	- ユーザが削除されました。公式ドキュメントでの記述はありません。
	- [UserMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1UserMessage.html)
- RawJson
	- 上記の型のいずれにも当てはまらない場合に列挙されます。
	- [RawJsonMessage](http://coretweet.github.io/docs/classCoreTweet_1_1Streaming_1_1RawJsonMessage.html)

## サンプルコード ##
このコードでは「茶」が含まれるツイートを 10 件取得して標準出力に出力して切断します。

```csharp
// using System;
// using System.Linq;
// using CoreTweet;
// using CoreTweet.Streaming;

foreach(var m in t.Streaming.StartStream(StreamingType.Filter, new StreamingParameters(track => "茶"))
            .OfType<StatusMessage>()
            .Select(x => x.Status)
            .Take(10))
    Console.WriteLine("お茶についてのツイート {0}: {1}", x.User.ScreenName, x.Text);
```

# StartObservableStream #
.NET Framework 3.5 を除くすべてのプラットフォームにおいて [Reactive Extensions](https://rx.codeplex.com/) を用いたストリーミングの処理に対応しています。
```CoreTweet.Streaming.Reactive``` を参照に加えることで、 ```StartStream``` の代わりに ```StartObservableStream``` を使用することが出来ます。

```StartObservableStream``` の使い方は ```StartStream``` とまったく同じで、戻り値が ```IObservable<StreamingMessage>``` となります。
```Subscribe``` 時に返される ```IDisposable``` の ```Dispose()``` を呼ぶことで切断することが出来ます。

## サンプルコード ##
このコードでは 30 秒間、フォロー中のユーザの一覧とツイートを標準出力に出力した後に切断します。

```csharp
// using System;
// using System.Reactive.Linq;
// using System.Threading.Tasks;
// using CoreTweet;
// using CoreTweet.Streaming;
// using CoreTweet.Streaming.Reactive;

var stream = t.Streaming.StartObservableStream(StreamingType.User).Publish();

stream.OfType<FriendsMessage>()
    .Subscribe(x => Console.WriteLine("フォロー中: " + string.Join(", ", x)));

stream.OfType<StatusMessage>()
    .Subscribe(x => Console.WriteLine("{0}: {1}", x.Status.User.ScreenName, x.Status.Text));

var disposable = stream.Connect();

await Task.Delay(30 * 1000);
disposable.Dispose();
```
