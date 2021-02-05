Here is the example of using HearthstoneSdk:

```csharp
Hearthstone sdk = new Hearthstone();

const string clientId = "PUT_YOUR_CLIENT_ID_HERE";
const string clientSecret = "PUT_YOUR_CLIENT_SECRET_HERE";

var accessToken = await sdk.GetAccessToken(Region.eu, clientId, clientSecret);

var cards = await sdk.GetCards(Region.eu, Locale.ru_RU, accessToken);
```

First you need to create an instance of Hearthstone class which is the main SDK class. Then you should provide your secret id and client secret received from Blizzard.

Then you get access token and from this moment you have access to all information about cards, decks, etc. 