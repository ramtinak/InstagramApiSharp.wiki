There are many functions exists for user. You can see some of it in here:

### How can I get current user information?
```C#
var currentUser = await InstaApi.UserProcessor.GetCurrentUserAsync();
```
Note: I suggest you to use `InstaApi.UserProcessor.GetUserInfoByIdAsync` or `InstaApi.UserProcessor.GetUserInfoByUsernameAsync` to get current user information.
```C#
var currentUser = await InstaApi
    .UserProcessor.GetUserInfoByIdAsync(InstaApi.GetLoggedUser().LoggedInUser.Pk);
```

### How can I get a tiny user information?
```C#
var user = await InstaApi.UserProcessor.GetUserAsync("username");
```
Note: don't use `GetUserAsync`, it doesn't have a lot of properties. Use `InstaApi.UserProcessor.GetUserInfoByIdAsync` or `InstaApi.UserProcessor.GetUserInfoByUsernameAsync` instead.

### How can I get user information by username?
```C#
var userInfo = await InstaApi.UserProcessor
    .GetUserInfoByUsernameAsync("username");
```

### How can I get user information by user id (pk)?
```C#
var userInfo = await InstaApi
    .UserProcessor.GetUserInfoByIdAsync(1647718432);
```

### How can I get followers list for current user?
```C#
var currentFollowsers = await InstaApi.UserProcessor
    .GetCurrentUserFollowersAsync(PaginationParameters.MaxPagesToLoad(1));
```

### How can I get followers list of someone by username?
```C#
var userFollowers = await InstaApi.UserProcessor
    .GetUserFollowersAsync("username", PaginationParameters.MaxPagesToLoad(1));
````

### How can I get following list of someone by username?
```C#
var userFollowings = await InstaApi.UserProcessor
    .GetUserFollowingAsync("username", PaginationParameters.MaxPagesToLoad(1));
```

### How can I get recent activity?
```C#
var recentActivity = await InstaApi.UserProcessor
    .GetRecentActivityFeedAsync(PaginationParameters.MaxPagesToLoad(1));
```




