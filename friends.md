<a id="top"></a>

# **Friends**

Loading the current player's friends list (with optional consent handling), and the system
UIs for searching for a player and comparing profiles.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [play_services_friends_load](friends#play_services_friends_load)
* [play_services_friends_load_more](friends#play_services_friends_load_more)
* [play_services_friends_load_with_consent](friends#play_services_friends_load_with_consent)
* [play_services_player_profile_show](friends#play_services_player_profile_show)
* [play_services_player_search_show](friends#play_services_player_search_show)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_friends_load

Loads the first page of the currently signed-in player's friends who also play this game,
without prompting for the Play Games friends-list permission (only players who have already granted
it, or don't require it, are returned). Use [play_services_friends_load_with_consent](friends#play_services_friends_load_with_consent)
instead if you want to prompt the player for consent when needed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_friends_load(force_reload, max_results, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|force_reload|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, bypasses the local cache and fetches fresh data from the<br>server.|
|max_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of friends to return in this page, clamped to<br>the range [[macros](general#macros).PLAY_SERVICES_MIN_PAGE_SIZE, [macros](general#macros).PLAY_SERVICES_MAX_FRIENDS_PAGE_SIZE].|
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

Fires once, when the load completes or fails. `needs_consent` is always `false` for this
function - it never prompts, it only reports what's already visible.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The load's outcome.|
|players|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [PlayServicesPlayerInfo](player#playservicesplayerinfo)|The loaded page of friends. Empty on<br>failure.|
|has_more|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether a further page is available via<br>[play_services_friends_load_more](friends#play_services_friends_load_more).|
|needs_consent|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Always `false` for this function.|

<br>

**Example:**

```gml
play_services_friends_load(false, PLAY_SERVICES_MAX_FRIENDS_PAGE_SIZE,
    function(_status, _players, _has_more, _needs_consent)
    {
        if (_status.success)
        {
            for (var i = 0; i < array_length(_players); i++)
                show_debug_message(_players[i].display_name);
        }
    });
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_friends_load_more

Loads the next page of friends following a prior
[play_services_friends_load](friends#play_services_friends_load)/[play_services_friends_load_with_consent](friends#play_services_friends_load_with_consent) call in
this session.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_friends_load_more(page_size, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|page_size|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of friends to return in this page, clamped to<br>the range [[macros](general#macros).PLAY_SERVICES_MIN_PAGE_SIZE, [macros](general#macros).PLAY_SERVICES_MAX_FRIENDS_PAGE_SIZE].|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the load completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated/[PlayServicesError](general#playserviceserror).ActivityNull, or
[PlayServicesError](general#playserviceserror).InvalidArgument if no friends page has been loaded yet this session.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the load completes or fails. `needs_consent` is always `false` for this
function.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The load's outcome.|
|players|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [PlayServicesPlayerInfo](player#playservicesplayerinfo)|The loaded page of friends. Empty on<br>failure.|
|has_more|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether a further page is still available.|
|needs_consent|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Always `false` for this function.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_friends_load_with_consent

Loads the first page of friends like [play_services_friends_load](friends#play_services_friends_load), but if the
player hasn't yet granted the Play Games friends-list permission, this function prompts them for it
via a system consent dialog before completing.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_friends_load_with_consent(force_reload, max_results, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|force_reload|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, bypasses the local cache and fetches fresh data from the<br>server.|
|max_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of friends to return in this page, clamped to<br>the range [[macros](general#macros).PLAY_SERVICES_MIN_PAGE_SIZE, [macros](general#macros).PLAY_SERVICES_MAX_FRIENDS_PAGE_SIZE].|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the load (and any consent prompt) completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the load (and any consent prompt shown in between) completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The load's outcome.|
|players|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [PlayServicesPlayerInfo](player#playservicesplayerinfo)|The loaded page of friends. Empty on<br>failure.|
|has_more|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether a further page is available via<br>[play_services_friends_load_more](friends#play_services_friends_load_more).|
|needs_consent|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` only when the player denied or dismissed the consent dialog -<br>distinguishes "show your own re-request UI" from a genuine error. `false` for every other outcome,<br>including success.|

<br>

**Example:**

```gml
play_services_friends_load_with_consent(false, PLAY_SERVICES_MAX_FRIENDS_PAGE_SIZE,
    function(_status, _players, _has_more, _needs_consent)
    {
        if (_status.success)
        {
            // got the friends list, possibly after the player granted consent
        }
        else if (_needs_consent)
        {
            // player denied the consent dialog - offer a way to try again
        }
    });
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_player_profile_show

Shows the system UI comparing the current player's profile against another player's
(achievements, stats, etc. side by side). This function doesn't report a result back through a
callback - the UI is dismissed by the player and control simply returns to the game.

<br>

**Syntax:**

> ```gml
> play_services_player_profile_show(player_id)
> ```

|Argument|Type|Description|
|----|----|----|
|player_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the player to compare against.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the UI was launched,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_player_search_show

Shows the system Player Search UI, letting the player search for and pick another Play Games
player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_player_search_show(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the UI is dismissed.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the UI was launched,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the UI is dismissed - whether a player was picked, the search was
cancelled, or it failed to launch.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The search's outcome. `success` is `false` if the<br>player cancelled the search or none was selected.|
|player|[PlayServicesPlayerInfo](player#playservicesplayerinfo)|The selected player. Only present on success.|

<br>


---
