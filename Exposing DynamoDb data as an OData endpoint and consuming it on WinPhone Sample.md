[MobileNotes.Web](https://github.com/scale-tone/linq2dynamodb/tree/master/Samples/MobileNotes/MobileNotes.Web) is an ASP.Net Web Application, that demonstrates the following:

* How to define a (cached) [OData-enabled Linq2DynamoDb.DataContext](https://github.com/scale-tone/linq2dynamodb/blob/master/Samples/MobileNotes/MobileNotes.Web/Model/NotesDataContext.cs).
* How to expose it as an [OData endpoint](https://github.com/scale-tone/linq2dynamodb/blob/master/Samples/MobileNotes/MobileNotes.Web/Services/NotesDataService.svc.cs).
* How to restrict accesss to that OData endpoint only to users authenticated with Microsoft Account.
* How to disallow a user to see other user's DynamoDb entities.

The user's [OAuth 2.0 authentication token](http://msdn.microsoft.com/en-us/library/live/hh826544.aspx#token_data) should be passed to the data service via the [HTTP Authorization header](http://en.wikipedia.org/wiki/Basic_access_authentication). Then, on each request the token is parsed and validated using the [JsonWebToken utility](https://github.com/liveservices/LiveSDK/tree/master/Samples/Asp.net/AuthenticationTokenSample) from LiveSDK samples. Then the UserId is taken from the token's claims and is used as a hash key in the DynamoDb MobileNotes table. So, this is how we get [a-kind-of-Azure Mobile Services](http://www.windowsazure.com/en-us/documentation/articles/mobile-services-dotnet-backend-windows-phone-get-started-users/) in AWS :)

Note, that user data and queries are cached. This might be particularly important for a mobile application, because it's usually difficult to predict the load (number of requests per second) from mobile devices. And without caching, because of DynamoDb's throttling, just a small mistake in setting table capacities can make your service unavailable for a long time.

[MobileNotes.WinPhoneApp](http://linq2dynamodb.codeplex.com/SourceControl/latest#Samples/MobileNotes.WinPhoneApp/) is Windows Phone 8 Application, that demonstrates the following:

* How to consume an [OData endpoint](https://github.com/scale-tone/linq2dynamodb/blob/master/Samples/MobileNotes/MobileNotes.Web/Services/NotesDataService.svc.cs) in a WinPhone app using the [OData client for Windows Phone](http://msdn.microsoft.com/en-us/library/windowsphone/develop/gg521146(v=vs.105).aspx).
* How to authenticate a user in Microsoft Account using the [Live Connect API's SugnInButton control](http://msdn.microsoft.com/en-us/library/live/hh826543.aspx#csharp).
* How to pass user's authentication token to the [OData endpoint](https://github.com/scale-tone/linq2dynamodb/blob/master/Samples/MobileNotes/MobileNotes.Web/Services/NotesDataService.svc.cs).

After the user enters her Microsoft Account credentials, she is able to view, add and remove her notes. Checking/unchecking the "Show Notes for the last day only" checkbox demonstrates LINQ query generation on the client (which is then passed to the service and then translated to DynamoDb Query operation).

Don't forget to put your own application credentials [here](https://github.com/scale-tone/linq2dynamodb/blob/master/Samples/MobileNotes/MobileNotes.Web/AuthConstants.json)! You would need to register your app on https://account.live.com/developers/applications to obtain them.