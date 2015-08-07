## REST API を使う

簡単な手順で使用することができます。

### API メソッド

Tokens クラスに次のプロパティが定義されています。

プロパティ | 説明
--- | ---
[Account](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Account.html) | アカウントに関する API
[Application](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Application.html) | API Rate Limits に関する API
[Blocks](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Blocks.html) | ブロックに関する API
[DirectMessages](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1DirectMessages.html) | ダイレクト メッセージに関する API
[Favorites](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Favorites.html) | お気に入りに関する API
[Friends](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Friends.html) | フォロー中のユーザーに関する API
[Friendships](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Friendships.html) | 他のユーザーとの関係に関する API
[Geo](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Geo.html) | 位置情報に関する API
[Help](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Help.html) | Twitter のヘルプや規約に関する API
[Lists](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Lists.html) | リストに関する API
[Media](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Media.html) | 画像や動画のアップロードに関する API
[Mutes.Users](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1MutesUsers.html) | ミュートに関する API
[SavedSearches](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1SavedSearches.html) | 保存された検索に関する API
[Search](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Search.html) | 検索に関する API
[Statuses](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Statuses.html) | ツイートに関する API
[Trends](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Trends.html) | トレンドに関する API
[Users](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Users.html) | ユーザーに関する API

それぞれのプロパティには各 API にアクセスするメソッドが定義されています。

[注: API で利用するパラメーターの指定方法については[こちら](%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%83%BC%E3%81%AE%E6%8C%87%E5%AE%9A%E6%96%B9%E6%B3%95)]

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
