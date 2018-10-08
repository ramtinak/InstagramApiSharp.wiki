[InstagramApiSharp](https://github.com/ramtinak/InstagramApiSharp/) supports Business accounts.

You can find all business functions in `IInstaApi.BusinessProcessor`.

### How can I get my business account information?
```C# 
var businessAccountInformation = await InstaApi.BusinessProcessor
    .GetBusinessAccountInformationAsync();
```
### How can I get my account statistics?
```C#
var statistics = await InstaApi.BusinessProcessor.GetStatisticsAsync();
```

### How can I get my promotable medias?
```C#
var promotableMedias = await InstaApi.BusinessProcessor.GetPromotableMediaFeedsAsync();
```

### How can I get insights for single media?
```C#
var insights = await InstaApi.BusinessProcessor.GetMediaInsightsAsync("MEDIA PK");
```
Note: You should pass `InstaMedia.Pk` to above function!!!!

### How can I get full insights for single media?
```C#
var fullInsights = await InstaApi.BusinessProcessor.GetFullMediaInsightsAsync("MEDIA ID");
```
Note: You should pass `InstaMedia.InstaIdentifier` to above function!!!

### How can I star a thread?
```C#
var starThread = await InstaApi.BusinessProcessor.StarDirectThreadAsync("THREAD ID");
```

### How can I unstar a thread?
```C#
var unstarThread = await InstaApi.BusinessProcessor.UnStarDirectThreadAsync("THREAD ID");
```

### How can I get instagram partners buttons?
```C#
var partnersButton = await InstaApi.BusinessProcessor.GetBusinessPartnersButtonsAsync();
```



