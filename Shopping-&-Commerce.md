You can find all shopping functions in [IInstaApi.ShoppingProcessor](https://github.com/ramtinak/InstagramApiSharp/blob/master/src/InstagramApiSharp/API/Processors/IShoppingProcessor.cs) class.

### Can I get shopping medias for an specific user?
Yes, you can use this function:
```C#
Task<IResult<InstaMediaList>>
 GetUserShoppableMediaAsync(string username,
   PaginationParameters paginationParameters);
```

### Can I get product information?
Yes, you can use this function:
```C#
Task<IResult<InstaProductInfo>>
 GetProductInfoAsync(long productId,
   string mediaPk, int deviceWidth = 720);
```

### Is there any function for shopping?
For now, no.