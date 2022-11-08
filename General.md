<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# General

  Play Games Services sign-in provides you with a player&#39;s gaming identity, which is a platform-level, gaming-specific identity for Android players. This identity helps build a relationship between your game and the player. Players are more willing to use this identity to sign in than with alternate centralized systems.

## Functions

  The following functions are provided for general tasks:

* [GooglePlayServices_IsAuthenticated](#GooglePlayServices_isAuthenticated)
* [GooglePlayServices_IsAvailable](#GooglePlayServices_IsAvailable)
* [GooglePlayServices_RequestServerSideAccess](#GooglePlayServices_RequestServerSideAccess)
* [GooglePlayServices_SignIn](#GooglePlayServices_SignIn)

## Structures

  The following structures are provided as response for some GooglePlayServices API calls:

* [GameJSON](#GameJSON)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_IsAuthenticated

  Queries the servers for the current authentication status.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_IsAuthenticated()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"GooglePlayServices_IsAuthenticated"`|
|success|bool|Whether or not the function request succeeded.|
|isAuthenticated|bool|Whether or not player is authenticated|

<br>

**Example:**

```gml
GooglePlayServices_IsAuthenticated()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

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
  The code above matches the response against the correct event **type** and, if the player is not authenticated yet, it calls [GooglePlayServices_SignIn](#GooglePlayServices_SignIn) to initiate the sign in process.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_IsAvailable

  This function returns whether or not the user has GooglePlayServices installed into their devices. This is required for using any of the extension functions.

<br>

**Syntax:**

```gml
GooglePlayServices_IsAvailable()
```

<br>

**Returns:**

```gml
bool
```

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

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_RequestServerSideAccess

  Requests server-side access to Play Games Services for the currently signed-in player, this is necessary for 3rd party apps that need GooglePlayServices authentication.
  
When requested, an authorization code is returned that can be used by your server to exchange for an access token (and conditionally a refresh token when `forceRefreshToken` is `true`). The access token may then be used by your server to access the Play Games Services web APIs. This is commonly used to complete a sign-in flow by verifying the Play Games Services player ID.
  
If `forceRefreshToken` is `true`, when exchanging the authorization code, a refresh token will be returned in addition to the access token. The refresh token allows your server to request additional access tokens, allowing your server to continue accesses Play Games Services while the user is not actively playing your game. Refresh tokens are only generated for players that have auto sign-in setting enabled.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_RequestServerSideAccess(serverClientId, forceRefreshToken)
```

|Argument|Type|Description|
|----|----|----|
|serverClientId|string|The client ID of the server that will perform the authorization code flow exchange.|
|forceRefreshToken|bool|If `true`, when the returned authorization code is exchanged, a refresh token will be included in addition to an access token.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"GooglePlayServices_RequestServerSideAccess"`|
|success|bool|Whether or not the function request succeeded.|
|authCode|string|The authorization code|

<br>

**Example:**

```gml
GooglePlayServices_RequestServerSideAccess()
```
  The code sample above requests for an authorization code that will allow server side access, the code can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GooglePlayServices_RequestServerSideAccess")
{
    if(!async_load[?"success"])
       exit

    var authorizationCode = async_load[?"authCode"];
    // Use the code to request a accessToken (with optional refreshToken)

}

```
  The code above matches the response against the correct event **type** and in case of success caches the authorization code that can be later used on 3rd party libraries.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_SignIn

  Manually requests that your game sign in with Play Games Services.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

> **:information_source: NOTE**
>
> A sign-in attempt will be made automatically when your game starts. Games will only need to manually request to sign in if the automatic sign-in attempt failed.

<br>

**Syntax:**

```gml
GooglePlayServices_SignIn()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"GooglePlayServices_SignIn"`|
|success|bool|Whether or not the function request succeeded.|
|isAuthenticated|bool|Whether or not player is authenticated|

<br>

**Example:**

```gml
GooglePlayServices_SignIn()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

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
  The code above matches the response against the correct event **type** and logs the success of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GameJSON

  The **PlayerJSON** is a json formatted string that is presented **already parsed into a struct** inside the following [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback response structs:

* [SnapshotMetadataJSON](SavedGames#SnapshotMetadataJSON)

|Key|Type|Description|
|----|----|----|
|areSnapshotsEnabled|bool|Whether or not this game supports snapshots|
|achievementTotalCount|real|The number of achievements registered for this game|
|applicationId|string|The application ID for this game|
|description|string|The description of this game|
|developerName|string|The name of the developer of this game|
|displayName|string|The display name for this game|
|featuredImageUri|string|An image URI that can be used to load the game's featured (banner) image from Google Play (see [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)). Not present if the game has no featured image. :eight_pointed_black_star: OPTIONAL|
|hiResImageUri|string|An image URI that can be used to load the game's hi-res image (see [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)). Not present if the game has no high-res image. :eight_pointed_black_star: OPTIONAL|
|iconImageUri|string|An image URI that can be used to load the game's icon (see [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)). Not present if the game has no icon image. :eight_pointed_black_star: OPTIONAL|
|leaderboardCount|real|The number of leaderboards registered for this game|
|primaryCategory|string|The primary category of the game|
|secondaryCategory|string|The secondary category of the game|
|themeColor|string|The theme color for this game|
|gamepadSupport|bool|Whether or not this game is marked as supporting gamepads|


<br><br>

---