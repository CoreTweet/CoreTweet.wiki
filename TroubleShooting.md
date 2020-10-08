## How to use CoreTweet APIs?

Since CoreTweet API is a map of Twitter API, you should read [Twitter API Documentation](https://developer.twitter.com/overview/documentation) to use CoreTweet.

For example, when you want to request [GET statuses/home_timeline](https://developer.twitter.com/en/docs/twitter-api/v1/tweets/timelines/api-reference/get-statuses-home_timeline), just call [Tokens.Statuses.HomeTimeline](http://coretweet.github.io/docs/classCoreTweet_1_1Rest_1_1Statuses.html#a3e917ac55bdae5ff6e3d03cc021e0e95).

And when you want to specify parameters such as ```count```, just write like ```Tokens.Statuses.HomeTimeline(count => 30)``` or [its kind](https://github.com/CoreTweet/CoreTweet/wiki/Specifying-Pamameters-Howto).

**You don't have to learn about CoreTweet's API; just learn about Twitter's API.**

### How to do XXX by using CoreTweet?

- Read the [Twitter API Documentation](https://developer.twitter.com/overview/documentation).

### I need a detailed documentation.

- Read the [Twitter API Documentation](https://developer.twitter.com/overview/documentation).

---

## I've got some error.

If you have got a ```TwitterException```, it means that you had done something wrong in most cases; if not, it can be an unknown bug and please submit an issue with...

- the code or raw JSON data that reproduces the bug
- exact error messages
- anything important you think

[Visit here](https://developer.twitter.com/en/support/twitter-api/error-troubleshooting) for more information about Twitter's error messages.

Here are some errors that happen often:

### (401) Unauthorized

#### Is your OAuth token/secret and access token/secret correct?

- Double-check your token strings.

- Consider getting a new token/secret.

#### Is your bearer token revoked? (app-only authentication)

- Use the latest and valid bearer token.

### (403) Forbidden

#### Are you missing required parameter?

- Some endpoints have parameters which are required.

#### Trying to access with app-only authentication?

- You might be trying to access to an endpoint which requires a user context.

#### Trying to access only with Read permission?

- You might be trying to access to an endpoint which requires Write or Direct Message permission. Visit [Twitter Application Management](https://developer.twitter.com/en/apps) and select the appropriate permission level.

- You must re-obtain your access token after making a change.

### (429) Too Many Requests

#### Trying to access too many times in a short time?

- You have reached the [API Rate Limit](https://developer.twitter.com/en/docs/rate-limits).