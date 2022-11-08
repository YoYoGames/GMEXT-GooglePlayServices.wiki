<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# SavedGames

  The Saved Games service gives you a convenient way to save your players&#39; game progression to Google&#39;s servers. Your game can retrieve the saved game data to allow returning players to continue a game at their last save point from any device.
  <br>
    The Saved Games service makes it possible to synchronize a player&#39;s game data across multiple devices. For example, if you have a game that runs on Android, you can use the Saved Games service to allow a player to start a game on their Android phone, and then continue playing on a tablet without losing any of their progress. This service can also be used to ensure that a player&#39;s game play continues from where it left off even if their device is lost, destroyed, or traded in for a newer model.

## Functions

  The following functions are provided for working with saved games:

* [GooglePlayServices_SavedGames_CommitAndClose](#GooglePlayServices_SavedGames_CommitAndClose)
* [GooglePlayServices_SavedGames_CommitNew](#GooglePlayServices_SavedGames_CommitNew)
* [GooglePlayServices_SavedGames_Delete](#GooglePlayServices_SavedGames_Delete)
* [GooglePlayServices_SavedGames_DiscardAndClose](#GooglePlayServices_SavedGames_DiscardAndClose)
* [GooglePlayServices_SavedGames_Load](#GooglePlayServices_SavedGames_Load)
* [GooglePlayServices_SavedGames_Open](#GooglePlayServices_SavedGames_Open)
* [GooglePlayServices_SavedGames_ShowSavedGamesUI](#GooglePlayServices_SavedGames_ShowSavedGamesUI)

## Structures

  The following structurs are used as output values from the function calls to the GooglePlayServices API:

* [SnapshotMetadataJSON](#SnapshotMetadataJSON)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_SavedGames_CommitAndClose

  This function requests the Google Play Services API to commit data to a given save slot. The unique identifier of the slot needs to exist meaning that this function will only update already existing files (see [GooglePlayServices_SavedGames_CommitNew](#New_Topic2) for creating new ones) but the `description`, `data` and `coverPath` can be changed if needed.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_SavedGames_CommitAndClose(name, desc, data, coverPath)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The unique identifier of the save game slot.|
|description|string|The description of the current save slot.|
|data|string|A string containing the data you want to save (note you can use json formatted string to store data).|
|coverPath|string|The path to the image to be used as a save slot cover image.|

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
|type|string|The string `"GooglePlayServices_SavedGames_CommitAndClose"`|
|success|bool|Whether or not the function request succeeded|

<br>

**Example:**

```gml
GooglePlayServices_SavedGames_CommitAndClose("slot_1", "Random Description....", json_stringify(struct), coverPath)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GooglePlayServices_SavedGames_CommitAndClose")
{
    if(async_load[? "success"])
      show_debug_message("Saved")
    else
      show_debug_message("Not saved :(")
}
```
  The code above matches the response against the correct event **type** and logs the success of the task. For a full usage sample check the provided demo.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_SavedGames_CommitNew

  This function requests the Google Play Services API to commit data to a given save slot. This function will create a new slot, if you want to update an already existing slot use the [GooglePlayServices_SavedGames_CommitAndClose](#GooglePlayServices_SavedGames_CommitAndClose) function.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_SavedGames_CommitNew(name, desc, data, coverPath)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The unique identifier of the save game slot|
|description|string|The description of the current save slot|
|data|string|A string containing the data you want to save (note you can use json formatted string to store data)|
|coverPath|string|The path to the image to be used as a save slot cover image|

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
|type|string|The string `"GooglePlayServices_SavedGames_CommitNew"`|
|success|boolean|Whether or not the function request succeeded|
|snapshotMetadata|string|A json formatted string of [SnapshotMetadataJSON](#SnapshotMetadataJSON). This string can be parsed into a struct with the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm). Only available if the task succeeds :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GooglePlayServices_SavedGames_CommitNew("slot_1", "Random Description....", json_stringify(struct), coverPath)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GooglePlayServices_SavedGames_CommitNew")
{
    if(async_load[? "success"])
      show_debug_message("Created");

      var snapshots = json_parse(async_load[?"snapshotMetadata"]);
      // Do something with the snapshots
    else
      show_debug_message("Not created :(")
}

```
  The code above matches the response against the correct event **type** and logs the success of the task. For a full usage sample check the provided demo.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_SavedGames_Delete

  This function requests the Google Play Services API to delete a given save slot given its unique identifier.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_SavedGames_Delete(name)
```

|Argument|Description|
|----|----|
|name|The unique identifier of the save game slot.|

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
|type|string|The string `"GooglePlayServices_SavedGames_Delete"`|
|success|bool|Whether or not the function request succeeded.|

<br>

**Example:**

```gml
GooglePlayServices_SavedGames_Delete("slot_1")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GooglePlayServices_SavedGames_Delete")
{
    if(async_load[? "success"])
      show_debug_message("Deleted")
    else
      show_debug_message("Not Deleted :(")
}
```
  The code above matches the response against the correct event **type** and logs the success of the task. For a full usage sample check the provided demo.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_SavedGames_DiscardAndClose

  This function requests the Google Play Services API to discard changes and close the currently opened save slot.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_SavedGames_DiscardAndClose(name)
```

|Argument|Description|
|----|----|
|name|The unique identifier of the save game slot.|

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
|type|string|The string `"GooglePlayServices_SavedGames_DiscardAndClose"`|
|success|bool|Whether or not the function request succeeded.|

<br>

**Example:**

```gml
GooglePlayServices_SavedGames_DiscardAndClose("slot_1")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GooglePlayServices_SavedGames_DiscardAndClose")
{
    if(async_load[? "success"])
      show_debug_message("Closed (discarding)")
    else
      show_debug_message("Not closed :(")
}
```
  The code above matches the response against the correct event **type** and logs the success of the task. For a full usage sample check the provided demo.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_SavedGames_Load

  This function requests the Google Play Services API to query all the save slot metadata of the currently signed-in user.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_SavedGames_Load(forcedReload)
```

|Argument|Type|Description|
|----|----|----|
|forceReload|bool|Whether or not the current local cache should be cleared and a<br> new fetch should be performed from the server.|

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
|type|string|The string `"GooglePlayServices_SavedGames_Load"`|
|success|bool|Whether or not the function request succeeded.|
|snapshots|string|A json formatted string of an array of [SnapshotMetadataJSON](#SnapshotMetadataJSON). This string can be parsed into an array with the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm). Only available if the task succeeds :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GooglePlayServices_SavedGames_Load(true)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GooglePlayServices_SavedGames_Load")
{
    if(!async_load[?"success"])
       exit

    var snapshots = json_parse(async_load[?"snapshots"]);
    //do something with snapshots
}

```
  The code above matches the response against the correct event **type** and logs the success of the task. For a full usage sample check the provided demo.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_SavedGames_Open

  This function requests the Google Play Services API to open a given save slot given its unique name identifier.
  
The function will not return any value but it will create a request that will trigger an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when it is ready.

<br>

**Syntax:**

```gml
GooglePlayServices_SavedGames_Open(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The unique identifier of the save game slot.|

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
|type|string|The string `"GooglePlayServices_SavedGames_Open"`|
|success|bool|Whether or not the function request succeeded|
|data|string|The string previously saved to the Google Play Services. Only available if the task succeeds :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GooglePlayServices_SavedGames_Open("slot_1")
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GooglePlayServices_SavedGames_Open") 
if (!async_load[? "success"])
{
    GooglePlayServices_SavedGames_Load(true);

    var data = async_load[? "data"];
    // do something with the data
    return;
}

```
  The code above matches the response against the correct event **type** and logs the success of the task. For a full usage sample check the provided demo.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_SavedGames_ShowSavedGamesUI

  This function requests Google Play Services API to open the saved games UI overlay, giving you the ability to see, add (optional) and delete (optional) the save slots.

> **:information_source: NOTE**
>
> This function will open an overlay the user can interact with, during this time there are some [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) events that can be trigger depending on the actions performed by the user. Theses events are showed in the tables below.

<br>

**Syntax:**

```gml
GooglePlayServices_SavedGames_ShowSavedGamesUI(title, add, delete, max)
```

|Argument|Type|Description|
|----|----|----|
|title|string|The text to be used as the title of the overlay.|
|add|bool|Whether or not the **Add** slot button should be displayed.|
|delete|bool|Whether or not the **Delete** slot button should be displayed.|
|max|real|Sets the maximum amount of slots allowed. This can be useful to limit the number of saves you want the player to be able to create.|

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
|type|string|The strings `"GooglePlayServices_SavedGames_ShowSavedGamesUI_OnOpen"`, (when an existing slot is selected), `"GooglePlayServices_SavedGames_ShowSavedGamesUI_OnNew"` (when a new slot is created) or `"GooglePlayServices_SavedGames_ShowSavedGamesUI_OnClose"` (when the dialog is closed)|
|snapshotMetadata|string|A json formatted string of [SnapshotMetadataJSON](#SnapshotMetadataJSON). This string can be parsed into a struct with the function [json_parse](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm). Only available if type is `"GooglePlayServices_SavedGames_ShowSavedGamesUI_OnOpen"`. :eight_pointed_black_star: OPTIONAL|

<br>

**Example:**

```gml
GooglePlayServices_SavedGames_ShowSavedGamesUI("Save Point", true, true, 3)
```
  The code above will trigger the save games overlay with options to create/delete save slots and with a maximum number of 3 slots. From now on the triggered events can be caught inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event, as follows:

```gml
switch(async_load[? "type"])
{
    case "GooglePlayServices_SavedGames_ShowSavedGamesUI_OnNew":
        dialog_ind = get_string_async("Description: ","Slot #0");
        break;

    case "GooglePlayServices_SavedGames_ShowSavedGamesUI_OnOpen":
        var snapshotMeta = json_parse(async_load[? "snapshotMetadata"]);
        var uniqueName = snapshotMeta.uniqueName;
        GooglePlayServices_SavedGames_Open(uniqueName);    
        break;

    case "GooglePlayServices_SavedGames_ShowSavedGamesUI_OnExit":
        GooglePlayServices_SavedGames_Load(true);
        break;
}
```
  The code above matches the response against the correct event **type** and acts accordingly by requesting the user a description for the new slot (if a new slot was created), opens a existinf slot (using [GooglePlayServices_SavedGames_Open](#New_Topic1), if the user selects an existing one) or reloads the slot data (using [GooglePlayServices_SavedGames_Load](#New_Topic), if the user closes the overaly). For a full usage sample check the provided demo.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# SnapshotMetadataJSON

  The **SnapshotMetadataJSON** is a json formatted string returned as the data in the following functions&#39; [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback response:

* [GooglePlayServices_SavedGames_CommitNew](#New_Topic2)
* [GooglePlayServices_SavedGames_Load](#New_Topic)
* [GooglePlayServices_SavedGames_ShowSavedGamesUI](#GooglePlayServices_SavedGames_ShowSavedGamesUI)

  This string can be decoded into a struct using the [json_parse](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) and will provide the following members.

|Key|Type|Description|
|----|----|----|
|coverImageAspectRatio|real|The aspect ratio of the cover image for this snapshot, if any.|
|coverImageUri|string|An image URI that can be used to load the snapshot's cover image (see [GooglePlayServices_UriToPath](GooglePlayServices-UriToPath#GooglePlayServices_UriToPath)). Not present if the metadata has no cover image. :eight_pointed_black_star: OPTIONAL|
|description|string|The description of this snapshot.|
|deviceName|real|The name of the device that wrote this snapshot, if known. :eight_pointed_black_star: OPTIONAL|
|game|struct|A struct of [GameJSON](General#GameJSON) (doesn't require to be parsed).|
|lastModifiedTimestamp|real|The last time this snapshot was modified, in millis since epoch.|
|owner|struct|A struct of [PlayerJSON](Player#PlayerJSON) (doesn't require to be parsed).|
|playedTime|real|The played time of this snapshot in milliseconds.|
|progressValue|real|The progress value for this snapshot.|
|uniqueName|string|The unique identifier of this snapshot.|
|hasChangePending|bool|Indicates whether or not this snapshot has any changes pending that have not been uploaded to the server.|


<br><br>

---