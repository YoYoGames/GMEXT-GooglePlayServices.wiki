<a id="top"></a>

# **Player**

Being able to access player information allows for a much better gaming experience. The game can be tailored to the gamer in new and creative ways. This functions will allow you to gain that kind of costumization.

## Functions

The following functions are provided for working with player data:

* [GooglePlayServices_Player_Current](player#googleplayservices_player_current)
* [GooglePlayServices_Player_CurrentID](player#googleplayservices_player_currentid)
* [GooglePlayServices_PlayerStats_LoadPlayerStats](player#googleplayservices_playerstats_loadplayerstats)

## Structs

The following structures are used by the API to expose data to the developer:

* [PlayerJSON](player#playerjson)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_Player_Current

This function queries the Google Play server for information on the current signed-in player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```
> GooglePlayServices_Player_Current()
> ```

<br>

**Returns:**

> [real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_Player_Current"`|
|ind|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the request this callback refers to.|
|success|[boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded|
|player|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The information of the player as a json formatted string of [PlayerJSON](player#playerjson). This string can be parsed into a struct with the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).|

<br>

**Example:**

```gml
GooglePlayServices_Player_Current()
```
The code sample above will trigger a player data fetch and the callback can be caught inside an [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[? "type"] == "GooglePlayServices_Player_Current")
{
    if(!async_load[?"success"])
       exit

    var playerInfo = json_parse(async_load[? "player"]);

    // ### Available members #### (some are optional, check documentation)
    // bannerImageLandscapeUri
    // bannerImagePortraitUri
    // displayName
    // hiResImageUri
    // iconImageUri
    // currentXpTotal
    // lastLevelUpTimestamp
    // currentLevelNumber
    // currentMaxXp
    // currentMinXp
    // nextLevelNumber
    // nextMaxXp
    // nextMinXp
    // playerId
    // retrievedTimestamp
    // title

}
```
The code above matches the response against the correct event type and parses the player data string into a struct ([PlayerJSON](player#playerjson)) using the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm). This sample is taken from the demo project check the project for more context.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_Player_CurrentID

This function queries the Google Play server for information on the current player's unique id.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```
> GooglePlayServices_Player_CurrentID()
> ```

<br>

**Returns:**

> [real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_Player_CurrentID"`|
|ind|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the request this callback refers to.|
|success|[boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded.|
|playerID|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the current player.|

<br>

**Example:**

```gml
GooglePlayServices_Player_CurrentID()
```
The code sample above save the identifier that can be used inside an [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[? "type"] == "GooglePlayServices_Player_CurrentID")
{
    if(!async_load[?"success"])
       exit

    var playerId = async_load[? "playerID"];
}
```
The code above matches the response against the correct event type and cache the playerID into a variable.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_PlayerStats_LoadPlayerStats

This function queries the Google Play server for a lot of statistical values regarding the logged in player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```
> GooglePlayServices_PlayerStats_LoadPlayerStats()
> ```

<br>

**Returns:**

> [real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Triggers:**

> [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_PlayerStats_LoadPlayerStats"`.|
|ind|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the request this callback refers to.|
|success|[boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded.|
|AverageSessionLength|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The average session length of the player in minutes.|
|DaysSinceLastPlayed|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The approximate number of days since the player last played.|
|NumberOfPurchases|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The approximate number of in-app purchases for the player.|
|NumberOfSessions|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The approximate number of sessions of the player.|
|SessionPercentile|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The approximation of sessions percentile for the player.|
|SpendPercentile|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The approximate spend percentile of the player.|

<br>

**Example:**

```gml
GooglePlayServices_PlayerStats_LoadPlayerStats()
```
The code sample above save the identifier that can be used inside an [Social Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[? "type"] == "GooglePlayServices_PlayerStats_LoadPlayerStats")
{
    if(!async_load[?"success"])
       exit

    // Do something with the data
}
```
The code above matches the response against the correct event type and bails out if the task was not successful.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayerJSON

Represents a player and its associated metadata.

This struct is referenced by the following structs:

* [LeaderboardEntryJSON](leaderboards#leaderboardentryjson)
* [SnapshotMetadataJSON](savedgames#snapshotmetadatajson)

<br>

|Member|Type|Description|
|----|----|----|
|bannerImageLandscapeUri|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URI for loading this player's landscape banner image (see GooglePlayServices_UriToPath). Not present if the player has no landscape banner image image.|
|bannerImagePortraitUri|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URI for loading this player's portrait banner image (see GooglePlayServices_UriToPath). Not present if the player has no portrait banner image.|
|displayName|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The display name for this player.|
|hiResImageUri|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URI for loading this player's hi-res profile image (see GooglePlayServices_UriToPath). Not present if the player has no high-resolution image.|
|iconImageUri|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URI for loading this player's icon-size profile image (see GooglePlayServices_UriToPath). Not present if the player has no icon image.|
|currentXpTotal|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The player's current XP value.|
|lastLevelUpTimestamp|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The timestamp of the player's last level-up.|
|currentLevelNumber|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The number for the current level.|
|currentMaxXp|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum XP value represented by the current level, exclusive.|
|currentMinXp|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The minimum XP value needed to attain the current level, inclusive.|
|nextLevelNumber|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The number for the next level. Not present if the player is already at the maximum level.|
|nextMaxXp|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum XP value represented by the next level, exclusive. Not present if the player is already at the maximum level.|
|nextMinXp|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The minimum XP value needed to attain the next level, inclusive. Not present if the player is already at the maximum level.|
|playerId|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of this player.|
|retrievedTimestamp|[real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The timestamp at which this player record was last updated locally.|
|title|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The title of the player.|
|hasHiResImage|[boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Indicates whether this player has a hi-res profile image to display.|
|hasIconImage|[boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Indicates whether this player has an icon-size profile image to display.|

<br>