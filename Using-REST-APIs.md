## Using REST APIs

... is very easy.

### API methods

you will find these properties inside of Tokens class:

* [tokens.Account](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Account.html) ... APIs about accounts
* [tokens.Blocks](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Blocks.html) ... do/undo blocking, etc
* [tokens.DirectMessages](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1DirectMessages.html) ... send/receive/delete DMs
* [tokens.Favorites](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Favorites.html) ... manage your favorites
* [tokens.Friends](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Friends.html) ... show following users
* [tokens.Friendships](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Friendships.html) ... follow/unfollow users, etc
* [tokens.Geo](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Geo.html) ... get info about places
* [tokens.Help](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Help.html) ... configuration, rate limits, langs, etc
* [tokens.Lists](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Lists.html) ... manage lists
* [tokens.SavedSearches](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1SavedSearches.html) ... manage saved search queries
* [tokens.Search](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Search.html) ... do searching tweets
* [tokens.Statuses](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Statuses.html) ... update/delete tweets, etc
* [tokens.Trends](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Trends.html) ... check trending topics
* [tokens.Users](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Users.html) ... show/search users, etc

And each of properties contain methods to access APIs.

[Note: If you don't know how to specify API parameters, visit [here](https://github.com/CoreTweet/CoreTweet/wiki/Specifying-Pamameters-Howto)]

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
