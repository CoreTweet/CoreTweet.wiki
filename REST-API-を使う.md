## REST API を使う

簡単な手順で使用することができます。

### API メソッド

Tokens クラスに次のプロパティが定義されています。

* [tokens.Account](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Account.html) …アカウントに関する API
* [tokens.Blocks](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Blocks.html) …ブロックに関する API
* [tokens.DirectMessages](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1DirectMessages.html) …ダイレクト メッセージに関する API
* [tokens.Favorites](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Favorites.html) …お気に入りに関する API
* [tokens.Friends](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Friends.html) …フォロー中のユーザーに関する API
* [tokens.Friendships](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Friendships.html) …他のユーザーとの関係に関する API
* [tokens.Geo](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Geo.html) …位置情報に関する API
* [tokens.Help](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Help.html) …Twitter のヘルプや規約に関する API
* [tokens.Lists](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Lists.html) …リストに関する API
* [tokens.SavedSearches](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1SavedSearches.html) …保存された検索に関する API
* [tokens.Search](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Search.html) …検索に関する API
* [tokens.Statuses](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Statuses.html) …ツイートに関する API
* [tokens.Trends](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Trends.html) …トレンドに関する API
* [tokens.Users](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Users.html) …ユーザーに関する API

それぞれのプロパティーには各 API にアクセスするメソッドが定義されています。

[注: API で利用するパラメーターの指定方法については[こちら](https://github.com/CoreTweet/CoreTweet/wiki/Specifying-Pamameters-Howto)]

### 例

#### プロフィール バナーを変更する

```csharp
tokens.Account.UpdateProfileBanner(banner => new FileInfo("C:\path\to\your\file"));
```

#### ユーザーをブロックする

```csharp
tokens.Blocks.Create(screen_name => "spammer");
```

#### ダイレクト メッセージを送信する

```csharp
tokens.DirectMessages.New(new { screen_name = "mom", text = "Is dinner ready yet?" });
```

#### ツイートを送信する

```csharp
tokens.Statuses.Update(new { status = "Hello" });
```

#### 画像付きのツイートを送信する

```csharp
tokens.Statuses.UpdateWithMedia(status => "My dog", media => new FileInfo("C:\dog.jpg"));
```
