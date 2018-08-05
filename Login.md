If you want to login with Username, use this code:

```c#
var userSession = new UserSessionData
{
    UserName = "Username",
    Password = "Password"
};

var _instaApi = InstaApiBuilder.CreateBuilder()
    .SetUser(userSession)
    .UseLogger(new DebugLogger(LogLevel.Exceptions))
    .Build();
const string stateFile = "state.bin";
try
{
    // load session file if exists
    if (File.Exists(stateFile))
    {
        Console.WriteLine("Loading state from file");
        using (var fs = File.OpenRead(stateFile))
        {
            _instaApi.LoadStateDataFromStream(fs);
            // in .net core or uwp apps don't use LoadStateDataFromStream
            // use this one:
            // _instaApi.LoadStateDataFromString(new StreamReader(fs).ReadToEnd());
            // you should pass json string as parameter to this function.
        }
    }
}
catch (Exception e)
{
    Console.WriteLine(e);
}

if (!_instaApi.IsUserAuthenticated)
{
    // login
    Console.WriteLine($"Logging in as {userSession.UserName}");
    var logInResult = await _instaApi.LoginAsync();
    if (!logInResult.Succeeded)
    {
        Console.WriteLine($"Unable to login: {logInResult.Info.Message}");
        return;
    }
}
// save session in file
var state = _instaApi.GetStateDataAsStream();
// in .net core or uwp apps don't use GetStateDataAsStream.
// use this one:
// var state = _instaApi.GetStateDataAsString();
// this returns you session as json string.
using (var fileStream = File.Create(stateFile))
{
    state.Seek(0, SeekOrigin.Begin);
    state.CopyTo(fileStream);
}
```