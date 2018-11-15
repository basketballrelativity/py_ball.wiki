This section details all endpoints accessible via the `PlayByPlay` class in [playbyplay.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/playbyplay.py). Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
playbyplay | Game play-by-play with basic fields, such as play desscription, score, margin, period, and game time | PlayByPlay, AvailableVideo
playbyplayv2 | Game play-by-play with the basic fields above, as well as player information of those involved in the play | PlayByPlay, AvailableVideo

## Parameters

The `BoxScore` endpoints all share the same parameters:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
GameID | game_id | 10-digit string that represents a unique game. The format is two leading zeroes, followed by a season indicator number ('1' for preseason, '2' for regular season, '4' for the post-season), then the trailing digits of the season in which the game took place (e.g. '17' for the 2017-18 season). The following 5 digits increment from '00001' in order as the season progresses. For example, '0021600001' is the **game_id** of the first game of the 2016-17 NBA regular season. | | Yes
EndPeriod | end_period | String of an integer that corresponds to the period for which the boxscore ends (Overtime increments logically, e.g. '5' is the first overtime period). | String of positive integer | Yes
StartPeriod | start_period | String of an integer that corresponds to the period for which the boxscore begins. | String of positive integer | Yes

## Features

The following table contains features returned in each table from all endpoints:

Column | Definition | Endpoint/Table
--- | --- | ---
EVENTMSGACTIONTYPE | | **playbyplay/PlayByPlay**
EVENTMSGTYPE | | **playbyplay/PlayByPlay**
EVENTNUM | | **playbyplay/PlayByPlay**
GAME_ID | | **playbyplay/PlayByPlay**
HOMEDESCRIPTION | | **playbyplay/PlayByPlay**
NEUTRALDESCRIPTION | | **playbyplay/PlayByPlay**
PCTIMESTRING | | **playbyplay/PlayByPlay**
PERIOD | | **playbyplay/PlayByPlay**
SCORE | | **playbyplay/PlayByPlay**
SCOREMARGIN | | **playbyplay/PlayByPlay**
VISITORDESCRIPTION | | **playbyplay/PlayByPlay**
WCTIMESTRING | | **playbyplay/PlayByPlay**
