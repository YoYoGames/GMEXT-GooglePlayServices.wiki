<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# GooglePlayServices_UriToPath

  Some of the functions callbacks in this API return URIs (unique resource identifiers). However if you need to open these files or load them as images (using the [sprite_add](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) function) it is necessary to convert these URIs into paths. This function requests the Google Play Services API for the path to a given URI.
  
The function will return a request identifier that can be used to catch the triggered [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) callback when the function finished executing the task.

<br>

**Syntax:**

```gml
GooglePlayServices_UriToPath(uri);
```

|Argument|Type|Description|
|----|----|----|
|uri|string|The URI to get the path from|

<br>

**Returns:**

```gml
real
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"GooglePlayServices_UriToPath"`|
|success|bool|Whether or not the function request succeeded.|
|ind|real|The id of the request this callback refers to.|
|path|string|The path to the resource.|

<br>

**Example:**

```gml
var request = GooglePlayServices_UriToPath(uri)
```
  The code sample above save the identifier that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if(async_load[? "type"] == "GooglePlayServices_UriToPath")
if(async_load[?"ind"] == request)
{
    if(!async_load[?"success"])
       exit

    sprite = sprite_add(async_load[?"path"], 0, 0, 0, 0, 0);
}

```
  The code above matches the response against the correct event **type** and request identifier (`ind`) . And loads the resolved path as a sprite using the [sprite_add](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) function.


<br><br>

---