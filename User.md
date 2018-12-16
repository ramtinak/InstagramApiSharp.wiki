You can find all user functions in [IInstaApi.UserProcessor](https://github.com/ramtinak/InstagramApiSharp/blob/master/src/InstagramApiSharp/API/Processors/IUserProcessor.cs) class.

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

### How can I get friendship status for a user id(pk)?
```C#
var friendshipStatus = await InstaApi.UserProcessor.GetFriendshipStatusAsync(1647718432);
```

### How can I get someone's media feeds?
```C#
var userMedias = await InstaApi.UserProcessor
    .GetUserMediaAsync("username", PaginationParameters.MaxPagesToLoad(1));
```

### How can I get full user information?
This will returns you: user info, feeds, stories, broadcasts
```C#
var fullUserInfo = await InstaApi.UserProcessor.GetFullUserInfoAsync(1647718432);
```

### How can I get pending friendship list?
```C#
var pendingFriendRequests = await InstaApi.UserProcessor.GetPendingFriendRequestsAsync();
```

### How can I approve a friendship request?
```C#
var acceptFriendship = await InstaApi.UserProcessor.AcceptFriendshipRequestAsync(1647718432);
```

### How can I deny a friendship request?
```C#
var ignoreFriendship = await InstaApi.UserProcessor.IgnoreFriendshipRequestAsync(1647718432);
```

### How can I follow a user?
```C#
var followUser = await InstaApi.UserProcessor.FollowUserAsync(1647718432);
```

### How can I unfollow a user?
```C#
var unfollowUser = await InstaApi.UserProcessor.UnFollowUserAsync(1647718432);
```

### How can I get blocked user list of current user?
```C#
var blockedUsers = await InstaApi.UserProcessor.GetBlockedUsersAsync(PaginationParameters.MaxPagesToLoad(1));
```

### How can I block a user?
```C#
var blockUser = await InstaApi.UserProcessor.BlockUserAsync(1647718432);
```

### How can I unblock a user?
```C#
var unblockUser = await InstaApi.UserProcessor.UnBlockUserAsync(1647718432);
```

### How can I get user tags by username?
```C#
var userTags = await InstaApi.UserProcessor
    .GetUserTagsAsync("username", PaginationParameters.MaxPagesToLoad(1));
```

### How can I get user tags by user id (pk)?
```C#
var userTags = await InstaApi.UserProcessor
    .GetUserTagsAsync(1647718432, PaginationParameters.MaxPagesToLoad(1));
```