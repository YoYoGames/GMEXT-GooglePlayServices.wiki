<a id="top"></a>

# **Saved Games**

Saving and loading player progress to Google's servers, synchronized across every device the
player signs into, including conflict resolution and the system Saved Games UI.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [play_services_saved_games_show_saved_games_ui](savedgames#play_services_saved_games_show_saved_games_ui)
* [play_services_saved_games_commit_and_close](savedgames#play_services_saved_games_commit_and_close)
* [play_services_saved_games_load](savedgames#play_services_saved_games_load)
* [play_services_saved_games_open](savedgames#play_services_saved_games_open)
* [play_services_saved_games_delete](savedgames#play_services_saved_games_delete)
* [play_services_saved_games_resolve_conflict](savedgames#play_services_saved_games_resolve_conflict)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [PlayServicesSavedGameCommitOptions](savedgames#playservicessavedgamecommitoptions)
* [PlayServicesSnapshotMetadata](savedgames#playservicessnapshotmetadata)
* [PlayServicesSnapshotOpenInfo](savedgames#playservicessnapshotopeninfo)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [PlayServicesSavedGamesConflictPolicy](savedgames#playservicessavedgamesconflictpolicy)
* [PlayServicesSavedGamesUIResult](savedgames#playservicessavedgamesuiresult)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_saved_games_show_saved_games_ui

Shows the system Saved Games UI overlay, letting the player pick an existing slot, create a
new one, or (optionally) delete a slot.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_saved_games_show_saved_games_ui(title, button_add, button_delete, max_results, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The title text to display on the overlay.|
|button_add|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to show a button for creating a new save slot.|
|button_delete|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to show a button for deleting a save slot.|
|max_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of existing save slots to list.|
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

Fires once, when the overlay is dismissed - whichever way the player closed it.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The overlay's outcome. `success` is `false` only if<br>launching the picker itself failed (`result` is then [PlayServicesSavedGamesUIResult](savedgames#playservicessavedgamesuiresult).Error).|
|result|[PlayServicesSavedGamesUIResult](savedgames#playservicessavedgamesuiresult)|Which way the overlay was closed.|
|metadata|[PlayServicesSnapshotMetadata](savedgames#playservicessnapshotmetadata)|The selected slot's metadata. Only present<br>when `result` is [PlayServicesSavedGamesUIResult](savedgames#playservicessavedgamesuiresult).Selected - open it with<br>[play_services_saved_games_open](savedgames#play_services_saved_games_open) using `metadata.unique_name`.|

<br>

**Example:**

```gml
play_services_saved_games_show_saved_games_ui("Load or create a save", true, true, 5,
    function(_status, _result, _metadata = undefined)
    {
        if (_result == PlayServicesSavedGamesUIResult.Selected)
            play_services_saved_games_open(_metadata.unique_name, false,
                PlayServicesSavedGamesConflictPolicy.MostRecentlyModified, open_callback);
    });
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_saved_games_commit_and_close

Writes data to a save slot and closes it, releasing the handle opened by
[play_services_saved_games_open](savedgames#play_services_saved_games_open).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_saved_games_commit_and_close(options, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[PlayServicesSavedGameCommitOptions](savedgames#playservicessavedgamecommitoptions)|The slot name, data, and metadata to<br>write. `options.name` must refer to a slot opened this session.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the commit completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated/[PlayServicesError](general#playserviceserror).ActivityNull, or
[PlayServicesError](general#playserviceserror).InvalidArgument if `options.name` doesn't refer to a slot opened this
session.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the commit completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The commit's outcome.|
|metadata|[PlayServicesSnapshotMetadata](savedgames#playservicessnapshotmetadata)|The committed slot's server-confirmed<br>metadata. Only present on success.|

<br>

**Example:**

```gml
var _options = new PlayServicesSavedGameCommitOptions();
_options.name = "slot_1";
_options.data = json_stringify(save_struct);
_options.desc = "Level 3, 00:12:34";
_options.played_time_millis = -1; // leave unchanged
_options.progress_value = -1;     // leave unchanged
_options.cover_image_path = "";   // leave unchanged

play_services_saved_games_commit_and_close(_options, function(_status, _metadata = undefined)
{
    if (_status.success)
        show_debug_message("Saved");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_saved_games_load

Loads the metadata for every save slot belonging to the signed-in player.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_saved_games_load(force_reload, callback)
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
|status|[PlayServicesResult](general#playservicesresult)|The load's outcome. `success` is `true` with an empty<br>`snapshots` array both for a genuinely empty account and for some documented offline edge cases in<br>Google's own API - if you need to tell "no saves" apart from "couldn't check", also verify<br>connectivity independently.|
|snapshots|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [PlayServicesSnapshotMetadata](savedgames#playservicessnapshotmetadata)|Every save slot's metadata. Empty on<br>failure or on a genuinely empty account.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_saved_games_open

Opens a save slot by name, creating it first if requested. On success, the slot is held open
until committed with [play_services_saved_games_commit_and_close](savedgames#play_services_saved_games_commit_and_close) or dropped with
[play_services_saved_games_delete](savedgames#play_services_saved_games_delete). Re-opening an already-open name safely replaces the
held handle.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_saved_games_open(name, create_if_not_found, conflict_policy, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the save slot.|
|create_if_not_found|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, creates the slot when it doesn't already exist instead<br>of failing.|
|conflict_policy|[PlayServicesSavedGamesConflictPolicy](savedgames#playservicessavedgamesconflictpolicy)|How to resolve a conflict if<br>this slot has divergent local/server data. Only [PlayServicesSavedGamesConflictPolicy](savedgames#playservicessavedgamesconflictpolicy).Manual<br>can ever produce an unresolved conflict in the callback - every other value auto-resolves on the<br>server, so pass `Manual` only when you're prepared to call<br>[play_services_saved_games_resolve_conflict](savedgames#play_services_saved_games_resolve_conflict) yourself.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the open completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the open completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The open's outcome.|
|info|[PlayServicesSnapshotOpenInfo](savedgames#playservicessnapshotopeninfo)|The opened slot, or the conflict to resolve.<br>Only present on success.|

<br>

**Example:**

```gml
play_services_saved_games_open("slot_1", true, PlayServicesSavedGamesConflictPolicy.MostRecentlyModified,
    function(_status, _info = undefined)
    {
        if (!_status.success) return;

        if (_info.is_conflict)
        {
            // Only reachable when conflict_policy was Manual.
            play_services_saved_games_resolve_conflict(_info.conflict_id, true, resolve_callback);
        }
        else
        {
            var _save = _info.data != "" ? json_parse(_info.data) : undefined;
        }
    });
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_saved_games_delete

Deletes a save slot. `name` must refer to a slot opened this session with
[play_services_saved_games_open](savedgames#play_services_saved_games_open).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_saved_games_delete(name, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the save slot.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the delete completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated/[PlayServicesError](general#playserviceserror).ActivityNull, or
[PlayServicesError](general#playserviceserror).InvalidArgument if `name` doesn't refer to a slot opened this session.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the delete completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The delete's outcome.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_saved_games_resolve_conflict

Resolves a conflict previously reported by [play_services_saved_games_open](savedgames#play_services_saved_games_open) (with
[PlayServicesSavedGamesConflictPolicy](savedgames#playservicessavedgamesconflictpolicy).Manual) by picking one side as the winner.
> [!NOTE]
>
>  Resolving a conflict can itself produce a fresh conflict, per Google's own API - always
> check `info.is_conflict` on the result and be prepared to call this function again with the new
> `conflict_id` rather than assuming one call always settles it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_saved_games_resolve_conflict(conflict_id, use_local, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|conflict_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The conflict ID from the triggering<br>[PlayServicesSnapshotOpenInfo](savedgames#playservicessnapshotopeninfo).|
|use_local|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|`true` to keep the local (device) side, `false` to keep the remote (server)<br>side.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the resolution completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated/[PlayServicesError](general#playserviceserror).ActivityNull, or
[PlayServicesError](general#playserviceserror).InvalidArgument if there is no pending conflict matching `use_local`.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the resolution completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The resolution's outcome.|
|info|[PlayServicesSnapshotOpenInfo](savedgames#playservicessnapshotopeninfo)|The resolved slot, or a fresh conflict to<br>resolve again (see the note above). Only present on success.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesSavedGamesConflictPolicy

How [play_services_saved_games_open](savedgames#play_services_saved_games_open) resolves a slot with divergent local/server
data. Every value except `Manual` auto-resolves on the server without ever surfacing a conflict.

These constants are referenced by the following functions:

* [play_services_saved_games_open](savedgames#play_services_saved_games_open)

<br>

|Member|Description|
|----|----|
|`Manual`|The game resolves the conflict itself via<br>[play_services_saved_games_resolve_conflict](savedgames#play_services_saved_games_resolve_conflict) - the only value that can produce an<br>unresolved conflict result.|
|`LongestPlaytime`|Keeps whichever side has the greater `played_time_millis`.|
|`LastKnownGood`|Keeps the last version the server confirmed as consistent.|
|`MostRecentlyModified`|Keeps whichever side has the more recent modification timestamp.|
|`HighestProgress`|Keeps whichever side has the greater `progress_value`.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesSavedGamesUIResult

How the [play_services_saved_games_show_saved_games_ui](savedgames#play_services_saved_games_show_saved_games_ui) overlay was closed.

These constants are referenced by the following functions:

* [play_services_saved_games_show_saved_games_ui](savedgames#play_services_saved_games_show_saved_games_ui)

<br>

|Member|Description|
|----|----|
|`Cancelled`|The player closed the overlay without selecting or creating a slot.|
|`Selected`|The player picked an existing slot - see the callback's `metadata` member.|
|`CreatedNew`|The player created a new slot via the overlay's add button.|
|`Error`|The overlay itself failed to launch.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesSavedGameCommitOptions

The metadata and content to write when committing a saved-game slot via
[play_services_saved_games_commit_and_close](savedgames#play_services_saved_games_commit_and_close).

This struct is referenced by the following functions:

* [play_services_saved_games_commit_and_close](savedgames#play_services_saved_games_commit_and_close)

<br>

|Member|Type|Description|
|----|----|----|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique identifier of the save slot. Must match a slot already opened this<br>session with [play_services_saved_games_open](savedgames#play_services_saved_games_open).|
|data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The save data to write, as a string (a JSON-encoded string is a common<br>choice for structured data).|
|desc|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The description to display for this save slot in the system Saved Games UI.<br>Leave empty to keep the slot's existing description unchanged.|
|played_time_millis|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total played time to record for this save, in milliseconds.<br>Pass a negative value to leave the slot's existing value unchanged.|
|progress_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The progress value to record for this save (an arbitrary,<br>developer-defined number used to compare saves, e.g. for conflict resolution heuristics). Pass a<br>negative value to leave the slot's existing value unchanged.|
|cover_image_path|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A local file path to an image to use as the slot's cover image<br>(e.g. a screenshot saved via `surface_save`). Leave empty to keep the slot's existing cover image.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesSnapshotMetadata

A saved-game slot's metadata, without its actual save data.

This struct is referenced by the following functions:

* [play_services_saved_games_show_saved_games_ui](savedgames#play_services_saved_games_show_saved_games_ui)
* [play_services_saved_games_commit_and_close](savedgames#play_services_saved_games_commit_and_close)
* [play_services_saved_games_load](savedgames#play_services_saved_games_load)

This struct is referenced by the following structs:

* [PlayServicesSnapshotOpenInfo](savedgames#playservicessnapshotopeninfo)

<br>

|Member|Type|Description|
|----|----|----|
|unique_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The slot's unique identifier.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The slot's description.|
|device_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the device that last wrote this slot, if known.|
|last_modified_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|When this slot was last modified, in milliseconds since<br>epoch.|
|played_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The total played time recorded for this slot, in milliseconds.|
|progress_value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The progress value recorded for this slot.|
|has_change_pending|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this slot has local changes not yet uploaded to the<br>server.|
|cover_image_uri|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A URI for the slot's cover image. Convert to a local path with<br>[play_services_uri_to_path](utilities#play_services_uri_to_path) before loading it as a sprite. Only present if a cover image<br>was set.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesSnapshotOpenInfo

The result of opening a saved-game slot. Exactly one of two field groups is populated,
selected by `is_conflict`: `snapshot_metadata`/`data` when the slot opened cleanly; `conflict_id`/
`snapshot_metadata_local`/`data_local`/`snapshot_metadata_remote`/`data_remote` when it opened into
a conflict that needs [play_services_saved_games_resolve_conflict](savedgames#play_services_saved_games_resolve_conflict). Only
[PlayServicesSavedGamesConflictPolicy](savedgames#playservicessavedgamesconflictpolicy).Manual can ever produce a conflict result - every
other policy value makes Google Play auto-resolve on the server, so this struct's conflict fields
only ever populate for callers using `Manual`.

This struct is referenced by the following functions:

* [play_services_saved_games_open](savedgames#play_services_saved_games_open)
* [play_services_saved_games_resolve_conflict](savedgames#play_services_saved_games_resolve_conflict)

<br>

|Member|Type|Description|
|----|----|----|
|is_conflict|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this open resulted in an unresolved conflict.|
|snapshot_metadata|[PlayServicesSnapshotMetadata](savedgames#playservicessnapshotmetadata)|The opened slot's metadata. Only<br>present when `!is_conflict`.|
|data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The opened slot's save data. Only present when `!is_conflict`.|
|conflict_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID to pass to<br>[play_services_saved_games_resolve_conflict](savedgames#play_services_saved_games_resolve_conflict). Only present when `is_conflict`.|
|snapshot_metadata_local|[PlayServicesSnapshotMetadata](savedgames#playservicessnapshotmetadata)|The local (device) side of<br>the conflict. Only present when `is_conflict`.|
|data_local|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The local side's save data. Only present when `is_conflict`.|
|snapshot_metadata_remote|[PlayServicesSnapshotMetadata](savedgames#playservicessnapshotmetadata)|The remote (server) side of<br>the conflict. Only present when `is_conflict`.|
|data_remote|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The remote side's save data. Only present when `is_conflict`.|

<br>


---
