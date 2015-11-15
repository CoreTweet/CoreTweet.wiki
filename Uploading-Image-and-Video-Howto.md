# Tweet with Photo

To tweet with photo, you must upload the photos before submitting the tweet.

```csharp
// Tokens t;
MediaUploadResult first = t.Media.Upload(media: new FileInfo(@"C:\NicePicture.jpg"));
MediaUploadResult second = t.Media.Upload(media: new FileInfo(@"C:\GoodPicture.jpg"));
```

`FileInfo`, `Stream`, and `IEnumerable<byte>` can be used as the parameter `media`. Otherwise, you can assign BASE64-encoded photo string to the `media_data` parameter.

After photos are uploaded, assign `MediaUploadResult.MediaId` to `media_ids` and then tweet.

```csharp
Status s = t.Statuses.Update(
    status: "My nice pictures",
    media_ids: new long[] { first.MediaId, second.MediaId }
);
```

If you want to use async methods, we recommend using `Task.WhenAll` to perform parallel uploading.

```csharp
MediaUploadResult[] result = await Task.WhenAll(
    t.Media.UploadAsync(media: new FileInfo(@"C:\NicePicture.jpg")),
    t.Media.UploadAsync(media: new FileInfo(@"C:\GoodPicture.jpg"))
);

Status s = await t.Statuses.UpdateAsync(
    status: "Async World!",
    media_ids: result.Select(x => x.MediaId)
);
```

# Tweet with Video

Uploading video to tweet is similar to uploading photos, except for using `Media.UploadChunked` instead.
In addition, the `media` parameter only accepts `Stream`. If `Length` property of specified `Stream` is not available, you must assign the total bytes to `totalBytes` parameter.

```csharp
MediaUploadResult media = t.Media.UploadChunked(
    File.OpenRead(@"C:\GreatVideo.mp4"),
    UploadMediaType.Video
);

Status s = t.Statuses.Update(
    status: "wow lol",
    media_ids: new long[] { media.MediaId }
);
```

# Operate Chunked Uploading by Manual

Though `UploadChunked` and `UploadChunkedAsync` will divide the given media by 5MB automatically, if you want to do something advanced such as retrying operation, you can manually upload each chunks just like below:

```csharp
UploadInitCommandResult initResult = t.Media.UploadInitCommand(
    total_bytes: 2241018,
    media_type: "video/mp4"
);

t.Media.UploadAppendCommand(
    media_id: initResult.MediaId,
    segment_index: 0,
    media: File.OpenRead(@"C:\GreatVideo.mp4")
);

MediaUploadResult media = t.Media.UploadFinalizeCommand(media_id: initResult.MediaId);
```