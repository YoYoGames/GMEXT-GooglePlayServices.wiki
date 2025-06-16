<a id="top"></a>

# **General**

Play Games Services sign-in provides you with a player's gaming identity, which is a platform-level, gaming-specific identity for Android players. This identity helps build a relationship between your game and the player. Players are more willing to use this identity to sign in than with alternate centralized systems.

## Functions

The following functions are provided for general tasks:

* [GooglePlayServices_IsAuthenticated](general#googleplayservices_isauthenticated)
* [GooglePlayServices_IsAvailable](general#googleplayservices_isavailable)
* [GooglePlayServices_RequestServerSideAccess](general#googleplayservices_requestserversideaccess)
* [GooglePlayServices_SignIn](general#googleplayservices_signin)

## Structs

The following structures are provided as response for some GooglePlayServices API calls:

* [GameJSON](general#gamejson)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_IsAuthenticated

Queries the servers for the current authentication status.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayServices_IsAuthenticated()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_IsAuthenticated"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded|
|isAuthenticated|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not player is authenticated|

<br>

**Example:**

```gml
GooglePlayServices_IsAuthenticated()
```
The code sample above save the identifier that can be used inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[? "type"] == "GooglePlayServices_IsAuthenticated")
{
    if(!async_load[?"success"])
     exit

    if(async_load[?"isAuthenticated"]);
    {
        show_debug_message("GoolePlayServices Player Authenticated")
    }
    else
    {
        GooglePlayServices_SignIn()
    }
}
```
The code above matches the response against the correct event type and, if the player is not authenticated yet, it calls [GooglePlayServices_SignIn](general#googleplayservices_signin) to initiate the sign in process.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_IsAvailable

This function returns whether or not the user has GooglePlayServices installed into their devices. This is required for using any of the extension functions.

<br>

**Syntax:**

> ```gml
> GooglePlayServices_IsAvailable()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if(GooglePlayServices_IsAvailable())
{
    show_debug_message("GooglePlayServices Available")
    //Do something
}
```
The code sample above will check if the GooglePlayServices are installed into the device after a positive result from this call you can call any of the function from the extension.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_RequestServerSideAccess

Requests server-side access to Play Games Services for the currently signed-in player, this is necessary for 3rd party apps that need GooglePlayServices authentication.

When requested, an authorization code is returned that can be used by your server to exchange for an access token (and conditionally a refresh token when `forceRefreshToken` is `true`). The access token may then be used by your server to access the Play Games Services web APIs. This is commonly used to complete a sign-in flow by verifying the Play Games Services player ID.

If `forceRefreshToken` is `true`, when exchanging the authorization code, a refresh token will be returned in addition to the access token. The refresh token allows your server to request additional access tokens, allowing your server to continue accesses Play Games Services while the user is not actively playing your game. Refresh tokens are only generated for players that have auto sign-in setting enabled.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayServices_RequestServerSideAccess(serverClientId, forceRefreshToken)
> ```

|Argument|Type|Description|
|----|----|----|
|serverClientId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The client ID of the server that will perform the authorization code flow exchange.|
|forceRefreshToken|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, when the returned authorization code is exchanged, a refresh token will be included in addition to an access token.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_RequestServerSideAccess"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded.|
|authCode|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The authorization code|

<br>

**Example:**

```gml
GooglePlayServices_RequestServerSideAccess()
```
The code sample above requests for an authorization code that will allow server side access, the code can be caught inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[? "type"] == "GooglePlayServices_RequestServerSideAccess")
{
    if(!async_load[?"success"])
       exit

    var authorizationCode = async_load[?"authCode"];
    // Use the code to request a accessToken (with optional refreshToken)

}
```
The code above matches the response against the correct event type and in case of success caches the authorization code that can be later used on 3rd party libraries.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_SignIn

Manually requests that your game sign in with Play Games Services.

> [!NOTE]
>
>  A sign-in attempt will be made automatically when your game starts. Games will only need to manually request to sign in if the automatic sign-in attempt failed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayServices_SignIn()
> ```

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_SignIn"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded|
|isAuthenticated|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not player is authenticated|

<br>

**Example:**

```gml
GooglePlayServices_SignIn()
```
The code sample above save the identifier that can be used inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[? "type"] == "GooglePlayServices_SignIn")
{
    if(!async_load[?"success"])
       exit

    if(async_load[?"isAuthenticated"]);
    {
        show_debug_message("GoolePlayServices Player Authenticated")
    }
    else
    {
        show_debug_message("Lets continue without GooglePlayGameServices")
    }
}
```
The code above matches the response against the correct event type and logs the success of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJSON

This is the GameJSON is a json formatted string representing a game and its associated metadata.

This struct is referenced by the following structs:

* [SnapshotMetadataJSON](savedgames#snapshotmetadatajson)

<br>

|Member|Type|Description|
|----|----|----|
|areSnapshotsEnabled|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not this game supports snapshots.|
|achievementTotalCount|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of achievements registered for this game.|
|applicationId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The application ID for this game.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description of this game.|
|developerName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the developer of this game.|
|displayName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name for this game.|
|featuredImageUri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An image URI that can be used to load the game's featured (banner) image from Google Play (see [GooglePlayServices_UriToPath](utilities#googleplayservices_uritopath)). Not present if the game has no featured image.|
|hiResImageUri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An image URI that can be used to load the game's hi-res image (see [GooglePlayServices_UriToPath](utilities#googleplayservices_uritopath)). Not present if the game has no high-res image.|
|iconImageUri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An image URI that can be used to load the game's icon (see [GooglePlayServices_UriToPath](utilities#googleplayservices_uritopath)). Not present if the game has no icon image.|
|leaderboardCount|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of leaderboards registered for this game.|
|primaryCategory|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The primary category of the game.|
|secondaryCategory|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The secondary category of the game.|
|themeColor|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The theme color for this game.|
|gamepadSupport|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not this game is marked as supporting gamepads.|

<br>