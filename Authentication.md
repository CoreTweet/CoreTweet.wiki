## Authenticate your Twitter account

In CoreTweet, authentication is very easy.

### 1. Make sure your consumer key and consumer secret are ready.

Do you know what is the consumer key? if don't, visit [here](http://www.techbusy.org/what-is-twitter-oauth-consumer-key-and-secret-key/)

### 2. Authorize your app

How to authorize my application? Use ```OAuth.Authorize``` to do it.

```csharp
OAuthSession session = OAuth.Authorize(your_consumer_key, your_consumer_secret);
```

OAuthSession contains your consumer key/secret, request token/secret, and an URI that is used to get accounts authorised.

If you use the PCL version, call ```OAuth.AuthorizeAsync``` instead.

### 3. Get access token/secret

To get access token/secret, visit ```OAuthSession.AuthorizeUri```.

Example: Open in the default web browser
```csharp
System.Diagnostics.Process.Start(session.AuthorizeUri.AbsoluteUri);
```

After signing in, you will get a PIN code (7-digit number).

You must import the PIN by inputting PIN code manually or extracting a HTML of the webpage.

```csharp
string pin = GetPinInSomeWay();

// example: by console
string pin = Console.ReadLine();
```

Have you already got a PIN code? Finally, call ```OAuth.GetTokens``` to get your tokens.

```csharp
Tokens tokens = OAuth.GetTokens(session, pin);

// you can write like this:
Tokens tokens = session.GetTokens(pin);
```

In PCL, call ```GetTokensAsync``` instead.

This ```Tokens``` class is used to access to Twitter.

OK, that's all. Now you are ready to use Twitter APIs.