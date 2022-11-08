<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Achievements

  Achievements can be a great way to increase your users&#39; engagement within your game. You can implement achievements in your game to encourage players to experiment with features they might not normally use, or to approach your game with entirely different play styles. Achievements can also be a fun way for players to compare their progress with each other and engage in light-hearted competition.

## Functions

  The following functions are provided for working with achievements:

* [GooglePlayServices_Achievements_GetStatus](#GooglePlayServices_Achievements_GetStatus)
* [GooglePlayServices_Achievements_Increment](#GooglePlayServices_Achievements_Increment)
* [GooglePlayServices_Achievements_Reveal](#GooglePlayServices_Achievements_Reveal)
* [GooglePlayServices_Achievements_SetSteps](#GooglePlayServices_Achievements_SetSteps)
* [GooglePlayServices_Achievements_Show](#GooglePlayServices_Achievements_Show)
* [GooglePlayServices_Achievements_Unlock](#GooglePlayServices_Achievements_Unlock)

## Constants

  The following constants are provided to be used as input arguments or output values:

* [AchievementState](#AchievementState)
* [AchievementType](#AchievementType)

## Structures

  The following structurs are used as output values from the function calls to the GooglePlayServices API:

* [AchievementStatusJSON](#AchievementStatusJSON)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_Achievements_GetStatus

  This function requests the Google Play Services API to query the status of the achievements for the current player.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_Achievements_GetStatus(forceReload)
```

|Argument|Type|Description|
|----|----|----|
|forceReload|bool|Should we force reload the achievements status.|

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
|type|string|The string `"GooglePlayServices_Achievements_GetStatus"`|
|data|string|A json formatted string of an array of [AchievementStatusJSON](#AchievementStatusJSON). This string can be parsed into an array with  the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm).|

<br>

**Example:**

```gml
GooglePlayServices_Achievements_GetStatus(achievementId);
```
  The code sample above will initialize the status querie for all the available achievements. The result can then be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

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
  The code above shows a way of reading the returned data using the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm). This sample is taken from the demo project check the project for more context.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_Achievements_Increment

  This function requests the Google Play Services API to increment the achievement progress by a given amount of steps. Incremental achievements require a specific amount of steps before they are set as complete. You can also set the steps to a specific value using [GooglePlayServices_Achievements_SetSteps](#GooglePlayServices_Achievements_SetSteps).
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_Achievements_Increment(achievementId, steps);
```

|Argument|Type|Description|
|----|----|----|
|achievementId|string|the unique identifier of the achievement|
|steps|real|the amount of steps to increment by|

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
|type|string|The string `"GooglePlayServices_Achievements_Increment"`|
|success|bool|Whether or not the function request succeeded|
|achievement_id|string|The unique name of the achievement|

<br>

**Example:**

```gml
GooglePlayServices_Achievements_Increment(achievementId, 1);
```
  The code sample above will increment the number of steps for the specified acheivement by 1. The result can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event as follows:

```gml
if(async_load[?"type"] == "GooglePlayServices_Achievements_Increment")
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

# GooglePlayServices_Achievements_Reveal

  This function requests the Google Play Services API to change the state of a given achievement to **revealed** ([AchievementState](#AchievementState)) for the currently signed in player.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_Achievements_Reveal(achievementId);
```

|Argument|Type|Description|
|----|----|----|
|achievementId|string|The unique identifier of the achievement|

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
|type|string|The string `"GooglePlayServices_Achievements_Reveal"`|
|success|boole|Whether or not the function request succeeded|
|achievement_id|string|The unique name of the achievement|

<br>

**Example:**

```gml
GooglePlayServices_Achievements_Reveal(achievementId);
```
  The code sample above will set the state of the specified acheivement to revealed. The result can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event as follows:

```gml
if(async_load[?"type"] == "GooglePlayServices_Achievements_Reveal")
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

# GooglePlayServices_Achievements_SetSteps

  This function requests the Google Play Services API to set the achievement progress to a given amount of steps. Incremental achievements require a specific amount of steps before they are set as complete. You can also increment the steps by a given amount using [GooglePlayServices_Achievements_Increment](#GooglePlayServices_Achievements_Increment).
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_Achievements_SetSteps(achievementId, steps);
```

|Argument|Type|Description|
|----|----|----|
|achievementId|string|the unique identifier of the achievement.|
|steps|real|the amount of steps to set to.|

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
|type|string|GooglePlayServices_Achievements_SetSteps|
|success|boolean|Whether or not the function request succeeded|
|achievement_id|string|The unique name of the achievement|

<br>

**Example:**

```gml
GooglePlayServices_Achievements_SetSteps(achievementId,1);
```
  The code sample above will set the number of steps for the specified acheivement to 1. The result can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event as follows:

```gml
if(async_load[?"type"] == "GooglePlayServices_Achievements_SetSteps")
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

# GooglePlayServices_Achievements_Show

  This function will call the Google Play Services achievement overlay with all your achievement information.

<br>

**Syntax:**

```gml
GooglePlayServices_Achievements_Show()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
GooglePlayServices_Achievements_Show()
```
  The code above will trigger the achievement overlay.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_Achievements_Unlock

  This function requests the Google Play Services API to unlock ([AchievementState](#AchievementState)) the given achievement for the currently signed in player.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_Achievements_Unlock(achievementId);
```

|Argument|Type|Description|
|----|----|----|
|achievementId|string|the unique identifier of the achievement|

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
|type|string|GooglePlayServices_Achievements_Unlock|
|success|boolean|Whether or not the function request succeeded|
|achievement_id|string|The unique name of the achievement|

<br>

**Example:**

```gml
GooglePlayServices_Achievements_Unlock(achievementId);
```
  The code sample above will set the state of the specified acheivement to unlocked. The result can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event as follows:

```gml
if(async_load[?"type"] == "GooglePlayServices_Achievements_Unlock")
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

# AchievementState

  These constants specify the achievement state and are part of the [AchievementStatusJSON](#AchievementStatusJSON) struct returned by the call to [GooglePlayServices_Achievements_GetStatus](#GooglePlayServices_Achievements_GetStatus).

|AchievementState Constant|Description|
|----|----|
|`Achievement_STATE_HIDDEN`|Indicates a hidden achievement|
|`Achievement_STATE_REVEALED`|Indicates a revealed achievement|
|`Achievement_STATE_UNLOCKED`|Indicates an unlocked achievement|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# AchievementType

  These constants specify the achievement type and are part of the [AchievementStatusJSON](#AchievementStatusJSON) struct returned by the call to [GooglePlayServices_Achievements_GetStatus](#GooglePlayServices_Achievements_GetStatus).

|AchievementType Constant|Description|
|----|----|
|`Achievement_TYPE_INCREMENTAL`|Indicates an incremental achievement|
|`Achievement_TYPE_STANDARD`|Indicates a standard achievement|


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# AchievementStatusJSON

  The AchievementStatusJSON is a json formatted string returned by the function [GooglePlayServices_Achievements_GetStatus](#GooglePlayServices_Achievements_GetStatus).
  This string can be decoded into a struct using the [json_parse](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) and will provide the following members.

|Key|Type|Description|
|----|----|----|
|id|string|The ID of this achievement|
|name|string|The name of this achievement|
|description|string|The description for this achievement|
|state|[AchievementState](#AchievementState)|The [AchievementState](#AchievementState) of the achievement|
|typeAchievement|[AchievementType](#AchievementType)|The [AchievementType](#AchievementType) of the achievement|
|xpValue|real|The XP value of this achievement|
|lastUpdatedTimestamp|real|The timestamp (in millseconds since epoch) at which this achievement was last updated.|
|revealedImage|string|A URI string that can be used to load the achievement's revealed image icon (see [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)). Not present if the achievement has no revealed image. :eight_pointed_black_star: OPTIONAL|
|unlockedImage|string|A URI string that can be used to load the achievement's unlocked image icon (see [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)). Not present if the achievement has no revealed image. :eight_pointed_black_star: OPTIONAL|
|currentSteps|real|The number of steps this user has gone toward unlocking this achievement. Only available for incremental achievement types ([AchievementType](#AchievementType)). :eight_pointed_black_star: OPTIONAL|
|formattedCurrentSteps|string|The number of steps this user has gone toward unlocking this achievement (formatted for the user's locale). Only available for incremental achievement types ([AchievementType](#AchievementType)). :eight_pointed_black_star: OPTIONAL|
|totalSteps|real|The total number of steps necessary to unlock this achievement. Only available for incremental achievement types ([AchievementType](#AchievementType)). :eight_pointed_black_star: OPTIONAL|
|formattedTotalSteps|string|The total number of steps necessary to unlock this achievement, formatted for the user's locale. Only available for incremental achievement types ([AchievementType](#AchievementType)). :eight_pointed_black_star: OPTIONAL|


<br><br>

---