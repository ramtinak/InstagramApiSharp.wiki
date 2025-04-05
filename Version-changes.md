v1.8.1 [Public Version]
- [Add] .NET6.0 and .NET8.0 support
- [Add] RemoveBioLinksAsync to AccountProcessor
- [Add] AddOrUpdateBioLinkAsync to AccountProcessor
- [Remove] csrftoken and cookies usage
- [Exclude] BouncyCastle library for .NET6.0 or .NET8.0 frameworks

v1.8.0 release [ Public Version ]
- [Add] support for reels media
- [Add] support for uploading reels
- [Add] 261 api version
- [Add] LikeStoryAsync/UnLikeStoryAsync to StoryProcessor
- [Add] support for uploading story link
- [Add] support for story link
- [Add] ValidateUriAsync to StoryProcessor
- [Bugfix] for GenerateUploadId()
- [Fix] issue with auto_expand_chaining null (#597) by @bman46
	* Update depends
	* Fix null value exception
	* Allow null value instead
	* Remove excess using

- [Update] all thread client_context functions
- [Update] SendDirectPhotoAsync to latest version
- [Update] LiveProcessor.CreateAsync

v1.7.3 [ Public Version Release ]
- [Bugfix] for ChangePasswordAsync ( thx to @behi1ty for report )
- [Add] checkpoint required error ( thx to @bman46 )
- [Update] GenerateUploadId
- [Tiny update] for ChallengeLoginInfo/TwoFactorLoginInfo

v1.7.2 release [ Public Version ]
- [Update] TwoFactorLoginAsync ( thx to @bman46 )

v1.7.1 release [ Public Version ]
- [Bugfix] for GetUserMediaAsync, GetUserMediaByIdAsync [ thx to @bynifaciy ]
- [Bugfix] for GetUserAsync
- [Bugfix] for GetDirectInboxThreadAsync

v1.7.0 release [ Public Version ]
- [Drop support] for .NETFramework 4.5.2 and .NETStandard 1.3
- [Update] api version to v180.0.0.31.119
- [Update] library to recent changes in Instagram
- [Update] LoginAsync
- [Update] TwoFactorLoginAsync
- [Update] LoginWithFacebookAsync
- [Update] VerifyCodeForChallengeRequireAsync
- [Update] ChangePasswordAsync
- [Update] GetCurrentUserAsync [ thx to @u8989332 ]

v1.6.0 release [ Public Version ]
- [Add] support for NETFramework4.6.1
- [Add] GetEncryptedPassword to ExtensionHelper for .NETFramework 4.6.1 or newer and NETStandard 2.0 or newer
- [Add] IRegistrationService and RegistrationService
- [Add] CreateNewAccountWithPhoneNumberAsync to IRegistrationService
- [Add] CreateNewAccountWithEmailAsync to IRegistrationService
- [Add] GenerateRandomBirthday to IRegistrationService
- [Add] GetFirstContactPointPrefillAsync to RegistrationService
- [Add] FirstLauncherSyncAsync to IRegistrationService
- [Add] FirstQeSyncAsync to IRegistrationService
- [Add] CheckUsernameAsync to IRegistrationService
- [Add] InstaCheckEmailRegistration to IRegistrationService
- [Add] CheckEmailAsync to IRegistrationService
- [Add] GetSignupConsentConfigAsync to IRegistrationService
- [Add] SendRegistrationVerifyEmailAsync to IRegistrationService
- [Add] CheckRegistrationConfirmationCodeAsync to IRegistrationService
- [Add] GetSiFetchHeadersAsync to IRegistrationService
- [Add] GetUsernameSuggestionsAsync to IRegistrationService
- [Add] CheckAgeEligibilityAsync to IRegistrationService
- [Add] GetOnboardingStepsAsync to IRegistrationService
- [Add] NewUserFlowBeginsConsentAsync to IRegistrationService
- [Add] GetMultipleAccountsFamilyAsync to IRegistrationService
- [Add] GetZrTokenResultAsync to IRegistrationService
- [Add] LauncherSyncAsync to IRegistrationService
- [Add] QeSyncAsync to IRegistrationService
- [Add] NuxNewAccountSeenAsync to IRegistrationService
- [Add] GetContactPointPrefillAsync to IRegistrationService
- [Add] SmsVerificationCode property to IRegistrationService
- [Add] AccountRegistrationPhoneNumber to IRegistrationService
- [Add] CheckPhoneNumberAsync to IRegistrationService
- [Add] SendSignUpSmsCodeAsync to IRegistrationService
- [Add] VerifySignUpSmsCodeAsync to IRegistrationService

v1.5.0.2
- [Bugfix] Fix ChangeProfilePictureAsync in AccountProcessor [ by @juliendu11 ]
- [Bugfix] for parsing `created_at_utc` in comments [ by @Anushiravani ]
- [Add] additional error handlers  [ by @fatihdumanli ]

v1.5.0.1
- [Bugfix] for adding header

v1.5.0.0
- [Update] api version and signature key to v126.0.0.25.121
- [Update] Headers and constants
- [Update] GetUserTimelineFeedAsync, Constants and some others
- [Update] a lot of things related to login and other things
- [Add] SendRequestsBeforeLoginAsync to InstaApi
- [Add] SendRequestsAfterLoginAsync to InstaApi

v1.4.0.1
- Change license to MIT

v1.4.0.0
- [Add] GetTopicalExploreFeedAsync to FeedProcessor (new explore page)
	Supports explore categories, ig tv videos

v1.3.5.0
- [Add] UserTag support in InstaVideoUpload (video upload with user tags)
- [Add] video usertags support for uploading album

v1.3.4.6
- [Bugfix] for slider emoji in story upload
- [Add] CropWidth and CropHeight as parameter for CreateHighlightFeedAsync (thx to [@szokeptr](https://github.com/szokeptr))
- [Add] LastPermanentItem property to InstaDirectInboxThread by [@estgold](https://github.com/estgold)
- [Add] RelatedHashtags to GetTopHashtagMediaListAsync 
- [Update] GetTopHashtagMediaListAsync
- [Update] GetRecentHashtagMediaListAsync
- [Update] api version to 86.0.0.24.87 (it's default now)

v1.3.4.5
- [Add] GetLoggedInChallengeDataInfoAsync to IInstaApi
- [Add] AcceptChallengeAsync to IInstaApi [THIS IS ME feature]  (check [#204](https://github.com/ramtinak/InstagramApiSharp/issues/#204))
- [Bugfix] for highlights media converter
- [Bugfix] for challenge response for logged in user

v1.3.4.4
- [Bugfix] for login with 2FA enabled (thx to [@vivan-snapretail](https://github.com/vivan-snapretail) for report)
- [Add] Dashmanifest property for postlive
- [Add] Support Uploading Story Countdown in InstaStoryUploadOptions
- [Add] GetCountdownsStoriesAsync to StoryProcessor
- [Add] FollowCountdownStoryAsync to StoryProcessor
- [Add] UnFollowCountdownStoryAsync to StoryProcessor

v1.3.4.3
- [Bugfix] for BusinessProcessor.GetStatisticsAsync [ by [@estgold](https://github.com/estgold) ]
- [Bugfix] for GetStoryMediaViewersAsync (thx to [@tommasoceschia](https://github.com/tommasoceschia) for report)
- [Add] HttpRequestProcessor to IInstaApi
- [Add] GetApiVersionInfo to IInstaApi
- [Add] GetUserAgent to IInstaApi

v1.3.4.2
- [Bugfix] for InstaRecentActivityConverter timestamp for different cultures [ by [@estgold](https://github.com/estgold) ]
- [Bugfix] for media products (thx to [@tommasoceschia](https://github.com/tommasoceschia) for report)

v1.3.4.1
- [Bugfix] for UploadStoryPhotoWithUrlAsync
- [Bugfix] for ProductTags (thx to [@tommasoceschia](https://github.com/tommasoceschia) for report)
- [Add] some new properties to InstaProduct class
- [Add] support for Questions in InstaStoryUploadOptions
- [Update] facebook login function
- [Update] story slider

v1.3.4.0
- [Add] IWebProcessor to IInstaApi (instagram web api for account data)
- [Add] GetAccountInfoAsync to WebProcessor
- [Add] GetFollowRequestsAsync to WebProcessor
- [Add] GetFormerBiographyTextsAsync to WebProcessor
- [Add] GetFormerBiographyLinksAsync to WebProcessor
- [Add] GetFormerUsernamesAsync to WebProcesor
- [Add] GetFormerFullNamesAsync to WebProcessor
- [Add] GetFormerPhoneNumbersAsync to WebProcessor
- [Add] GetFormerEmailsAsync to WebProcessor

v1.3.3.5
- [Bugfix] for GetDirectInboxThreadAsync pagination (thx to [@Hoaas](https://github.com/hoaas) for report)
- [Add] VisualMedia support in direct thread item (check [#174](https://github.com/ramtinak/InstagramApiSharp/issues/174) issue) (thx to [@aspmaker](https://github.com/aspmaker) for report)
- [Add] ActionBlockEnd to ResultInfo (Displaying ActionBlock end date. Used For awaiting liking etc.) (thx to [@mihey8800](https://github.com/mihey8800) for PR)
- [Add] Videos property to InstaInboxMedia (direct media item)
- [Update] direct item Users and LeftUsers models class
- [Remove] StartFromId function from PaginationParameters class (use StartFromMaxId instead)

v1.3.3.4
- [Update] InstaUserInfo (thx to [@RowanFazio](https://github.com/rowanFazio) for PR)
- [Change] InstaStory.Items to InstaStoryItem
- [Add] StoryQuestionsResponderInfos property to InstaStoryItem
- [Add] Countdowns property to InstaStoryItem
- [Add] ImportedTakenAt property to InstaStoryItem
- [Add] AnswerToStoryQuestionAsync to StoryProcessor
- [Add] support for Mentions in InstaStoryUploadOptions

v1.3.3.3
- [Bugfix] for GetUserFollowersAsync
- [Bugfix] for GetUserFollowingAsync
- [Rename] GetLocationFeedAsync to GetLocationStoriesAsync
- [Rename] InstaHashtagMediaList to InstaSectionMediaList
- [Add] some new properties to PaginationParameters
- [Add] GetTopLocationFeedsAsync to LocationProcessor 
- [Add] GetRecentLocationFeedsAsync to LocationProcessor
- [Add] GetAccountDetailsAsync to BusinessProcessor
- [Update] GetRecentHashtagMediaListAsync pagination 
- [Update] GetUserTimelineFeedAsync pull refresh

v1.3.3.2
- [Add] InstaStoryFriendshipStatus class
- [Update] GetStoryFeedAsync
- [Update] GetUserStoryAsync
- [Update] GetFullUserInfoAsync
- [Update] GetFriendshipStatusAsync
- [Update] BlockUserAsync/UnBlockUserAsync
- [Update] IgnoreFriendshipRequestAsync
- [Update] HideMyStoryFromUserAsync/UnHideMyStoryFromUserAsync
- [Update] MuteFriendStoryAsync/UnMuteFriendStoryAsync
- [Update] MuteUserMediaAsync/UnMuteUserMediaAsync
- [Update] FollowUserAsync/UnFollowUserAsync
- [Update] InstaStory.FriendshipStatus (support muting)
- [Update] InstaFullUserInfo.UserDetail.FriendshipStatus
- [Update] InstaStoryFeed.Broadcasts
- [Update] InstaStoryFeed.PostLives
- [Update] InstaReelFeed.FriendshipStatus

v1.3.3.1
- [Add] ShareMediaAsStoryAsync to StoryProcessor
- [Add] HasViewerSaved property to InstaMedia
- [Add] converters for all live broadcast classes
- [Add] pagination to GetDiscoverTopLiveAsync
- [Add] LoginWithFacebookAsync to IInstaApi

v1.3.3.0
- [Bugfix] for followers and followings get functions
- [Bugfix] for SendGetRequestAsync
- [Bugfix] for GetTopHashtagMediaListAsync (thx to [@huseyinkarael](https://github.com/huseyinkarael) for report)
- [Bugfix] for GetRecentHashtagMediaListAsync (thx to [@huseyinkarael](https://github.com/huseyinkarael) for report)
- [Bugfix] for GetArchivedMediaAsync pagination
- [Bugfix] for GetUserTagsAsync (thx to [@hamidrh](https://github.com/hamidrh) for bugfix)
- [Rename] GetLikeFeedAsync to GetLikedFeedAsync
- [Rename] SendLikeAsync to SendDirectLikeAsync
- [Add] GetUserFollowersByIdAsync to UserProcessor
- [Add] GetUserFollowingByIdAsync to UserProcessor 
- [Add] SaveMediaAsync to MediaProcessor
- [Add] UnSaveMediaAsync to MediaProcessor
- [Add] GetSavedFeedAsync to FeedProcessor
- [Add] support story question in InstaStoryItem
- [Add] GetUserShoppableMediaByIdAsync to ShoppingProcessor
- [Add] GetUserMediaByIdAsync to UserProcessor
- [Add] GetBestFriendsAsync to UserProcessor
- [Add] GetBestFriendsSuggestionsAsync to UserProcessor
- [Add] AddBestFriendsAsync to UserProcessor
- [Add] DeleteBestFriendsAsync to UserProcessor
- [Update] GetUserTagsAsync pagination
- [Update] GetTagFeedAsync pagination
- [Update] GetUserTimelineFeedAsync pagination
- [Update] GetSavedFeedAsync
- [Update] GetLikedFeedAsync pagination
- [Update] GetRecentHashtagMediaListAsync pagination
- [Update] GetTopHashtagMediaListAsync pagination
- [Update] ApproveDirectPendingRequestAsync
- [Update] GetUserShoppableMediaAsync pagination
- [Update] GetUserShoppableMediaAsync pagination

v1.3.2.3
- [Bugfix] for Blocked users
- [Add] SendDirectProfileToRecipientsAsync

v1.3.2.2
- [Bugfix] for user activities timespan
- [Add] support for story sliders
- [Add] VoteStorySliderAsync to StoryProcessor
- [Add] some new properties to InstaStoryItem
- [Add] StorySliderVoters to InstaStoryItem
- [Add] Slider to InstaStoryUploadOptions
- [Add] Fail<T>(Exception, T, ResponseType) to Result
- [Add] NetworkProblem to ResponseType

v1.3.2.1
- [Add] support story poll to InstaStoryItem
- [Add] ViewerVote property to InstaStoryPollStickerItem
- [Add] story voters support in InstaStoryItem
- [Add] Viewers property to InstaStoryItem
- [Add] viewers and voters in GetStoryMediaViewersAsync function
- [Add] pagination to GetStoryMediaViewersAsync
- [Add] GetStoryPollVotersAsync to StoryProcessor
- [Add] VoteStoryPollAsync to StoryProcessor
- [Add] SetTimeout to IInstaApi
- [Add] story options (add locations, hashtags or poll questions) to UploadStoryPhotoAsync and UploadStoryVideoAsync

v1.3.2.0
- [Add] Api Version 76
- [Set] api version v76 as default (for new logins)
- [Update] GetStatisticsAsync
- [Update] highlight values
- [Add] SendDirectHashtagAsync to MessagingProcessor
- [Add] SendDirectHashtagToRecipientsAsync to MessagingProcessor
- [Add] support Hashtag message in direct threads
- [Add] support LiveViewerInvite in direct message
- [Add] ShareLiveToDirectThreadAsync to LiveProcessor
- [Add] ShareLiveToDirectRecipientAsync to LiveProcessor
- [Update] GetUserTimelineFeedAsync

v1.3.1.8
- [Add] refresh to timeline feed
- [Bugfix] for LoginWithCookiesAsync

v1.3.1.7
- [Add] support for postlives
- [Add] like in directs
- [Add] Challenge support in 2FALogin

v1.3.1.6
- [Add] timespan for InstaAudio
- [Add] support for dynamically setting httphandler

v1.3.1.3
- [Add] top searches in discover processor
- [Add] LoginWithCookiesAsync to IInstaApi
- [Bugfix] for live comments get
- [Bugfix] for SearchPlacesAsync

v1.3.1.1
- [Bugfix] fix for hashtags deserialize on api version 64
- [Add] RichText support in API Version 64 for Activities

v1.3.1.0
- [Add] set/get timezone and timezone offset 
- [Bugfix] for MarkDirectThreadAsSeenAsync (thx to [@burak1000](https://github.com/burak1000) for report)
- [Add] PaginationParameters to SearchPlacesAsync

v1.3.0.0
- [Add] SendDirectLinks with recipients and threadId to MessagingProcessor (thx to [@estgold](https://github.com/estgold) for PR)
- [Add] ArchiveMediaAsync to MediaProcessor
- [Add] UnArchiveMediaAsync to MediaProcessor
- [Add] GetArchivedMediaAsync to MediaProcessor
- [Add] GetPresenceOptionsAsync to AccountProcessor
- [Add] EnablePresenceAsync to AccountProcessor
- [Add] DisablePresenceAsync to AccountProcessor
- [Add] BlockUserCommentingAsync to CommentProcessor
- [Add] UnblockUserCommentingAsync to CommentProcessor
- [Add] GetBlockedCommentersAsync to CommentProcessor
- [Update] FriendshipStatus property in GetUserAsync

v1.2.0.1
- [Bugfix] for recent activities return following activities

v1.2.0
- [Add] ISessionHandler for save/load session to IInstaApiBuilder (thx to [@estgold](https://github.com/estgold) for PR)
- [Bugfix] for GetSecuritySettingsInfoAsync
- [Add] GetBlockedUsersAsync to UserProcessor
- [Add] SwitchToPersonalAccountAsync to AccountProcessor
- [Add] SetHttpRequestProccesor in IInstaApiBuilder (thx to [@estgold](https://github.com/estgold) for PR)
- [Add] GetRecoveryOptionsAsync to IInstaApi
- [Bugfix] for VerifyCodeForChallengeRequireAsync
- [Rename] GetBlockedStorySharingUsersStory to GetBlockedUsersFromStoriesAsync
- [Add] voice message support to direct thread item (Api version v74 or newer is required => `InstaApi.SetApiVersion(InstaApiVersionType.Version74)`)
- [Add] animated image (gif) message support to direct thread item (Api version v74 or newer is required => `InstaApi.SetApiVersion(InstaApiVersionType.Version74)`)


v1.1.6.2
- [Update] A change in builder to made it IoC/DI compatible (thx to [@raminmt](https://github.com/RaminMT) for PR)

v1.1.6.1
- [Bugfix] for GetFollowingRecentActivityFeedAsync pagination [now works correctly]
- [Add] new UploadAlbumAsync (check [#95 issue](https://github.com/ramtinak/InstagramApiSharp/issues/95))
- [Add] GetBlockedMediasAsync to MediaProcessor
- [Add] GetMediaByIdsAsync to MediaProcessor for getting multiple medias

v1.1.6.0
- [Bugfix] for GetFollowingRecentActivityFeedAsync pagination
- [Add] InstaImageUpload class (use this for uploading photo/album from now)
- [Add] User tags support to UploadAlbumAsync (see [album wiki page](https://github.com/ramtinak/InstagramApiSharp/wiki/Upload-album))
- [Update] UploadPhotoAsync (you should use InstaImageUpload instead! see [photo wiki page](https://github.com/ramtinak/InstagramApiSharp/wiki/Upload-photo))

v1.1.5.5
- [Update] Result with more error support
- [Add] MutualFirst flag added to GetUserFollowersAsync

v1.1.5.2
- [Add] ability to request verification code again (thx to [@sh2ezo](https://github.com/sh2ezo) for PR)
- [Support] NetStandard 1.3
- [Update] InstaRecentActivityConverter
- [Add] PaginationParameters support to GetCollectionsAsync
- [Rename] GetCollectionAsync to GetSingleCollectionAsync
- [Add] PaginationParameters support to GetSingleCollectionAsync
- [Add] GetLocationInfoAdd GetLocationInfo to LocationProcessor to LocationProcessor
- [Add] EditCollectionAsync to CollectionProcessor

v1.1.5.1
- [Add] to VerifyEmailByVerificationUriAsync to AccountProcessor
- [Add] DeleteDirectThreadAsync to MessagingProcessor
- [Add] DeleteSelfMessageAsync to MessagingProcessor

v1.1.5.0
- [Bugfix] for GetUserAsync
- [Add] user tags support to UploadPhotoAsync
- [Add] user tags edit to EditMediaAsync
- [Add] Product tags to InstaMedia
- [Add] user tag support to InstaCarouselItem
- [Add] ShoppingProcessor
- [Add] GetUserShoppableMediaAsync to ShoppingProcessor and UserProcessor
- [Add] GetProductInfoAsync to ShoppingProcessor
- [Add] MarkUserAsOverageAsync to UserProcessor
- [Add] FavoriteUserAsync and UnFavoriteUserAsync to UserProcessor
- [Add] FavoriteUserStoriesAsync and UnFavoriteUserStoriesAsync to UserProcessor
- [Add] MuteUserMediaAsync and UnMuteUserMediaAsync to UserProcessor
- [Add] HideMyStoryFromUserAsync and UnHideMyStoryFromUserAsync to UserProcessor
- [Add] MuteFriendStoryAsync and UnMuteFriendStoryAsync to UserProcessor
- [Add] GetBlockedStorySharingUsersStory to StoryProcessor

v1.1.4.4
- [Bugfix] for phone number/email login (now you can login with phone/email to as well) (spectial thanks to [@learn-itnow](https://github.com/learn-itnow) for his help)

v1.1.4.3
- [Update] PaginationParameters, change NextId to NextMaxId
- [Add] NextMinId to PaginationParameters (for comments)
- [Bugfix] for GetMediaCommentsAsync
- [Bugfix] for GetMediaRepliesCommentsAsync

v1.1.4.2
- [Bugfix] Unique guid for devices (now instagram won't suspicious, relogin required)

v1.1.4.1 
- [Minor bugfix] for GetUserAsync in UserProcessor

v1.1.4.0
- [Bugfix] for RavenReplayChainCount in direct thread item
- [Update] tiny update for story seen uri
- [Add] MarkStoryAsSeenAsync to StoryProcessor
- [Add] GetHighlightMediasAsync to StoryProcessor
- [Add] ReplyToStoryAsync to StoryProcessor
- [Bugfix] for Result.GetResponseType

v1.1.3.8
- [Bugfix] For checkpoint issue thx to [@hermaphros](https://github.com/hermaphros) for solution
- [Bugfix] For GetFullUserInfoAsync
- [Add] FriendshipStatus to InstaUserInfo
- [Add] ProfileContextIds to InstaUserInfo

v1.1.3.7
- [Update] SearchUserByLocationAsync
- [Bugfix] for GetStoryFeedAsync (thx to [@iancona](https://github.com/iancona) for report)
- [Update] LoginAsync
- [Add] ActionBlocked to ResponseType
- Some minor improvements

v1.1.3.6
- [Bugfix] For GetExploreFeedAsync pagination
- [Bugfix] For direct reel share
- [Bugfix] For GetMediaCommentLikersAsync
- [Update] InstaComment
- [Update] ShareMediaToThreadAsync
- [Add] GetRankedRecipientsByUsernameAsync to MessagingProcessor
- [Add] ShareMediaToUser to MessagingProcessor

v1.1.3.5
- [Add] Support reel share in direct threads
- [Add] Remove follower
- [Add] Translate biography
- [Add] Translate comments/captions
- [Add] Search places (in facebook)
- [Bugfix] For SetApiVersion  

v1.1.3.4
- [Update] Microsoft.NETCore.UniversalWindowsPlatform (uwp)

v1.1.3.3
- [Bugfix] For direct inbox/thread/pending

v1.1.3.2
- [Add] StoryFeedMedia and ShowOneTapTooltip to InstaStoryItem
- [Add] Get user from nametag image
- [Add] Upload nametag image
- [Add] PaginationParameters to GetDirectInboxAsync
- [Add] PaginationParameters to GetDirectInboxThreadAsync
- [Add] PaginationParameters to GetPendingDirectAsync

v1.1.3.1
- [Add] Get branded content approval to BusinessProcessor
- [Add] Search branded users to BusinessProcessor
- [Add] Enable/disable branded approval to BusinessProcessor
- [Add] Remove/add users to branded whitelist to BusinessProcessor
- [Add] Add users to group threads
- [Bugfix] For uploading photo/video/album

v1.1.3.0
- [Add] Suggested users
- [Add] Follow/Unfollow hashtags
- [Add] Get stories of an hashtag
- [Add] Get recent hashtag medias
- [Add] Get ranked hashtag medias
- [Add] Sync phone contact
- [Add] Get direct users presence
- [Add] Get friendship status for multiple ids
- [Add] Get suggested hashtags
- [Add] Get following hashtags information
- [Add] Get suggestion details
- [Add] Get highlights archive
- [Add] Get highlights archive medias
- [Business wiki page added](https://github.com/ramtinak/InstagramApiSharp/wiki/Business-account)

v1.1.2.8
- [Bugfix] for uploading album (photos)

v1.1.2.7
- [Support] DebugLogger for uwp

v1.1.2.6
- [Add] SetRequestDelay to IInstaApi
- [Wiki update] for [FAQ page](https://github.com/ramtinak/InstagramApiSharp/wiki/FAQ)

v1.1.2.5
- [Bugfix] for uploading video album (thx to [@rasaradin](https://github.com/rasaradin) for report)

v1.1.2.4
- [Add] ValidateUrlAsync to BusinessProcessor
- [Add] GetBusinessPartnersButtonsAsync to BusinessProcessor
- [Add] AddOrChangeBusinessButtonAsync to BusinessProcessor
- [Add] RemoveBusinessButtonAsync to BusinessProcessor
- [Add] GetSuggestedCategoriesAsync to BusinessProcessor
- [Add] GetCategoriesAsync to BusinessProcessor
- [Add] GetSubCategoriesAsync to BusinessProcessor
- [Add] SearchCityLocationAsync to BusinessProcessor
- [Add] ChangeBusinessCategoryAsync to BusinessProcessor
- [Add] GetBusinessAccountInformationAsync to BusinessProcessor
- [Add] RemoveBusinessLocationAsync to BusinessProcessor
- [Add] UpdateBusinessInfoAsync to BusinessProcessor

v1.1.2.3
- [Bugfix] for [#58](https://github.com/ramtinak/InstagramApiSharp/issues/58) (thx to [@mstrifonov](https://github.com/mstrifonov) and [@murdock477](https://github.com/murdock477) for report and tests)

v1.1.2.2
- [Change] minimun target platform to 10240(uwp)

v1.1.2.1
- [Update] edit media function (location support)
- [Bugfix] for caption in upload photo [large photo]
- [Bugfix] for caption in upload video [large video]
- [Bugfix] for caption in upload album [large album]

v1.1.2.0
- [Bugfix] for [#55](https://github.com/ramtinak/InstagramApiSharp/issues/55) and add some properties to InstaFeed
- [Bugfix] for [#53](https://github.com/ramtinak/InstagramApiSharp/issues/53) and add some properties to InstaRecentActivityFeed
- [Add] Set accept language to InstaApi (thx to [@Lorymi](https://github.com/Lorymi) )
- [Cleanup] and code refactoring some classes
- [Add] Report media to MediaProcessor
- [Add] Report user to UserProcessor
- [Add] Business support to IInstaApi.BusinessProcessor

v1.1.1.1
- [Add] upload story with link address support(story cta) (only works for verified accounts or accounts with more than 10k followers)

v1.1.1.0
- [Add] auto accept consent require in signup with phone and email
- [Update] signup with phone and email. (no need to call LoginAsync after account created.)
- [Add] submit phone number for challenge require (special thx to [@learn-itnow](https://github.com/learn-itnow) for helping me)
- [Add] support for changing api version(v35, v44 and v61), in IInstaApiBuilder
- [Revert] api version to v44 as default (this will fixes consent required issue) (special thx to [@learn-itnow](https://github.com/learn-itnow) for helping me)
- [Remove] static from HttpHelper class
- [Update] challenge functions for using current device information
- [Add wiki] FAQ page

v1.1.0.9
- [Rename]  SuggestedSearchesAsync to GetSuggestedSearchesAsync in TVProcessor
- [Bugfix]  for GetFullUserInfoAsync
- [Update]  [Direct messaging wiki](https://github.com/ramtinak/InstagramApiSharp/wiki/Direct-messaging)
- [Add]  [TV wiki](https://github.com/ramtinak/InstagramApiSharp/wiki/TV)

v1.1.0.8
- [Add] CheckUsernameAsync to IInstaApi
- [Add] GetRequestForDownloadAccountDataAsync to AccountProcessor
- [Add] Progress changed action to change profile picture
- [Bugfix] for GetFullUserInfoAsync (thx to https://t.me/rohollah for report)
- [Bugfix] for random android version (thx to [@aspmaker](https://github.com/aspmaker) )
- [Cleanup] some functions
- [Add] InactiveUser to InstaLoginResult

v1.1.0.7
- [Bugfix] for ShareMediaToThreadAsync (thx to [@huseyinkarael](https://github.com/huseyinkarael) for report)
- [Bugfix] for image/video uploader (thx to [@alexrepetskyi](https://github.com/alexrepetskyi) for report)
- [Bugfix] for like/unlike comment (thx to [@aspmaker](https://github.com/aspmaker) for report)
- [Bugfix] for GetMediaCommentsAsync (thx to [@aspmaker](https://github.com/aspmaker) for report)
- [Bugfix] for GetMediaRepliesCommentsAsync (thx to [@aspmaker](https://github.com/aspmaker) for report)
- [Add] Some new property to InstaComment
- [Add] LeaveGroupThreadAsync to MessagingProcessor
- [Add] 1 new device to AndroidDevices

v1.1.0.5
- [Add] Progress changed action to every uploading functions(media, story, direct)
- [Bugfix] for random android version (thx to [@Aspmaker](https://github.com/aspmaker) )

v1.1.0.2
- [Add] ShareMediaToThreadAsync to MessagingProcessor
- [Add] GetFullUserInfoAsync to UserProcessor
- [Cleanup] some classes

v1.1.0.1
- [Change] SendDirectMessageAsync to SendDirectTextAsync
- [Fix] SendDirectTextAsync issue
- [Add] DeleteMultipleCommentsAsync to CommentProcessor
- [Add] Like/Unlike comment to CommentProcessor
- [Update] GetMediaCommentsAsync in CommentProcessor
- [Add] Pagination support to GetMediaRepliesCommentsAsync
- [Wiki Update] for [Direct messaging page](https://github.com/ramtinak/InstagramApiSharp/wiki/Direct-messaging) 

1.1.0.0
- [Add] UploadVideoAsync to TVProcessor
- [Change] User agent to v61.0.0.19.86 for supporting new apis
- [Add] Support FelixShare (igtv shared video) in direct threads
- [Add] Some new properties to direct threads (new api)
- [Add] Some new properties to InstaUserInfo
- [Update] InstaCurrentUser.Gender to InstaGenderType
- [Add] Some new properties to InstaMedia
- [Add] Some new properties to InstaStory
- [Update] InstaTagFeed class
- [Bugfix] for GetMediaRepliesCommentsAsync in CommentProcessor

v1.0.6.0
- [Add] Instagram TV support in IInstaApi.TVProcessor
- [Update] Add Timeout and NeedsChallenge to ResultInfo (thx to [@Lorymi](https://github.com/Lorymi) )
- [Add] like direct message in thread

v1.0.5.6
- [Update] UploadPhotoAsync to newer api
- [Add] Set location while uploading photo/video/album in MediaProcessor
- [Move] SetDevice to IInstaApi

v1.0.5.5
- [Bugfix] for random device (user agent). now supports 20 device
- [Add] Android version to device (randomly from android v4.0 to v9.0)
- [Add] GetCurrentDevice to InstaApi
- [Add] Biography with entities property to InstaUserInfo
- [Add] Search users by location to LocationProcessor
- [Bugfix] For some functions in LiveProcessor
- [Add] GetJoinRequestsAsync to LiveProcessor
- [Add] Send disappering photo to direct thread

v1.0.5.4
- [Add] Resend two factor login code by username, email and phone (thx to [@Lorymi](https://github.com/Lorymi) )

v1.0.5.3
- [Update] GetRequestForEditProfileAsync in AccountProcessor
- [Update] EditProfileAsync parameters, please check updated [samples/Examples/Samples/Account.cs](https://github.com/ramtinak/InstagramApiSharp/blob/master/samples/Examples/Samples/Account.cs#L71)
- [Add] Set biography (support hashtags and user mention) in AccountProcessor
- [Add] Send disappering video to direct thread
- [Cleanup] some classes and functions

v1.0.5.2
- [Add] More properties for InstaStoryLocation (Positioning properties)

v1.0.5.1
- [Add] StoryCTA Added. This used for stories with links in see more.

v1.0.5.0
- [Add] link support for direct threads
- [Add] Send link as direct message
- [Add] location support for direct threads
- [Add] Send location as direct message
- [Bugfix] for SendDirectProfileAsync

v1.0.4.9
- [Bugfix] for highlight

v1.0.4.8
- [Add] Highlight support (create, delete, get) to StoryProcessor

v1.0.4.7
- [Add] Placeholder support for direct threads
- [Add] some other info to InstaUserInfo [thx to [@GormYa](https://github.com/GormYa)]
- [Move] InstagramApiSharp to src folder
- [Move] examples projects to samples folder

v1.0.4.6
- [Add] ActionLog support for direct threads
- [Add] Profile support for direct threads
- [Add] Send profile as direct message 
- [Add] UpdateDirectThreadAsync to Messaging
- [Add] mute/unmute thread to Messaging
- [Add] DeclineDirectPendingRequestsAsync to Messaging
- [Bugfix] for GetDirectInboxThreadAsync
- [Bugfix] for ApproveDirectPendingRequestAsync
- [Bugfix] for DeclineAllDirectPendingRequestsAsync
- [Bugfix] for DicoverProccesor.GetSuggestedSearchesAsync

v1.0.4.5
- Support raven media in direct messages
- Support share media in direct messages

v1.0.4.4
- Send video to story (self story, direct story and both) added
- Seen story added
- Send direct photo/video added

v1.0.4.3
- Added RegenerateTwoFactorBackupCodesAsync to AccountProcessor

v1.0.4.2
- public GetRequestForEditProfileAsync method

v1.0.4.1
- GetRecentActivityFeedAsync added to UserProcessor

v1.0.4.0
- Build UWP(NET CORE) library

v1.0.3.5
- Support NET Core for uploading video/image as bytes [Example project](https://github.com/ramtinak/InstagramApiSharp/tree/master/UwpExample)
- UploadPhotosAlbumAsync removed from MediaProcessor

v1.0.3.4
- Fix challenge require (if two factor is enable)

v1.0.3.3
- Set custom device (user-agent) [Wiki example](https://github.com/ramtinak/InstagramApiSharp/wiki/Set-custom-device(user-agent))

v1.0.3.2
- Bugfix for random device (in user-agent)
- Bugfix for DeclineAllDirectPendingRequests

v1.0.3.1
- Upload album (videos and photos together) added. [Wiki example](https://github.com/ramtinak/InstagramApiSharp/wiki/Upload-album)
- SendNewDirectMessage added
- All deprecated functions removed

v1.0.3.0
- Register new account via phone number! [Wiki example](https://github.com/ramtinak/InstagramApiSharp/wiki/Create-new-account)
- SendNewDirectMessage (for users that you didn't send message before).
- ShareUser added to MessagingProcessor.
- Some clean up.
- Obsolete function will remove in next version.

v1.0.2.9
- Deprecate most of functions! Please check new functions because old ones will removed in v1.0.3.
- Approve direct pending inbox thread
- Decline all direct pending inbox threads
- Get direct pending inbox threads

v1.0.2.8
- Bugfix for ResetChallengeRequireVerifyMethodAsync
- Bugfix for VerifyCodeForChallengeRequireAsync

v1.0.2.7
- Bugfix for Challenge require

v1.0.2.6
- Change challenge require function(now it's works perfectly).
- IsCommentsDisabled added to InstaMedia class.

v1.0.2.5
- Bugfix for facebook login(now you can do anything after you logged in with facebook)

v1.0.2.4
- Enable/disable media comments

v1.0.2.3
- Facebook login added
- Fix GetPendingFriendRequests response issue

v1.0.2.2
- Share story added.
- Access to StoryProcessor added.

v1.0.2.1
- GetStateDataAsString and LoadStateDataFromString added.

v1.0.2
- Inline comments support(send and get)

v1.0.1
- Fix Challenge required api. Now you can verify your email or phone number with challenge required functions.
