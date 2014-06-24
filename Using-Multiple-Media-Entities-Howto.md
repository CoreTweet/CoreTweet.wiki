CoreTweet supports multiple media entities since May 31, though Twitter released it on May 27.

Visit here for more details: [Multiple Media Entities in Statuses | Twitter Developers](https://dev.twitter.com/docs/api/multiple-media-extended-entities)

# Posting multiple media files
First, you need to upload photos you want to post. Use ```Tokens.Media.Upload``` for do it.

```csharp
// Tokens t;
MediaUploadResult first = t.Media.Upload(media => new FileInfo(@"C:\NicePicture.jpg"));
MediaUploadResult second = t.Media.Upload(media => new FileInfo(@"C:\GoodPicture.jpg"));
```
```FileInfo```, ```Stream```, ```IEnumerable<byte>```, or BASE64-encoded string can be used as ```media``` parameter.

After uploading, all you have to do is just tweeting. Be sure to post the tweet within 1 hour, or Twitter will delete your photo.

```csharp
Status s = t.Statuses.Update(
    status => "Multiple World!",
    media_ids => new long[] { first.MediaId, second.MediaId }
);
```
OK, just assign a list of ```MediaUploadResult.MediaId```s to ```media_ids``` to attach your images.
You can attach 1 - 28? photos at once.

In .NET 4.5 and Windows Store App, you can write using async methods like:

```csharp
MediaUploadResult[] result = await Task.WhenAll(
    t.Media.UploadAsync(media => new FileInfo(@"C:\NicePicture.jpg")),
    t.Media.UploadAsync(media => new FileInfo(@"C:\GoodPicture.jpg"))
);
Status s = await t.Statuses.UpdateAsync(
    status => "Async World!",
    media_ids => result.Select(x => x.MediaId)
);
```

# Handle multiple media entities

When only one photo is attached, you can get it from ```status.Entities.Media[0]``` as you can before.
When the tweet contains multiple photos, ```status.ExtendedEntities.Media``` contains an array of ```MediaEntity``` .
In the other word, you can check whether a tweet contains multiple media entities or not by checking whether ```status.ExtendedEntities``` is ```null``` or not.