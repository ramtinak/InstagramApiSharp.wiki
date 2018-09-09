using HttpClientHandler
```C#
var proxy = new WebProxy()
{
    Address = new Uri($"proxyHost:proxyPort"), //i.e: http://1.2.3.4.5:8080
    BypassProxyOnLocal = false,
    UseDefaultCredentials = false,

    // *** These creds are given to the proxy server, not the web server ***
    Credentials = new NetworkCredential(
    userName: "proxyUserName",
    password: "proxyPassword")
};

// Now create a client handler which uses that proxy
var httpClientHandler = new HttpClientHandler()
{
    Proxy = proxy,
};
bool needServerAuthentication = false;
// Omit this part if you don't need to authenticate with the web server:
if (needServerAuthentication)
{
    httpClientHandler.PreAuthenticate = true;
    httpClientHandler.UseDefaultCredentials = false;

    // *** These creds are given to the web server, not the proxy server ***
    httpClientHandler.Credentials = new NetworkCredential(
        userName: "serverUserName",
        password: "serverPassword");
}
var InstaApi = InstaApiBuilder.CreateBuilder()
                //// Setting up Instagram credentials
                //.SetUser(userSession)
                .UseHttpClientHandler(httpClientHandler)
                .Build();
```

using HttpClient:
```C#
var httpClient = new HttpClient(handler: httpClientHandler, disposeHandler: true)
{
    // if you want to use httpClient, you should set this
    BaseAddress = new Uri("https://i.instagram.com/api/v1/")
};
var InstaApi = InstaApiBuilder.CreateBuilder()
                //// Setting up Instagram credentials
                //.SetUser(userSession)
                .UseHttpClient(httpClient)
                // if you want to use HttpClient, you have to set this too 
                .UseHttpClientHandler(httpClientHandler)
                .Build();
```
