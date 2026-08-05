<a id="top"></a>

# **Player**

Loading the current player's own profile and stats, and looking up other players by ID. See
[Friends](friends) for the friends list and the player-search/profile-compare system UIs.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [play_services_player_current](player#play_services_player_current)
* [play_services_player_current_id](player#play_services_player_current_id)
* [play_services_player_stats_load](player#play_services_player_stats_load)
* [play_services_player_load](player#play_services_player_load)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [PlayServicesPlayerInfo](player#playservicesplayerinfo)
* [PlayServicesPlayerStatsInfo](player#playservicesplayerstatsinfo)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_player_current

Loads the currently signed-in player's own profile.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_player_current(callback)
> ```

|Argument|Type|Description|
|----|----|----|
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
|player|[PlayServicesPlayerInfo](player#playservicesplayerinfo)|The current player's profile. Only present on<br>success.|

<br>

**Example:**

```gml
play_services_player_current(function(_status, _player = undefined)
{
    if (_status.success)
        show_debug_message($"Signed in as {_player.display_name}");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_player_current_id

Loads just the currently signed-in player's unique ID, without the rest of the profile.
Cheaper than [play_services_player_current](player#play_services_player_current) when only the ID is needed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_player_current_id(callback)
> ```

|Argument|Type|Description|
|----|----|----|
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
|player_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The current player's unique ID. Only present on success.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_player_stats_load

Loads aggregate play statistics for the currently signed-in player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_player_stats_load(force_reload, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|force_reload|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, bypasses the local cache and fetches fresh data from the<br>server. Prefer `false` for most calls to benefit from caching.|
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
|stats|[PlayServicesPlayerStatsInfo](player#playservicesplayerstatsinfo)|The player's stats. Only present on success.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_player_load

Loads another player's public profile by ID (e.g. a friend or a leaderboard/achievement
score holder's ID).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_player_load(player_id, force_reload, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|player_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the player to load.|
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
|player|[PlayServicesPlayerInfo](player#playservicesplayerinfo)|The requested player's profile. Only present on<br>success.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesPlayerInfo

A player's public Play Games Services profile. String fields are absent, not empty strings,
when Google has no value for them - check presence before use.

This struct is referenced by the following functions:

* [play_services_player_current](player#play_services_player_current)
* [play_services_player_load](player#play_services_player_load)
* [play_services_friends_load](friends#play_services_friends_load)
* [play_services_friends_load_more](friends#play_services_friends_load_more)
* [play_services_friends_load_with_consent](friends#play_services_friends_load_with_consent)
* [play_services_player_search_show](friends#play_services_player_search_show)

This struct is referenced by the following structs:

* [PlayServicesLeaderboardScore](leaderboards#playservicesleaderboardscore)

<br>

|Member|Type|Description|
|----|----|----|
|player_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's unique Play Games Services ID.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's display name.|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's in-game title (e.g. an experience-level title), if any.|
|icon_image_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URI for the player's icon-size profile image. Convert to a<br>local path with [play_services_uri_to_path](utilities#play_services_uri_to_path) before loading it as a sprite.|
|hi_res_image_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URI for the player's hi-res profile image. Convert to a local<br>path with [play_services_uri_to_path](utilities#play_services_uri_to_path) before loading it as a sprite.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesPlayerStatsInfo

Aggregate play statistics for a player, as estimated by Google Play Games Services. Any
field can come back as `-1` (Google's `UNSET_VALUE`) when there isn't enough data to calculate it -
check for `-1` before trusting a value.
> [!NOTE]
>
>  `churn_probability`, `high_spender_probability`, `spend_probability`, and
> `total_spend_next_28_days` mirror Google's own deprecated `PlayerStats` getters, which now always
> return `-1` regardless of the player's real data - do not rely on these four for real predictions.

This struct is referenced by the following functions:

* [play_services_player_stats_load](player#play_services_player_stats_load)

<br>

|Member|Type|Description|
|----|----|----|
|average_session_length|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The average session length, in minutes.|
|days_since_last_played|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The approximate number of days since the player last played.|
|number_of_purchases|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The approximate number of in-app purchases made by the player.|
|number_of_sessions|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The approximate number of sessions the player has had.|
|session_percentile|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The player's session-count percentile versus this game's player<br>base, `0`-`1` (higher means more sessions played).|
|spend_percentile|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The player's spend percentile versus this game's player base,<br>`0`-`1` (higher means more spent).|
|churn_probability|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Always `-1` - see the note above.|
|high_spender_probability|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Always `-1` - see the note above.|
|spend_probability|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Always `-1` - see the note above.|
|total_spend_next_28_days|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Always `-1` - see the note above.|

<br>


---
