<a id="top"></a>

# **Achievements**

Unlocking, revealing, and tracking progress on achievements, plus the system Achievements UI.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [play_services_achievements_show](achievements#play_services_achievements_show)
* [play_services_achievements_increment](achievements#play_services_achievements_increment)
* [play_services_achievements_reveal](achievements#play_services_achievements_reveal)
* [play_services_achievements_set_steps](achievements#play_services_achievements_set_steps)
* [play_services_achievements_unlock](achievements#play_services_achievements_unlock)
* [play_services_achievements_get_status](achievements#play_services_achievements_get_status)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [PlayServicesAchievement](achievements#playservicesachievement)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [PlayServicesAchievementState](achievements#playservicesachievementstate)
* [PlayServicesAchievementType](achievements#playservicesachievementtype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_achievements_show

Shows the system Achievements UI overlay, listing every achievement for this game.

<br>

**Syntax:**

> ```gml
> play_services_achievements_show()
> ```

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the UI was launched,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_achievements_increment

Increments an incremental achievement's progress by a number of steps. Has no effect beyond
unlocking the achievement once `total_steps` is reached - calling it again afterward is harmless.
Use [play_services_achievements_set_steps](achievements#play_services_achievements_set_steps) instead if you want to set an absolute step
count rather than add to it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_achievements_increment(achievement_id, steps, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the (incremental) achievement.|
|steps|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of steps to add.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the request completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the request completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The request's outcome.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_achievements_reveal

Changes a hidden achievement's state to [PlayServicesAchievementState](achievements#playservicesachievementstate).Revealed for
the signed-in player, without unlocking it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_achievements_reveal(achievement_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the achievement.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the request completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the request completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The request's outcome.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_achievements_set_steps

Sets an incremental achievement's progress to *at least* the given number of steps - it never
decreases progress the player already has. Use
[play_services_achievements_increment](achievements#play_services_achievements_increment) instead if you want to add to the current count
rather than set an absolute value.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_achievements_set_steps(achievement_id, steps, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the (incremental) achievement.|
|steps|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The absolute step count to set.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the request completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the request completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The request's outcome.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_achievements_unlock

Unlocks ([PlayServicesAchievementState](achievements#playservicesachievementstate).Unlocked) the given achievement for the
signed-in player. For an incremental achievement, this immediately completes it regardless of its
current step count.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_achievements_unlock(achievement_id, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the achievement.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the request completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the request completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The request's outcome.|

<br>

**Example:**

```gml
play_services_achievements_unlock("CgkI....", function(_status)
{
    if (_status.success)
        show_debug_message("Achievement unlocked");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_achievements_get_status

Loads the current state of every achievement for this game, for the signed-in player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_achievements_get_status(force_reload, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|force_reload|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, bypasses the local cache and fetches fresh data from the<br>server.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the load completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the load completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The load's outcome.|
|achievements|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [PlayServicesAchievement](achievements#playservicesachievement)|Every achievement's current state.<br>Empty on failure.|

<br>

**Example:**

```gml
play_services_achievements_get_status(false, function(_status, _achievements)
{
    if (!_status.success) return;

    for (var i = 0; i < array_length(_achievements); i++)
    {
        var _achievement = _achievements[i];
        show_debug_message($"{_achievement.name}: {_achievement.state}");
    }
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesAchievementState

An achievement's unlock state.

These constants are referenced by the following structs:

* [PlayServicesAchievement](achievements#playservicesachievement)

<br>

|Member|Description|
|----|----|
|`Unlocked`|The achievement has been unlocked.|
|`Revealed`|The achievement is visible to the player but not yet unlocked.|
|`Hidden`|The achievement's existence is not yet shown to the player.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesAchievementType

Whether an achievement unlocks all at once or tracks incremental progress.

These constants are referenced by the following structs:

* [PlayServicesAchievement](achievements#playservicesachievement)

<br>

|Member|Description|
|----|----|
|`Standard`|Unlocked in a single step - [play_services_achievements_unlock](achievements#play_services_achievements_unlock) only.|
|`Incremental`|Tracks progress via `current_steps`/`total_steps` -<br>[play_services_achievements_increment](achievements#play_services_achievements_increment)/[play_services_achievements_set_steps](achievements#play_services_achievements_set_steps)<br>apply.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesAchievement

An achievement's current state for the signed-in player. `current_steps`/`total_steps` are
only meaningful for [PlayServicesAchievementType](achievements#playservicesachievementtype).Incremental achievements - both are `0`
for a Standard achievement.

This struct is referenced by the following functions:

* [play_services_achievements_get_status](achievements#play_services_achievements_get_status)

<br>

|Member|Type|Description|
|----|----|----|
|achievement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The achievement's unique ID.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The achievement's display name.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The achievement's description (typically the "how to unlock" text).|
|state|[PlayServicesAchievementState](achievements#playservicesachievementstate)|The achievement's current state.|
|type|[PlayServicesAchievementType](achievements#playservicesachievementtype)|Whether this achievement is standard or<br>incremental.|
|current_steps|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of steps completed so far. Incremental achievements only.|
|total_steps|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total number of steps required to unlock. Incremental achievements<br>only.|
|last_updated_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|When this achievement was last updated, in milliseconds since<br>epoch.|
|xp_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The XP awarded for unlocking this achievement.|
|revealed_image_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URI for the achievement's revealed-state image. Convert to<br>a local path with [play_services_uri_to_path](utilities#play_services_uri_to_path) before loading it as a sprite. Only present<br>once the achievement has been revealed.|
|unlocked_image_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URI for the achievement's unlocked-state image. Convert to<br>a local path with [play_services_uri_to_path](utilities#play_services_uri_to_path) before loading it as a sprite. Only present<br>once the achievement has been unlocked.|

<br>


---
