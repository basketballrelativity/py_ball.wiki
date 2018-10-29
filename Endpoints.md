This page contains documentation for all mapped endpoints and parameters.

## BoxScore

This section details all endpoints accessible via the `BoxScore` class in [boxscore.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/boxscore.py). Endpoints available include:

**Endpoint** | **Base URL** | **Description**
--- | --- | ---
boxscoreadvancedv2 | http://stats.nba.com/stats/boxscoreadvancedv2/ | Game boxscore containing several advanced statistics
boxscorefourfactorsv2 | http://stats.nba.com/stats/boxscorefourfactorsv2/ | Game boxscore containing statistics related to the Four Factors, for team and opponent
boxscoremiscv2 | http://stats.nba.com/stats/boxscoremiscv2/ | Game boxscore containing points scored by type of change (paint, fastbreak, etc.) for team and opponent
boxscoreplayertrackv2 | http://stats.nba.com/stats/boxscoreplayertrackv2/ | Game boxscore containing aggregated player tracking statistics
boxscorescoringv2 | http://stats.nba.com/stats/boxscorescoringv2/ | Game boxscore containing percentage scoring statistics broken down by shot type.
boxscoresummaryv2 | http://stats.nba.com/stats/boxscoresummaryv2/ | Game boxscore containing a summary of a particular matchup (including game metadata and results)
boxscoretraditionalv2 | http://stats.nba.com/stats/boxscoretraditionalv2/ | Game boxscore containing basic statistics
boxscoreusagev2 | http://stats.nba.com/stats/boxscoreusagev2/ | Game boxscore containing usage statistics and percentage

#### Parameters

The `BoxScore` endpoints all share the same parameters:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
GameID | game_id | 10-digit string that represents a unique game. The format is two leading zeroes, followed by a season indicator number ('1' for preseason, '2' for regular season, '4' for the post-season), then the trailing digits of the season in which the game took place (e.g. '17' for the 2017-18 season). The following 5 digits increment from '00001' in order as the season progresses. For example, '0021600001' is the **game_id** of the first game of the 2016-17 NBA regular season. | | Yes
EndPeriod | end_period | String of an integer that corresponds to the period for which the boxscore ends (Overtime increments logically, e.g. '5' is the first overtime period). | String of positive integer | Yes
EndRange | end_range | String of an integer that corresponds to the tenths of seconds that have elapsed in the game for which the boxscore begins. Valid when **range_type** ='2'. | String of 0 or positive integer | Yes
StartPeriod | start_period | String of an integer that corresponds to the period for which the boxscore begins. | String of positive integer | Yes
StartRange | start_range | String of an integer that corresponds to the tenths of seconds that have elapsed in the game for which the boxscore begins. Valid when **range_type** ='2'. | String of 0 or positive integer | Yes
RangeType | range_type | **range_type** controls the type of boxscore that is returned. If using the **start_period** and **end_period** parameters, **range_type** should have a value of '0' (DNP players included) or '1' (DNP players excluded). With a **range_type** value of '2', the **start_range** and **end_range** values can be used to return a boxscore from a customized subset of the given game. | '0', '1', '2' | Yes

### Features

Column | Definition | Endpoint/Table
--- | --- | ---
AST_PCT | |
AST_RATIO | |
AST_TOV | |
COMMENT | |
DEF_RATING | |
DREB_PCT | |
EFG_PCT | |
E_DEF_RATING | |
E_NET_RATING | |
E_OFF_RATING | |
E_PACE | |
E_USG_PCT | |
GAME_ID | |
MIN | |
NET_RATING | |
OFF_RATING | |
OREB_PCT | |
PACE | |
PIE | |
PLAYER_ID | |
PLAYER_NAME | |
REB_PCT | |
START_POSITION | |
TEAM_ABBREVIATION | |
TEAM_CITY | |
TEAM_ID | |
TM_TOV_PCT | |
TS_PCT | |
USG_PCT | |
