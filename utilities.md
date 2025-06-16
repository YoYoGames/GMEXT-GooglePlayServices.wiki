<a id="top"></a>

# **Utilities**

This modules provides the user with some utility functions.

## Functions

The following functions are provided for helping with development:

* [GooglePlayServices_UriToPath](utilities#googleplayservices_uritopath)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayServices_UriToPath

Some of the functions callbacks in this API return URIs (unique resource identifiers). However if you need to open these files or load them as images (using the [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) function) it is necessary to convert these URIs into paths. This function requests the Google Play Services API for the path to a given URI.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayServices_UriToPath(uri)
> ```

|Argument|Type|Description|
|----|----|----|
|uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URI to get the path from.|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"GooglePlayServices_UriToPath"`|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not the function request succeeded.|
|ind|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The id of the request this callback refers to.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The path to the resource.|

<br>

**Example:**

```gml
var request = GooglePlayServices_UriToPath(uri)
```
The code sample above save the identifier that can be used inside [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).
```gml
if(async_load[? "type"] == "GooglePlayServices_UriToPath")
if(async_load[?"ind"] == request)
{
    if(!async_load[?"success"])
       exit

    sprite = sprite_add(async_load[?"path"], 0, 0, 0, 0, 0);
}
```
The code above matches the response against the correct event type and request identifier (ind) . And loads the resolved path as a sprite using the [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) function.

<br>

<br>