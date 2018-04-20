## 使用 REST API

... 是非常容易的。

### API 方法

在 Tokens 类中，您会找到以下属性：

属性 | 简介
--- | ---
[Account](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Account.html) | 关于账号的 API
[Application](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Application.html) | 显示 API 频率限制
[Blocks](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Blocks.html) | 封锁或取消封锁等
[DirectMessages](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1DirectMessages.html) | 发送/接收/删除私信
[Favorites](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Favorites.html) | 管理您的喜爱条目
[Friends](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Friends.html) | 显示粉丝数
[Friendships](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Friendships.html) | 关注/取关用户等
[Geo](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Geo.html) | 获取位置的信息
[Help](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Help.html) | 配置、频率上限、语言等
[Lists](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Lists.html) | 管理列表
[Media](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Media.html) | 上传图像或视频
[Mutes.Users](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1MutesUsers.html) | 静音/取消静音等
[SavedSearches](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1SavedSearches.html) | 管理已保存的搜索
[Search](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Search.html) | 搜索一条 tweet
[Statuses](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Statuses.html) | 发布/删除 tweets 等
[Trends](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Trends.html) | 查看热门话题
[Users](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Users.html) | 搜索/查看用户等

And each of properties contain methods to access APIs.

[Note: If you don't know how to specify API parameters, visit [here](Specifying-Pamameters-Howto)]

### Examples

#### Update profile banner

```csharp
tokens.Account.UpdateProfileBanner(banner => new FileInfo("C:\path\to\your\file"));
```

#### Block a user

```csharp
tokens.Blocks.Create(screen_name => "spammer");
```

#### Send a direct message

```csharp
tokens.DirectMessages.New(new { screen_name = "mom", text = "Is dinner ready yet?" });
```

#### Send a new tweet

```csharp
tokens.Statuses.Update(new { status = "Hello" });
```

#### Upload a tweet with an image

```csharp
tokens.Statuses.UpdateWithMedia(status => "My dog", media => new FileInfo("C:\dog.jpg"));
```
