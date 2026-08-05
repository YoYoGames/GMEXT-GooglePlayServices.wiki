<a id="top"></a>

# **Utilities**

Helper functions for working with data returned by other modules.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [play_services_uri_to_path](utilities#play_services_uri_to_path)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_uri_to_path

Downloads and converts a Play Games image URI (as returned in `icon_image_uri`,
`hi_res_image_uri`, `cover_image_uri`, etc. throughout this extension) into a local file path,
suitable for loading with [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm). The image is fetched from the network if not
already cached and written to a temporary PNG file.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_uri_to_path(uri, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The image URI to resolve, as returned by another function in this extension.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the download/conversion completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).ActivityNull otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the download completes, fails, or times out (after 30 seconds).

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The conversion's outcome.|
|path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local file path to the downloaded image. Only present on success.|

<br>

**Example:**

```gml
play_services_uri_to_path(_player.icon_image_uri, function(_status, _path = undefined)
{
    if (_status.success)
        icon_sprite = sprite_add(_path, 1, false, false, 0, 0);
});
```

<br>


---
