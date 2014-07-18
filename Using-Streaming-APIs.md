## Use Streaming APIs

You can connect to the streaming API by ```Tokens.Streaming.StartStream```.

You will receive following types of messages:

* StatusMessage ... contains a status(tweet).
* DirectMessageMessage ... contains a direct message.
* FriendsMessage ... a list of friend's IDs.
* LimitMessage ... will be received when a rate limit occurs.
* IdMessage ... withhelds, or deleted tweets of direct messages.
* DisconnectMessage ... occurs when Twitter disconnected the stream.
* WarningMessage ...  a warning from Twitter.
* EventMessage ... non-tweet events such as blocked, favored, followed, or added to a list.
* EnvelopesMessage and ControlMessage ... for site stream.
* RawJsonMessage ... contains a raw JSON.

And you can check which type of message you received by ```MessageType``` property.

Here is the sample code:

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
            Console.WriteLine("disconected");
        break;

        default:
        break;
    }
}
```
Specify ```StreamingType``` to select which type of stream you want to use.

* StreamingType.User ... the user stream. also known as "home timeline".
* StreamingType.Site ... the site stream. a special permission is required to use this.
* StreamingType.Filter ... the filter stream. it is used to search tweets in real time.
* StreamingType.Sample ... the sample stream. you can get lots of randomly selected tweets.
* StreamingType.Firehose ... the firehose stream. if you don't know about this, probably you can't use this.

Use LINQ to handle it easier.

```csharp
foreach(var m in t.Streaming.StartStream(StreamingType.Filter, new StreamingParameters(track => "tea"))
                    .OfType<StatusMessage>()
                    .Select(x => x.Status)
                    .Take(10))
    Console.WriteLine("about tea by {0}: {1}", x.User.ScreenName, x.Text);
```

As you can see, ```StreamingParameters``` can be used to specify streaming parameters.
For example: 

* track ... a list of keywords you want to search.
* follow ... a list of users you want to watch.

## Use Reactive Extensions(Rx) for streaming

If you are using .NET 4.0 or above, you can use Rx to handle streaming messages.

First, use ```Tokens.Streaming.StartObservableStream``` instead and ```Publish()``` it.

After that, subscribe streaming events using ```Subscribe```.

Finally, just ```Connect()```.

```Connect()``` returns an ```IDisposable``` object. You can disconnect from the stream by calling ```Dispose()```.

Example code:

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