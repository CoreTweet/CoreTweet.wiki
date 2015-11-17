How to reuse my tokens? Before that, let's take a look at Twitter's authentication model.

> In order to make authorized calls to Twitter’s APIs, your application must first obtain an OAuth access token on behalf of a Twitter user

( quoted from https://dev.twitter.com/oauth/overview )

```OAuth.GetTokens``` just obtains an access token for you, and what you have to store is the access token.

To do this, you have several options.

- Save ```tokens.AccessToken``` and ```tokens.AccessTokenSecret``` and use ```Tokens.Create(string, string, string, string)``` to restore the access token.

- Use ```DataContractSerializer``` or other object serializers to save and restore the whole Tokens instance.

Once you restored in the right way, your ```Tokens``` should work.