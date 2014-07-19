## ストリーミング API を使う

```Tokens.Streaming.StartStream``` でストリーミング API に接続できます。

次の種類のメッセージが受信されます:

* StatusMessage … ツイート
* DirectMessageMessage … ダイレクトメッセージ
* FriendsMessage … フォロー中のユーザの ID のリスト
* LimitMessage … 流れるツイートが多すぎたとき
* IdMessage … ツイートの表示制限、削除されたツイート、またはダイレクトメッセージ
* DisconnectMessage … Twitter が接続を切断したとき
* WarningMessage …  Twitter からの警告
* EventMessage … ブロック、お気に入り登録、フォロー、リストへの追加など、ツイートではないイベント
* EnvelopesMessage と ControlMessage … SiteStream のためのもの
* RawJsonMessage … 生の JSON

また、 ```MessageType``` プロパティでメッセージの種類を確認できます。

サンプルコード:

```csharp
foreach(var m in t.Streaming.StartStream(StreamingType.User))
{
    switch(m.MessageType)
    {
        case MessageType.Status:
            var status = (m as StatusMessage).Status;
            Console.WriteLine("{0}: {1}", status.User.ScreenName, status.Text);
        break;

        case MessageType.Disconnect:
            Console.WriteLine("切断されました");
        break;

        default:
        break;
    }
}
```
接続したいストリームの種類を ```StreamingType``` で指定します。

* StreamingType.User … UserStream(ホームのタイムライン)
* StreamingType.Site … SiteStream: 使用するためには特別な権限が必要です
* StreamingType.Filter … フィルタされたストリーム: リアルタイムにツイートを検索するために使われます
* StreamingType.Sample … ランダムに選ばれた大量のツイートを受信できます
* StreamingType.Firehose … Firehose をご存じないのなら、あなたには使う権限がないということでしょう

LINQ で簡単にイベントを処理できます。

```csharp
foreach(var m in t.Streaming.StartStream(StreamingType.Filter, new StreamingParameters(track => "茶"))
                    .OfType<StatusMessage>()
                    .Select(x => x.Status)
                    .Take(10))
    Console.WriteLine("お茶についてのツイート {0}: {1}", x.User.ScreenName, x.Text);
```

ご覧のように、 ```StreamingParameters``` でパラメータを指定できます。

例:

* track … 検索したいキーワードのリスト
* follow … ツイートを取得したいユーザの ID のリスト

## Reactive Extensions(Rx)

.NET 4.0 以上を使っているなら、 Rx を使ってメッセージを処理できます。

```Tokens.Streaming.StartStream``` の代わりに ```StartObservableStream``` を使い、 ```Publish()``` して、 ```Subscribe``` します。

最後に ```Connect()``` するだけです。

```Connect()``` は ```IDisposable``` オブジェクトを返します。 ```Dispost()``` を呼べばストリームを切断できます。

例:

```csharp
// using System.Reactive.Linq;

var stream = t.Streaming.StartObservableStream(StreamingType.User).Publish();

stream.OfType<FriendsMessage>()
    .Subscribe(x => Console.WriteLine("your friends: " + string.Join(", ", x)));

stream.OfType<StatusMessage>()
    .Subscribe(x => Console.WriteLine("{0}: {1}", x.Status.User.ScreenName, x.Status.Text));

var disposable = stream.Connect();

await Task.Delay(30 * 1000);
disposable.Dispose();
```
