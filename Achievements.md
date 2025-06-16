<a id="top"></a>

# **Achievements**

Achievements can be a great way to increase your users' engagement within your game. You can implement achievements in your game to encourage players to experiment with features they might not normally use, or to approach your game with entirely different play styles. Achievements can also be a fun way for players to compare their progress with each other and engage in light-hearted competition.

## Functions

The following functions are provided for working with achievements:

* [GooglePlayServices_Achievements_GetStatus](achievements#googleplayservices_achievements_getstatus)
* [GooglePlayServices_Achievements_Increment](achievements#googleplayservices_achievements_increment)
* [GooglePlayServices_Achievements_Reveal](achievements#googleplayservices_achievements_reveal)
* [GooglePlayServices_Achievements_SetSteps](achievements#googleplayservices_achievements_setsteps)
* [GooglePlayServices_Achievements_Show](achievements#googleplayservices_achievements_show)
* [GooglePlayServices_Achievements_Unlock](achievements#googleplayservices_achievements_unlock)

## Constants

The following constants are provided to be used as input arguments or output values:

* [AchievementState](achievements#achievementstate)
* [AchievementType](achievements#achievementtype)

## Structs

The following structurs are used as output values from the function calls to the GooglePlayServices API:

* [AchievementStatusJSON](achievements#achievementstatusjson)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_Achievements_GetStatus

This function requests the Google Play Services API to query the status of the achievements for the current player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayServices_Achievements_GetStatus(forceReload)
> ```

|Argument|Type|Description|
|----|----|----|
|forceReload|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Should we force reload the achievements status.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_Achievements_GetStatus"`|
|ind|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the request this callback refers to.|
|data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A json formatted string of an array of [AchievementStatusJSON](achievements#achievementstatusjson). This string can be parsed into a struct with the function [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).|

<br>

**Example:**

```gml
GooglePlayServices_Achievements_GetStatus(achievementId);
```
The code sample above will initialize the status querie for all the available achievements. The result can then be caught inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[?"type"] == "GooglePlayServices_Achievements_GetStatus")
{
    var array = json_parse(async_load[?"data"])

    array_sort(array, function(_ach1, _ach2) { return _ach1.name < _ach2.name ? -1 : 1 });
    for(var a = 0 ; a < array_length(array) ; a++)
    {
        var struct = array[a];

        show_debug_message(struct);

        var ins = instance_create_depth(150+a*300,room_height/2-50,0,Obj_GooglePlayServices_Achievement_Entry)
        ins.ID = struct.id
        ins.description = struct.description
        ins.lastUpdatedTimestamp = struct.lastUpdatedTimestamp
        ins.name = struct.name
        ins.revealedImage = struct.revealedImage
        ins.state = struct.state
        ins.typeAchievement = struct.typeAchievement
        ins.unlockedImage = struct.unlockedImage
        ins.xpValue = struct.xpValue

        if(ins.typeAchievement == Achievement_TYPE_INCREMENTAL)
        {
            ins.currentSteps = struct.currentSteps
            ins.formattedCurrentSteps = struct.formattedCurrentSteps
            ins.formattedTotalSteps = struct.formattedTotalSteps
            ins.totalSteps = struct.totalSteps
        }
    }
}
```
The code above shows a way of reading the returned data using the function [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm). This sample is taken from the demo project check the project for more context.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_Achievements_Increment

This function requests the Google Play Services API to increment the achievement progress by a given amount of steps. Incremental achievements require a specific amount of steps before they are set as complete. You can also set the steps to a specific value using [GooglePlayServices_Achievements_SetSteps](achievements#googleplayservices_achievements_setsteps).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayServices_Achievements_Increment(achievementId, steps)
> ```

|Argument|Type|Description|
|----|----|----|
|achievementId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the achievement|
|steps|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The amount of steps to increment by|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_Achievements_Increment"`|
|ind|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the request this callback refers to.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded.|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique name of the achievement|

<br>

**Example:**

```gml
GooglePlayServices_Achievements_Increment(achievementId, 1);
```
The code sample above will increment the number of steps for the specified acheivement by 1. The result can be caught inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) as follows:
```gml
if(async_load[?"type"] == "GooglePlayServices_Achievements_Increment")
if(async_load[?"success"])
{
    //Done, let's continue
}
```
The code above checks if the task was successful. This sample is taken from the demo project check the project for more context.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_Achievements_Reveal

This function requests the Google Play Services API to change the state of a given achievement to **revealed** ([AchievementState](achievements#achievementstate)) for the currently signed in player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayServices_Achievements_Reveal(achievementId)
> ```

|Argument|Type|Description|
|----|----|----|
|achievementId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the achievement|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_Achievements_Reveal"`|
|ind|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the request this callback refers to.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded.|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique name of the achievement|

<br>

**Example:**

```gml
GooglePlayServices_Achievements_Reveal(achievementId);
```
The code sample above will set the state of the specified acheivement to revealed. The result can be caught inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) as follows:
```gml
if(async_load[?"type"] == "GooglePlayServices_Achievements_Reveal")
if(async_load[?"success"])
{
    //Done, let's continue
}
```
The code above checks if the task was successful. This sample is taken from the demo project check the project for more context.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_Achievements_SetSteps

This function requests the Google Play Services API to set the achievement progress to a given amount of steps. Incremental achievements require a specific amount of steps before they are set as complete. You can also increment the steps by a given amount using [GooglePlayServices_Achievements_Increment](achievements#googleplayservices_achievements_increment).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayServices_Achievements_SetSteps()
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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_Achievements_SetSteps"`|
|ind|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the request this callback refers to.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded.|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique name of the achievement|

<br>

**Example:**

```gml
GooglePlayServices_Achievements_SetSteps(achievementId,1);
```
The code sample above will set the number of steps for the specified acheivement to 1. The result can be caught inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) as follows:
```gml
if(async_load[?"type"] == "GooglePlayServices_Achievements_SetSteps")
if(async_load[?"success"])
{
    //Done, let's continue
}
```
The code above checks if the task was successful. This sample is taken from the demo project check the project for more context.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_Achievements_Show

This function will call the Google Play Services achievement overlay with all your achievement information.

<br>

**Syntax:**

> ```gml
> GooglePlayServices_Achievements_Show()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GooglePlayServices_Achievements_Show()
```
The code above will trigger the achievement overlay.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_Achievements_Unlock

This function requests the Google Play Services API to unlock ([AchievementState](achievements#achievementstate)) the given achievement for the currently signed in player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayServices_Achievements_Unlock(achievementId)
> ```

|Argument|Type|Description|
|----|----|----|
|achievementId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the achievement|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_Achievements_Unlock"`|
|ind|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the request this callback refers to.|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded.|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique name of the achievement|

<br>

**Example:**

```gml
GooglePlayServices_Achievements_Unlock(achievementId);
```
The code sample above will set the state of the specified acheivement to unlocked. The result can be caught inside an [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) as follows:
```gml
if(async_load[?"type"] == "GooglePlayServices_Achievements_Unlock")
if(async_load[?"success"])
{
    //Done, let's continue
}
```
The code above checks if the task was successful. This sample is taken from the demo project check the project for more context.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AchievementState

These constants specify the achievement state.

These constants are referenced by the following structs:

* [AchievementStatusJSON](achievements#achievementstatusjson)

<br>

|Member|Description|
|----|----|
|`Achievement_STATE_HIDDEN`|Indicates a hidden achievement.|
|`Achievement_STATE_REVEALED`|Indicates a revealed achievement.|
|`Achievement_STATE_UNLOCKED`|Indicates an unlocked achievement.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AchievementType

These constants specify the type on an achievement.

These constants are referenced by the following structs:

* [AchievementStatusJSON](achievements#achievementstatusjson)

<br>

|Member|Description|
|----|----|
|`Achievement_TYPE_INCREMENTAL`|Indicates an incremental achievement.|
|`Achievement_TYPE_STANDARD`|Indicates a standard achievement.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# AchievementStatusJSON

Represents an achievement and its associated metadata.

<br>

|Member|Type|Description|
|----|----|----|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of this achievement.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of this achievement.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description for this achievement.|
|state|[AchievementState](achievements#achievementstate)|The AchievementState of the achievement.|
|typeAchievement|[AchievementType](achievements#achievementtype)|The AchievementType of the achievement.|
|xpValue|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The XP value of this achievement.|
|lastUpdatedTimestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The timestamp (in millseconds since epoch) at which this achievement was last updated.|
|revealedImage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URI string that can be used to load the achievement's revealed image icon (see [GooglePlayServices_UriToPath](utilities#googleplayservices_uritopath)). Not present if the achievement has no revealed image.|
|unlockedImage|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URI string that can be used to load the achievement's unlocked image icon (see [GooglePlayServices_UriToPath](utilities#googleplayservices_uritopath)). Not present if the achievement has no revealed image.|
|currentSteps|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of steps this user has gone toward unlocking this achievement. Only available for incremental achievement types ([AchievementType](achievements#achievementtype)).|
|formattedCurrentSteps|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The number of steps this user has gone toward unlocking this achievement (formatted for the user's locale). Only available for incremental achievement types ([AchievementType](achievements#achievementtype)).|
|totalSteps|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total number of steps necessary to unlock this achievement. Only available for incremental achievement types ([AchievementType](achievements#achievementtype)).|
|formattedTotalSteps|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The total number of steps necessary to unlock this achievement, formatted for the user's locale. Only available for incremental achievement types ([AchievementType](achievements#achievementtype)).|

<br>