<a id="top"></a>

# **Leaderboards**

Submitting and loading leaderboard scores, plus the system Leaderboards UI.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [play_services_leaderboard_show_all](leaderboards#play_services_leaderboard_show_all)
* [play_services_leaderboard_show](leaderboards#play_services_leaderboard_show)
* [play_services_leaderboard_submit_score](leaderboards#play_services_leaderboard_submit_score)
* [play_services_leaderboard_submit_score_with_tag](leaderboards#play_services_leaderboard_submit_score_with_tag)
* [play_services_leaderboard_load_player_centered_scores](leaderboards#play_services_leaderboard_load_player_centered_scores)
* [play_services_leaderboard_load_top_scores](leaderboards#play_services_leaderboard_load_top_scores)

## Structs

This module offers a collection of structs, which serve as custom data models for organizing and structuring data. Explore the provided structs to better understand the relationships between data elements and simplify your data manipulation tasks.

* [PlayServicesScoreSubmission](leaderboards#playservicesscoresubmission)
* [PlayServicesScoreReportInfo](leaderboards#playservicesscorereportinfo)
* [PlayServicesLeaderboardVariant](leaderboards#playservicesleaderboardvariant)
* [PlayServicesLeaderboard](leaderboards#playservicesleaderboard)
* [PlayServicesLeaderboardScore](leaderboards#playservicesleaderboardscore)

## Constants

This module includes a set of predefined constants that can be utilized for various purposes. Browse through the available constants to find values relevant to your needs and enhance the efficiency of your code.

* [PlayServicesLeaderboardTimeSpan](leaderboards#playservicesleaderboardtimespan)
* [PlayServicesLeaderboardCollection](leaderboards#playservicesleaderboardcollection)
* [PlayServicesLeaderboardScoreOrder](leaderboards#playservicesleaderboardscoreorder)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_leaderboard_show_all

Shows the system Leaderboards UI overlay, listing every leaderboard for this game.

<br>

**Syntax:**

> ```gml
> play_services_leaderboard_show_all()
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

# play_services_leaderboard_show

Shows the system Leaderboard UI overlay for a single leaderboard.

<br>

**Syntax:**

> ```gml
> play_services_leaderboard_show(leaderboard_id)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the leaderboard to show.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the UI was launched,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_leaderboard_submit_score

Submits a score to a leaderboard, evaluated against the daily/weekly/all-time buckets
simultaneously. Only the highest score per bucket is ever kept - submitting a lower score than the
player's existing best for a bucket has no effect on that bucket. Use
[play_services_leaderboard_submit_score_with_tag](leaderboards#play_services_leaderboard_submit_score_with_tag) to attach a tag to the submission.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_leaderboard_submit_score(leaderboard_id, score, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the leaderboard.|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The raw score to submit.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the submission completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the submission completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The submission's outcome.|
|report|[PlayServicesScoreReportInfo](leaderboards#playservicesscorereportinfo)|The per-time-span submission report. Only<br>present on success.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_leaderboard_submit_score_with_tag

Submits a score to a leaderboard with an attached tag, same as
[play_services_leaderboard_submit_score](leaderboards#play_services_leaderboard_submit_score) but stamping `score_tag` onto the winning entry
for later retrieval (e.g. to encode which game mode or character produced the score).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_leaderboard_submit_score_with_tag(leaderboard_id, score, score_tag, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the leaderboard.|
|score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The raw score to submit.|
|score_tag|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An arbitrary tag to associate with this score, up to 64 characters.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the submission completes.|

<br>

**Returns:**

> [PlayServicesError](general#playserviceserror)

[PlayServicesError](general#playserviceserror).Ok if the request was accepted,
[PlayServicesError](general#playserviceserror).NotAuthenticated or [PlayServicesError](general#playserviceserror).ActivityNull
otherwise.

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once, when the submission completes or fails.

|Key|Type|Description|
|----|----|----|
|status|[PlayServicesResult](general#playservicesresult)|The submission's outcome.|
|report|[PlayServicesScoreReportInfo](leaderboards#playservicesscorereportinfo)|The per-time-span submission report. Only<br>present on success.|

<br>

**Example:**

```gml
play_services_leaderboard_submit_score_with_tag(leaderboard_id, 12345, "archer",
    function(_status, _report = undefined)
    {
        if (_status.success && _report.all_time.new_best)
            show_debug_message("New all-time best!");
    });
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_leaderboard_load_player_centered_scores

Loads the page of scores centered on the signed-in player's own rank. If the player has no
score on this leaderboard, this loads the top page instead (same as
[play_services_leaderboard_load_top_scores](leaderboards#play_services_leaderboard_load_top_scores)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_leaderboard_load_player_centered_scores(leaderboard_id, span, leaderboard_collection, max_results, force_reload, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the leaderboard.|
|span|[PlayServicesLeaderboardTimeSpan](leaderboards#playservicesleaderboardtimespan)|Which time span to load scores for.|
|leaderboard_collection|[PlayServicesLeaderboardCollection](leaderboards#playservicesleaderboardcollection)|Which collection to load<br>scores for.|
|max_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of scores to return, clamped to the range<br>[[macros](general#macros).PLAY_SERVICES_MIN_PAGE_SIZE, [macros](general#macros).PLAY_SERVICES_MAX_LEADERBOARD_RESULTS].|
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
|leaderboard|[PlayServicesLeaderboard](leaderboards#playservicesleaderboard)|The leaderboard's own metadata. Only present<br>on success.|
|scores|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [PlayServicesLeaderboardScore](leaderboards#playservicesleaderboardscore)|The loaded page of scores. Empty on<br>failure.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_services_leaderboard_load_top_scores

Loads the top-ranked page of scores for a leaderboard.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_services_leaderboard_load_top_scores(leaderboard_id, span, leaderboard_collection, max_results, force_reload, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the leaderboard.|
|span|[PlayServicesLeaderboardTimeSpan](leaderboards#playservicesleaderboardtimespan)|Which time span to load scores for.|
|leaderboard_collection|[PlayServicesLeaderboardCollection](leaderboards#playservicesleaderboardcollection)|Which collection to load<br>scores for.|
|max_results|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of scores to return, clamped to the range<br>[[macros](general#macros).PLAY_SERVICES_MIN_PAGE_SIZE, [macros](general#macros).PLAY_SERVICES_MAX_LEADERBOARD_RESULTS].|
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
|leaderboard|[PlayServicesLeaderboard](leaderboards#playservicesleaderboard)|The leaderboard's own metadata. Only present<br>on success.|
|scores|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [PlayServicesLeaderboardScore](leaderboards#playservicesleaderboardscore)|The loaded page of scores. Empty on<br>failure.|

<br>

**Example:**

```gml
play_services_leaderboard_load_top_scores(leaderboard_id, PlayServicesLeaderboardTimeSpan.AllTime,
    PlayServicesLeaderboardCollection.Public, PLAY_SERVICES_MAX_LEADERBOARD_RESULTS, false,
    function(_status, _leaderboard = undefined, _scores = [])
    {
        if (!_status.success) return;

        for (var i = 0; i < array_length(_scores); i++)
            show_debug_message($"#{_scores[i].display_rank}: {_scores[i].display_score}");
    });
```

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesLeaderboardTimeSpan

The time span a leaderboard variant covers.

These constants are referenced by the following functions:

* [play_services_leaderboard_load_player_centered_scores](leaderboards#play_services_leaderboard_load_player_centered_scores)
* [play_services_leaderboard_load_top_scores](leaderboards#play_services_leaderboard_load_top_scores)

These constants are referenced by the following structs:

* [PlayServicesLeaderboardVariant](leaderboards#playservicesleaderboardvariant)

<br>

|Member|Description|
|----|----|
|`Daily`|Scores for the current day. Resets daily at 11:59 PM Pacific time.|
|`Weekly`|Scores for the current week. Resets weekly, Sunday 11:59 PM Pacific time.|
|`AllTime`|All scores ever submitted. Never resets.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesLeaderboardCollection

Which set of players a leaderboard variant's scores are drawn from.

These constants are referenced by the following functions:

* [play_services_leaderboard_load_player_centered_scores](leaderboards#play_services_leaderboard_load_player_centered_scores)
* [play_services_leaderboard_load_top_scores](leaderboards#play_services_leaderboard_load_top_scores)

These constants are referenced by the following structs:

* [PlayServicesLeaderboardVariant](leaderboards#playservicesleaderboardvariant)

<br>

|Member|Description|
|----|----|
|`Public`|Scores from every player sharing their gameplay activity publicly.|
|`Friends`|Scores from players in the signed-in player's friends list (see [Friends](friends)).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesLeaderboardScoreOrder

How raw scores are ranked on a leaderboard.

These constants are referenced by the following structs:

* [PlayServicesLeaderboard](leaderboards#playservicesleaderboard)

<br>

|Member|Description|
|----|----|
|`SmallerIsBetter`|A lower raw score ranks higher (e.g. a completion-time leaderboard).|
|`LargerIsBetter`|A higher raw score ranks higher (e.g. a points leaderboard).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesScoreSubmission

The outcome of a score submission for a single time-span bucket (daily/weekly/all-time).

This struct is referenced by the following structs:

* [PlayServicesScoreReportInfo](leaderboards#playservicesscorereportinfo)

<br>

|Member|Type|Description|
|----|----|----|
|raw_score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The raw score value that ended up on the leaderboard for this time span<br>(the submitted score, unless a better one already existed).|
|formatted_score|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`raw_score` formatted for display, per the leaderboard's<br>configured format.|
|score_tag|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The tag associated with the winning score, if one was submitted with<br>it.|
|new_best|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the submitted score is a new best for this time span.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesLeaderboardVariant

One collection/time-span combination of a leaderboard.

This struct is referenced by the following structs:

* [PlayServicesLeaderboard](leaderboards#playservicesleaderboard)

<br>

|Member|Type|Description|
|----|----|----|
|collection|[PlayServicesLeaderboardCollection](leaderboards#playservicesleaderboardcollection)|Which collection this variant covers.|
|time_span|[PlayServicesLeaderboardTimeSpan](leaderboards#playservicesleaderboardtimespan)|Which time span this variant covers.|
|has_player_info|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this variant includes the signed-in player's own rank/score,<br>even outside the returned page (see [PlayServicesLeaderboardScore](leaderboards#playservicesleaderboardscore).score_holder).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesLeaderboardScore

A single ranked entry on a leaderboard page.

This struct is referenced by the following functions:

* [play_services_leaderboard_load_player_centered_scores](leaderboards#play_services_leaderboard_load_player_centered_scores)
* [play_services_leaderboard_load_top_scores](leaderboards#play_services_leaderboard_load_top_scores)

<br>

|Member|Type|Description|
|----|----|----|
|display_rank|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The rank, formatted for display (localized/formatted per the<br>leaderboard's configuration).|
|display_score|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The score, formatted for display.|
|raw_score|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The raw score value.|
|score_tag|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The tag submitted alongside this score, if any.|
|timestamp_millis|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|When this score was submitted, in milliseconds since epoch.|
|score_holder|[PlayServicesPlayerInfo](player#playservicesplayerinfo)|The player who holds this score. Only<br>present when the requested variant has `has_player_info` set (see<br>[PlayServicesLeaderboardVariant](leaderboards#playservicesleaderboardvariant)).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesScoreReportInfo

The result of a score submission, broken down per time-span bucket - a single submitted score
is evaluated against all three simultaneously.

This struct is referenced by the following functions:

* [play_services_leaderboard_submit_score](leaderboards#play_services_leaderboard_submit_score)
* [play_services_leaderboard_submit_score_with_tag](leaderboards#play_services_leaderboard_submit_score_with_tag)

<br>

|Member|Type|Description|
|----|----|----|
|daily|[PlayServicesScoreSubmission](leaderboards#playservicesscoresubmission)|The daily bucket's outcome.|
|weekly|[PlayServicesScoreSubmission](leaderboards#playservicesscoresubmission)|The weekly bucket's outcome.|
|all_time|[PlayServicesScoreSubmission](leaderboards#playservicesscoresubmission)|The all-time bucket's outcome.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# PlayServicesLeaderboard

A leaderboard's own metadata, returned alongside a page of scores.

This struct is referenced by the following functions:

* [play_services_leaderboard_load_player_centered_scores](leaderboards#play_services_leaderboard_load_player_centered_scores)
* [play_services_leaderboard_load_top_scores](leaderboards#play_services_leaderboard_load_top_scores)

<br>

|Member|Type|Description|
|----|----|----|
|leaderboard_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The leaderboard's unique ID.|
|display_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The leaderboard's display name.|
|score_order|[PlayServicesLeaderboardScoreOrder](leaderboards#playservicesleaderboardscoreorder)|Whether smaller or larger raw scores<br>rank better on this leaderboard.|
|variants|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [PlayServicesLeaderboardVariant](leaderboards#playservicesleaderboardvariant)|Every collection/time-span variant<br>this leaderboard supports.|

<br>


---
