[InstagramApiSharp](https://github.com/ramtinak/InstagramApiSharp/) supports Instagram TV (ig tv).

You can find all TV functions in `IInstaApi.TVProcessor`.

### How can I get popular and suggested TV channels?
This API is TV Guide, here with this function you can get your own channel and other channels:
```C#
var tvGuide = await InstaApi.TVProcessor.GetTVGuideAsync();
```

### How can I get a single TV channel by type?
There are five different types exists for TV Channel.
1. `InstaTVChannelType.ChronoFollowing` for your following channels.
1. `InstaTVChannelType.Popular` for popular channels
1. `InstaTVChannelType.ContinueWatching` for continue watching channels
1. `InstaTVChannelType.User` for self user channel
1. `InstaTVChannelType.ForYou` suggested channels for you

```C#
var channelByType = await InstaApi.TVProcessor
     .GetChannelByTypeAsync(InstaTVChannelType.Popular, PaginationParameters.MaxPagesToLoad(1));
```

### How can I get a single TV Channel by user PK (user id)[specific user]?
```C#
var user = await InstaApi.UserProcessor.GetUserAsync("instagram");

var channelByUserId = await InstaApi.TVProcessor
     .GetChannelByIdAsync(user.Value.Pk, PaginationParameters.MaxPagesToLoad(1));
```

### How can I get suggested searches?
```C#
var suggestedSearches = await InstaApi.TVProcessor.GetSuggestedSearchesAsync();
````

### How can I search in instagram tv?
You can search username or channel name with this function
```C#
var search = await InstaApi.TVProcessor.SearchAsync("channel name or username");
```


