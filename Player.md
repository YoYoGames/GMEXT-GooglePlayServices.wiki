<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Player

  Being able to access player information allows for a much better gaming experience. The game can be tailored to the gamer in new and creative ways. This functions will allow you to gain that kind of costumization.

## Functions

  The following functions are provided for working with player data:

* [GooglePlayServices_Player_Current](#GooglePlayServices_Player_Current)
* [GooglePlayServices_Player_CurrentID](#GooglePlayServices_Player_CurrentID)
* [GooglePlayServices_PlayerStats_LoadPlayerStats](#GooglePlayServices_PlayerStats_LoadPlayerStats)

## Structures

  The following structures are used by the API to expose data to the developer:

* [PlayerJSON](#PlayerJSON)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_Player_Current

  This function queries the Google Play server for information on the current signed-in player.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_Player_Current()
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
|type|string|The string `"GooglePlayServices_Player_Current"`|
|success|bool|Whether or not the function request succeeded.|
|player|string|The information of the player as a json formatted string of [PlayerJSON](#PlayerJSON). This string can be parsed into a struct with the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).|

<br>

**Example:**

```gml
GooglePlayServices_Player_Current()
```
  The code sample above will trigger a player data fetch and the callback can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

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
  The code above matches the response against the correct event **type** and parses the player data string into a struct ([PlayerJSON](#PlayerJSON)) using the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm). This sample is taken from the demo project check the project for more context.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_Player_CurrentID

  This function queries the Google Play server for information on the current player&#39;s unique id.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_Player_CurrentID()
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
|type|string|The string `"GooglePlayServices_Player_CurrentID"`|
|success|bool|Whether or not the function request succeeded.|
|playerID|string|The unique identifier of the current player.|

<br>

**Example:**

```gml
GooglePlayServices_Player_CurrentID()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GooglePlayServices_Player_CurrentID")
{
    if(!async_load[?"success"])
       exit

    var playerId = async_load[? "playerID"];
}

```
  The code above matches the response against the correct event **type** and cache the playerID into a variable. 


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_PlayerStats_LoadPlayerStats

  This function queries the Google Play server for a lot of statistical values regarding the logged in player.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_PlayerStats_LoadPlayerStats()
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
|type|string|The string `"GooglePlayServices_PlayerStats_LoadPlayerStats"`|
|success|bool|Whether or not the function request succeeded.|
|AverageSessionLength|real|The average session length of the player in minutes.|
|DaysSinceLastPlayed|real|The approximate number of days since the player last played.|
|NumberOfPurchases|real|The approximate number of in-app purchases for the player.|
|NumberOfSessions|real|The approximate number of sessions of the player.|
|SessionPercentile|real|The approximation of sessions percentile for the player.|
|SpendPercentile|real|The approximate spend percentile of the player.|

<br>

**Example:**

```gml
GooglePlayServices_PlayerStats_LoadPlayerStats()
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GooglePlayServices_PlayerStats_LoadPlayerStats")
{
    if(!async_load[?"success"])
       exit

    // Do something with the data
}

```
  The code above matches the response against the correct event **type** and bails out if the task was not successful.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# PlayerJSON

  The **PlayerJSON** is a json formatted string that is presented **already parsed into a struct** inside the following [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback response structs:

* [LeaderboardEntryJSON](Leaderboards#LeaderboardEntryJSON)
* [SnapshotMetadataJSON](SavedGames#SnapshotMetadataJSON)

|Key|Type|Description|
|----|----|----|
|bannerImageLandscapeUri|string|The URI for loading this player's landscape banner image. (see [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)). Not present if the player has no landscape banner image image. :eight_pointed_black_star: OPTIONAL|
|bannerImagePortraitUri|string|The URI for loading this player's portrait banner image. (see [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)). Not present if the player has portrait banner image. :eight_pointed_black_star: OPTIONAL|
|displayName|string|The display name for this player.|
|hiResImageUri|string|The URI for loading this player's hi-res profile image. (see [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)). Not present if the player has no high-resolution image. :eight_pointed_black_star: OPTIONAL|
|iconImageUri|string|The URI for loading this player's icon-size profile image. (see [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)). Not present if the player has no icon image. :eight_pointed_black_star: OPTIONAL|
|currentXpTotal|real|The player's current XP value.|
|lastLevelUpTimestamp|real|The timestamp of the player's last level-up.|
|currentLevelNumber|real|The number for the current level.|
|currentMaxXp|real|The maximum XP value represented by the current level, exclusive.|
|currentMinXp|real|The minimum XP value needed to attain the current level, inclusive.|
|nextLevelNumber|real|The number for the next level|
|nextMaxXp|real|The maximum XP value represented by the next level, exclusive.|
|nextMinXp|real|The minimum XP value needed to attain the next level, inclusive.|
|playerId|string|The ID of this player.|
|retrievedTimestamp|real|The timestamp at which this player record was last updated locally.|
|title|string|The title of the player.|
|hasHiResImage|bool|Indicates whether this player has a hi-res profile image to display.|
|hasIconImage|bool|Indicates whether this player has an icon-size profile image to display.|


<br><br>

---