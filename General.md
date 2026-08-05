<a id="top"></a>

# **General**

Availability, sign-in/authentication, and server-side access - plus the shared
[PlayServicesResult](general#playservicesresult) envelope and [PlayServicesError](general#playserviceserror) codes every other module's
functions use.

## Functions

Availability and authentication.

* [play_services_is_available](general#play_services_is_available)
* [play_services_sign_in](general#play_services_sign_in)
* [play_services_is_authenticated](general#play_services_is_authenticated)
* [play_services_request_server_side_access](general#play_services_request_server_side_access)

## Structs

The shared result envelope used across every module.

* [PlayServicesResult](general#playservicesresult)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [PlayServicesError](general#playserviceserror)
* [macros](general#macros)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_is_available

Checks whether Google Play Services is installed and up to date on the current device. Call
this before using any other function in this extension.

<br>

**Syntax:**

> ```gml
> play_services_is_available()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

`true` if Google Play Services is available.

<br>

**Example:**

```gml
if (play_services_is_available())
    play_services_sign_in(sign_in_callback);
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_sign_in

Manually requests that the game sign in with Play Games Services.
> [!NOTE]
>
>  A sign-in attempt is made automatically when the game starts. Games only need to call this
> manually if the automatic sign-in attempt failed, or to re-prompt after a manual sign-out.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_sign_in(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the sign-in attempt completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).ActivityNull otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the sign-in attempt completes.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The sign-in request's outcome. Note `status.success` can<br>be `true` even when `is_authenticated` is `false` - the request itself completed, but the player<br>chose not to authenticate.|
|is_authenticated|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the player is authenticated after this attempt.|

<br>

**Example:**

```gml
play_services_sign_in(function(_status, _is_authenticated)
{
    if (_status.success && _is_authenticated)
        show_debug_message("Signed in to Google Play Games");
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_is_authenticated

Queries Google Play Games Services for the current sign-in/authentication status.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_is_authenticated(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the query completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).ActivityNull otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the query completes.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The query's outcome.|
|is_authenticated|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the player is currently authenticated.|

<br>

**Example:**

```gml
play_services_is_authenticated(function(_status, _is_authenticated)
{
    if (_status.success && !_is_authenticated)
        play_services_sign_in(sign_in_callback);
});
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_request_server_side_access

Requests server-side access to Play Games Services for the currently signed-in player -
necessary for a game backend that needs to authenticate the player independently. Returns an
authorization code your server can exchange for an access token (and, if `force_refresh_token` is
`true`, a refresh token as well).

A refresh token lets your server keep requesting new access tokens while the player isn't actively
playing; refresh tokens are only issued for players who have auto sign-in enabled.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_request_server_side_access(server_client_id, force_refresh_token, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|server_client_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The OAuth 2.0 web client ID of the server that performs the<br>authorization code exchange.|
|force_refresh_token|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to also request a refresh token when the authorization<br>code is exchanged.|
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
|auth_code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The authorization code, to be exchanged by your server. Only present<br>on success.|

<br>

**Example:**

```gml
play_services_request_server_side_access("your-server-client-id.apps.googleusercontent.com", false,
    function(_status, _auth_code = undefined)
    {
        if (_status.success)
        {
            // send _auth_code to your backend to exchange for an access token
        }
    });
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesError

The synchronous pre-flight return code every `play_services_*` function reports before the
underlying Google Play Games call is ever attempted. `Ok` means the call was accepted and, for
functions that take a `callback`, that callback will fire once the real async result is known;
anything else means the callback never fires at all for that invocation.

These constants are referenced by the following functions:

* [play_services_achievements_show](achievements#play_services_achievements_show)
* [play_services_achievements_increment](achievements#play_services_achievements_increment)
* [play_services_achievements_reveal](achievements#play_services_achievements_reveal)
* [play_services_achievements_set_steps](achievements#play_services_achievements_set_steps)
* [play_services_achievements_unlock](achievements#play_services_achievements_unlock)
* [play_services_achievements_get_status](achievements#play_services_achievements_get_status)
* [play_services_sign_in](general#play_services_sign_in)
* [play_services_is_authenticated](general#play_services_is_authenticated)
* [play_services_request_server_side_access](general#play_services_request_server_side_access)
* [play_services_player_current](player#play_services_player_current)
* [play_services_player_current_id](player#play_services_player_current_id)
* [play_services_player_stats_load](player#play_services_player_stats_load)
* [play_services_player_load](player#play_services_player_load)
* [play_services_friends_load](friends#play_services_friends_load)
* [play_services_friends_load_more](friends#play_services_friends_load_more)
* [play_services_friends_load_with_consent](friends#play_services_friends_load_with_consent)
* [play_services_player_profile_show](friends#play_services_player_profile_show)
* [play_services_player_search_show](friends#play_services_player_search_show)
* [play_services_leaderboard_show_all](leaderboards#play_services_leaderboard_show_all)
* [play_services_leaderboard_show](leaderboards#play_services_leaderboard_show)
* [play_services_leaderboard_submit_score](leaderboards#play_services_leaderboard_submit_score)
* [play_services_leaderboard_submit_score_with_tag](leaderboards#play_services_leaderboard_submit_score_with_tag)
* [play_services_leaderboard_load_player_centered_scores](leaderboards#play_services_leaderboard_load_player_centered_scores)
* [play_services_leaderboard_load_top_scores](leaderboards#play_services_leaderboard_load_top_scores)
* [play_services_uri_to_path](utilities#play_services_uri_to_path)
* [play_services_saved_games_show_saved_games_ui](savedgames#play_services_saved_games_show_saved_games_ui)
* [play_services_saved_games_commit_and_close](savedgames#play_services_saved_games_commit_and_close)
* [play_services_saved_games_load](savedgames#play_services_saved_games_load)
* [play_services_saved_games_open](savedgames#play_services_saved_games_open)
* [play_services_saved_games_delete](savedgames#play_services_saved_games_delete)
* [play_services_saved_games_resolve_conflict](savedgames#play_services_saved_games_resolve_conflict)

<br>

|Member|Description|
|----|----|
|`Ok`|The call was accepted.|
|`NotAuthenticated`|The player is not authenticated. Call [play_services_sign_in](general#play_services_sign_in) or<br>[play_services_is_authenticated](general#play_services_is_authenticated) first.|
|`ActivityNull`|The game's activity is not available yet (too early in the app lifecycle).|
|`InvalidArgument`|An argument was invalid for the current state (e.g. a saved-game slot name<br>that hasn't been opened, or a friends page requested before the first page was loaded).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# macros

Shared limits enforced by the Google Play Games Services API. Values outside these ranges are
silently clamped (with a logcat warning), not rejected.

<br>

|Member|Description|
|----|----|
|`PLAY_SERVICES_MAX_FRIENDS_PAGE_SIZE`|(value: '25')|
|`PLAY_SERVICES_MAX_LEADERBOARD_RESULTS`|(value: '25')|
|`PLAY_SERVICES_MIN_PAGE_SIZE`|(value: '1')|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesResult

The uniform success/failure envelope delivered as the first argument to every async callback
in this extension. The real payload (if any) always rides as further, separate positional arguments
to `callback.call(status, data...)` - never bundled into this struct.

This struct is referenced by the following functions:

* [play_services_achievements_increment](achievements#play_services_achievements_increment)
* [play_services_achievements_reveal](achievements#play_services_achievements_reveal)
* [play_services_achievements_set_steps](achievements#play_services_achievements_set_steps)
* [play_services_achievements_unlock](achievements#play_services_achievements_unlock)
* [play_services_achievements_get_status](achievements#play_services_achievements_get_status)
* [play_services_sign_in](general#play_services_sign_in)
* [play_services_is_authenticated](general#play_services_is_authenticated)
* [play_services_request_server_side_access](general#play_services_request_server_side_access)
* [play_services_player_current](player#play_services_player_current)
* [play_services_player_current_id](player#play_services_player_current_id)
* [play_services_player_stats_load](player#play_services_player_stats_load)
* [play_services_player_load](player#play_services_player_load)
* [play_services_friends_load](friends#play_services_friends_load)
* [play_services_friends_load_more](friends#play_services_friends_load_more)
* [play_services_friends_load_with_consent](friends#play_services_friends_load_with_consent)
* [play_services_player_search_show](friends#play_services_player_search_show)
* [play_services_leaderboard_submit_score](leaderboards#play_services_leaderboard_submit_score)
* [play_services_leaderboard_submit_score_with_tag](leaderboards#play_services_leaderboard_submit_score_with_tag)
* [play_services_leaderboard_load_player_centered_scores](leaderboards#play_services_leaderboard_load_player_centered_scores)
* [play_services_leaderboard_load_top_scores](leaderboards#play_services_leaderboard_load_top_scores)
* [play_services_uri_to_path](utilities#play_services_uri_to_path)
* [play_services_saved_games_show_saved_games_ui](savedgames#play_services_saved_games_show_saved_games_ui)
* [play_services_saved_games_commit_and_close](savedgames#play_services_saved_games_commit_and_close)
* [play_services_saved_games_load](savedgames#play_services_saved_games_load)
* [play_services_saved_games_open](savedgames#play_services_saved_games_open)
* [play_services_saved_games_delete](savedgames#play_services_saved_games_delete)
* [play_services_saved_games_resolve_conflict](savedgames#play_services_saved_games_resolve_conflict)

<br>

|Member|Type|Description|
|----|----|----|
|success|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the operation succeeded.|
|error|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message on failure; an empty string on success.|

<br>


---
