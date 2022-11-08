<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Leaderboards

  Leaderboards can be a fun way to drive competition among your players, both for your most hardcore fans (who will be fighting for the top spot in a public leaderboard) and for your more casual players (who will be interested in comparing their progress to their friends&#39;).

## Functions

  The following functions are provided for working with leaderboards:

* [GooglePlayServices_Leaderboard_LoadPlayerCenteredScores](#GooglePlayServices_Leaderboard_LoadPlayerCenteredScores)
* [GooglePlayServices_Leaderboard_LoadTopScores](#GooglePlayServices_Leaderboard_LoadTopScores)
* [GooglePlayServices_Leaderboard_Show](#GooglePlayServices_Leaderboard_Show)
* [GooglePlayServices_Leaderboard_ShowAll](#GooglePlayServices_Leaderboard_ShowAll)
* [GooglePlayServices_Leaderboard_SubmitScore](#GooglePlayServices_Leaderboard_SubmitScore)

## Constants

  The following constants are provided to be used as input arguments or output values:

* [LeaderboardCollection](#LeaderboardCollection)
* [LeaderboardTimeSpan](#LeaderboardTimeSpan)

## Structures

  The following structurs are used as output values from the function calls to the GooglePlayServices API:

* [LeaderboardEntryJSON](#LeaderboardEntryJSON)
* [LearderboardReportJSON](#LearderboardReportJSON)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_Leaderboard_LoadPlayerCenteredScores

  Asynchronously load the player-centered page of scores for a given leaderboard. If the player does not have a score on this leaderboard, this call will return the first page instead.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_Leaderboard_LoadPlayerCenteredScores(leaderboardId, span, collection, maxResults, forceReload)
```

|Argument|Type|Description|
|----|----|----|
|leaderboardId|string|The unique identifier of the leaderboard|
|span|[LeaderboardTimeSpan](#LeaderboardTimeSpan)|The [LeaderboardTimeSpan](#LeaderboardTimeSpan) to retrieve data for|
|collection|[LeaderboardCollection](#LeaderboardCollection)|The [LeaderboardCollection](#LeaderboardCollection) to retrieve scores for|
|maxResults|real|The maximum number of scores to fetch per page. Must be between 1 and 25.|
|forceReload|bool|If true, this call will clear any locally cached data and attempt to fetch the latest data from the server. This would commonly be used for something like a user-initiated refresh. Normally, this should be set to false to gain advantages of data caching.|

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
|type|string|The string `"GooglePlayServices_Leaderboard_LoadPlayerCenteredScores"`|
|data|string|A json formatted string of an array of [LeaderboardEntryJSON](#LeaderboardEntryJSON). This string can be parsed into an array with  the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).|

<br>

**Example:**

```gml
GooglePlayServices_Leaderboard_LoadPlayerCenteredScores(Leaderboard1, Leaderboard_TIME_SPAN_ALL_TIME, Leaderboard_COLLECTION_PUBLIC, 5, true)
```
  The code sample above will start a query for player centered leaderboard entries. The results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml

if(async_load[?"type"] == "GooglePlayServices_Leaderboard_LoadPlayerCenteredScores")
{
    var array = json_parse(async_load[?"data"])
    for(var a = 0 ; a < array_length(array) ; a ++)
    {
        var struct = array[a]
        var ins = instance_create_depth(800,200+a*75,00,Obj_GooglePlayServices_Leaderboard_Entry)
        ins.displayRank = struct.displayRank;
        ins.displayScore = struct.displayScore;
        ins.rank = struct.rank;
        ins.rawScore = struct.rawScore;
        ins.scoreHolder = struct.scoreHolder;
        ins.scoreHolderDisplayName = struct.scoreHolderDisplayName;
        ins.scoreHolderHiResImageUri = struct.scoreHolderHiResImageUri;
        ins.scoreHolderIconImageUri = struct.scoreHolderIconImageUri;

        // This is an options parameter and is only present if a scoreTag was provided.
        ins.scoreTag = struct[$ "scoreTag"];

        ins.timestampMillis = struct.timestampMillis;
    }
}
```
  The code above shows a way of reading the returned data using the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm). This sample is taken from the demo project check the project for more context.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_Leaderboard_LoadTopScores

  Asynchronously load the top page of scores for a given leaderboard.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_Leaderboard_LoadTopScores(leaderboardId,span,
collection, maxResults, forceReload)
```

|Argument|Type|Description|
|----|----|----|
|leaderboardId|string|The unique identifier of the leaderboard|
|span|[LeaderboardTimeSpan](#LeaderboardTimeSpan)|The [LeaderboardTimeSpan](#LeaderboardTimeSpan) to retrieve data for|
|collection|[LeaderboardCollection](#LeaderboardCollection)|The [LeaderboardCollection](#LeaderboardCollection) to retrieve scores for|
|maxResults|real|The maximum number of scores to fetch per page. Must be between 1 and 25.|
|forceReload|bool|If true, this call will clear any locally cached data and attempt to fetch the latest data from the server. This would commonly be used for something like a user-initiated refresh. Normally, this should be set to false to gain advantages of data caching.|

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
|type|string|The string `"GooglePlayServices_Leaderboard_LoadTopScores"`|
|data|string|A json formatted string of an array of [LeaderboardEntryJSON](#LeaderboardEntryJSON). This string can be parsed into an array with  the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).|

<br>

**Example:**

```gml
GooglePlayServices_Leaderboard_LoadTopScores(Leaderboard1, Leaderboard_TIME_SPAN_ALL_TIME, Leaderboard_COLLECTION_PUBLIC, 5, true)
```
  The code sample above will start a query for top scores leaderboard entries. The results can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml

if(async_load[?"type"] == "GooglePlayServices_Leaderboard_LoadTopScores")
{
    var array = json_parse(async_load[?"data"])
    for(var a = 0 ; a < array_length(array) ; a ++)
    {
        var struct = array[a]
        var ins = instance_create_depth(800,200+a*75,00,Obj_GooglePlayServices_Leaderboard_Entry)
        ins.displayRank = struct.displayRank;
        ins.displayScore = struct.displayScore;
        ins.rank = struct.rank;
        ins.rawScore = struct.rawScore;
        ins.scoreHolder = struct.scoreHolder;
        ins.scoreHolderDisplayName = struct.scoreHolderDisplayName;
        ins.scoreHolderHiResImageUri = struct.scoreHolderHiResImageUri;
        ins.scoreHolderIconImageUri = struct.scoreHolderIconImageUri;

        // This is an options parameter and is only present if a scoreTag was provided.
        ins.scoreTag = struct[$ "scoreTag"];

        ins.timestampMillis = struct.timestampMillis;
    }
}
```
  The code above shows a way of reading the returned data using the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm). This sample is taken from the demo project check the project for more context.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_Leaderboard_Show

  This function will call the Google Play Services overlay for a specific leaderboard.

<br>

**Syntax:**

```gml
GooglePlayServices_Leaderboard_Show(leaderId);
```

|Argument|Type|Description|
|----|----|----|
|leaderboardId|string|The unique identifier of the leaderboard|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
GooglePlayServices_Leaderboard_Show(leaderboardId);
```
  The code above will trigger the leaderboard overlay of the given leaderboard.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_Leaderboard_ShowAll

  This function will call the general Google Play Services leaderboards overlay. Here the user will have access to all the existing leaderboards of the current application.

<br>

**Syntax:**

```gml
GooglePlayServices_Leaderboard_ShowAll()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
GooglePlayServices_Leaderboard_ShowAll()
```
  The code above will trigger the leaderboard overlay of all the available leaderboards for this game.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_Leaderboard_SubmitScore

  This function requests the Google Play Services API to submit a score to the given leaderboard.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_Leaderboard_SubmitScore(leaderId, score, scoreTag)
```

|Argument|Type|Description|
|----|----|----|
|leaderboardId|string|The unique identifier of the leaderboard.|
|score|real|The value to be submitted to the leaderboard (remember that only the<br> highest score value is displayed in the leaderboard).|
|scoreTag|string|A tag that will be added to the value being submitted to the leaderboard.<br> (note that this value is required, if you don't want to set a tag use an empty string).|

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
|type|string|The string `"GooglePlayServices_Leaderboard_SubmitScore"`|
|success|boolean|Whether or not the function request succeeded|
|leaderboardId|string|The unique name of the leaderboard|
|score|real|The submitted score|
|scoreTag|string|The tag for the current submission|
|report|string|A json formatted string of [LearderboardReportJSON](#LearderboardReportJSON). This string can be parsed into a struct with the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).|

<br>

**Example:**

```gml
GooglePlayServices_Leaderboard_SubmitScore(leaderId, 100, "archer");
```
  The code sample above will submit a new score to the leaderboard with a specific tag (`&quot;archer&quot;`). The result can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event as follows:

```gml
if(async_load[?"type"] == "GooglePlayServices_Leaderboard_SubmitScore")
if(async_load[?"success")
{    
    //Done, let's continue
}
```
  The code above checks if the **task** was successful. This sample is taken from the demo project check the project for more context.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# LeaderboardCollection

  These constants specify the collection of a leaderboard querie and are used with the following functions:

* [GooglePlayServices_Leaderboard_LoadPlayerCenteredScores](#GooglePlayServices_Leaderboard_LoadPlayerCenteredScores)
* [GooglePlayServices_Leaderboard_LoadTopScores](#New_Topic5)

|LeaderboardCollection Constant|Description|
|----|----|
|`Leaderboard_COLLECTION_SOCIAL`|These leaderboards contain the scores of players in the viewing player's friends list.|
|`Leaderboard_COLLECTION_PUBLIC`|Public leaderboards contain the scores of players who are sharing their gameplay activity publicly.|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# LeaderboardTimeSpan

  These constants specify the time span of a leaderboard querie and are used with the following functions:

* [GooglePlayServices_Leaderboard_LoadPlayerCenteredScores](#GooglePlayServices_Leaderboard_LoadPlayerCenteredScores)
* [GooglePlayServices_Leaderboard_LoadTopScores](#New_Topic5)

|LeaderboardTimeSpan Constant|Description|
|----|----|
|`Leaderboard_TIME_SPAN_DAILY`|Refers to the scores of the day. Scores are reset every day. The reset occurs at 11:59PM PST. |
|`Leaderboard_TIME_SPAN_WEEKLY`|Refers to the scores of the week. Scores are reset once per week. The reset occurs at 11:59PM PST on Sunday.|
|`Leaderboard_TIME_SPAN_ALL_TIME`|Refers to all the scores. Scores are never reset.|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# LeaderboardEntryJSON

  The **LeaderboardEntryJSON** is a json formatted string returned as the data in the following functions&#39; [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback response:

* [GooglePlayServices_Leaderboard_LoadPlayerCenteredScores](#GooglePlayServices_Leaderboard_LoadPlayerCenteredScores)
* [GooglePlayServices_Leaderboard_LoadTopScores](#New_Topic5)

  This string can be decoded into a struct using the [json_parse](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) and will provide the following members.

|Key|Type|Description|
|----|----|----|
|displayRank|string|A formatted string to display for this rank. This handles appropriate localization and formatting.|
|displayScore|string|A formatted string to display for this score. The details of the formatting are specified by the developer in their dev console.|
|rank|real|The rank returned from the server for this score. Note that this may not be exact and that multiple scores can have identical ranks. Lower ranks indicate a better score, with rank 1 being the best score on the board.|
|rawScore|real|The raw score value.|
|scoreHolder|[PlayerJSON](Player#PlayerJSON)|A struct of [PlayerJSON](Player#PlayerJSON) (doesn't require to be parsed).|
|scoreHolderDisplayName|string|The display name of the player that scored this particular score.|
|scoreHolderHiResImageUri|string|The URI of the hi-res image to display for the player who scored this score (you can later convert the uri to a local path using the [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)).|
|scoreHolderIconImageUri|string|The URI of the icon image to display for the player who scored this score (you can later convert the uri to a local path using the [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)).|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# LearderboardReportJSON

  The ****  **LearderboardReportJSON** is a json formatted string returned as the data in the following function [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback response:

* [GooglePlayServices_Leaderboard_SubmitScore](#GooglePlayServices_Leaderboard_SubmitScore)

  This string can be decoded into a struct using the [json_parse](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) and will provide the following members.

|Key|Type|Description|
|----|----|----|
|allTime|struct|The all time result report (see table below).|
|weekly|struct|The weekly result report (see table below).|
|daily|struct|The daily result report (see table below).|

|Key|Type|Description|
|----|----|----|
|isNewBest|bool|Whether or not this score is a new best.|
|score|real|The score submitted to the server.|
|scoreTag|string|The tag used the submittion of the achievement.|


<br><br>

---