# Platforms where CoreTweet works
CoreTweet supports .NET 3.5 ~ 4.5, and we also provides assemblies for Windows 8 Store App and Windows Phone 8.

This is a structure of the NuGet package:
- net35 (.NET Framework 3.5)
- net40 (.NET Framework 4.0)
- net45 (.NET Framework 4.5)
- portable-net4+sl5+wp8+win8+wpa81+MonoAndroid+MonoTouch (contains set of common APIs between these platforms: some functions won't works by itself)
- portable-net45+MonoAndroid+MonoTouch (Xamarin, as same as net45)
- portable-win81+wpa81 (Universal Apps - Windows 8.1 / Windows Phone 8.1)
- win8 (Windows 8)
- wp8 (Windows Phone 8 Silverlight)

Because Silverlight requires proxy, CoreTweet doesn't work on it.

# Differences of API that can be used between platforms
On .NET 4.5, .NET 4, and Xamarin.Android / Xamarin.iOS, All of functions can be used: on other platforms, some functions won't works.

## .NET 3.5
You can't use TaskAsync methods.

## Portable Class Library and Windows / Windows Phone
You can only use async methods. And, ```ConnectionOptions.ReadWriteTimeout```, ```Proxy``` and ```BeforeRequestAction``` are disabled.

# Differences about how it works between platforms
Because of restrictions of each platforms, there are differences of behavior.

## Portable Class Library
- Content-Length will be omitted when doing POST request
- ```ConnectionOptions.UserAgent``` will be ignored
- When timeout happens, ```System.TimeoutException``` will be throwed instead of ```System.Net.WebException```
- You can't use ```System.IO.FileInfo``` as a parameter.

# Windows 8 / 8.1, Windows Phone 8.1
- On Windows 8, ```System.Net.Http.HttpClient``` will be used. On Universal Apps, ```Windows.Web.Http.HttpClient``` is used instead,
- When timeout happens, ```System.Net.WebException``` will be throwed instead of ```System.TimeoutException```
- When CoreTweet failed to parse an error as ```TwitterException```,  ```System.Net.Http.HttpRequestException``` or ```System.Exception``` will be throwed
- You can use ```Windows.Storage.Streams.IBuffer```, ```IInputStreamReference``` and ```IInputStream``` as a parameter.

# Windows Phone 8 Silverlight
- You can use ```Windows.Storage.Streams.IInputStream``` as a parameter