This section details all endpoints accessible via the `BoxScore` class in [boxscore.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/boxscore.py). Endpoints available include:

**Endpoint** | **Description**
--- | ---
boxscoreadvancedv2 | Game boxscore containing several advanced statistics
boxscorefourfactorsv2 | Game boxscore containing statistics related to the Four Factors, for team and opponent
boxscoremiscv2 | Game boxscore containing points scored by type of change (paint, fastbreak, etc.) for team and opponent
boxscoreplayertrackv2 | Game boxscore containing aggregated player tracking statistics
boxscorescoringv2 | Game boxscore containing percentage scoring statistics broken down by shot type.
boxscoresummaryv2 | Game boxscore containing a summary of a particular matchup (including game metadata and results)
boxscoretraditionalv2 | Game boxscore containing basic statistics
boxscoreusagev2 | Game boxscore containing usage statistics and percentage

## Parameters

The `BoxScore` endpoints all share the same parameters:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
GameID | game_id | 10-digit string that represents a unique game. The format is two leading zeroes, followed by a season indicator number ('1' for preseason, '2' for regular season, '4' for the post-season), then the trailing digits of the season in which the game took place (e.g. '17' for the 2017-18 season). The following 5 digits increment from '00001' in order as the season progresses. For example, '0021600001' is the **game_id** of the first game of the 2016-17 NBA regular season. | | Yes
EndPeriod | end_period | String of an integer that corresponds to the period for which the boxscore ends (Overtime increments logically, e.g. '5' is the first overtime period). | String of positive integer | Yes
EndRange | end_range | String of an integer that corresponds to the tenths of seconds that have elapsed in the game for which the boxscore begins. Valid when **range_type** ='2'. | String of 0 or positive integer | Yes
StartPeriod | start_period | String of an integer that corresponds to the period for which the boxscore begins. | String of positive integer | Yes
StartRange | start_range | String of an integer that corresponds to the tenths of seconds that have elapsed in the game for which the boxscore begins. Valid when **range_type** ='2'. | String of 0 or positive integer | Yes
RangeType | range_type | **range_type** controls the type of boxscore that is returned. If using the **start_period** and **end_period** parameters, **range_type** should have a value of '0' (DNP players included) or '1' (DNP players excluded). With a **range_type** value of '2', the **start_range** and **end_range** values can be used to return a boxscore from a customized subset of the given game. | '0', '1', '2' | Yes

## Features

The following table contains features returned in each table from all endpoints:

Column | Definition | Endpoint/Table
--- | --- | ---
[AST_PCT](https://stats.nba.com/help/glossary/#astpct) | Ratio of player assists to teammate field goals made| **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[AST_RATIO](https://stats.nba.com/help/glossary/#ast_ratio) | Assists per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[AST_TOV](https://stats.nba.com/help/glossary/#astto) | Ratio of assists to turnovers | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
COMMENT | Free text field for notes | **boxscoreadvanced2/PlayerStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**
[DEF_RATING](https://stats.nba.com/help/glossary/#defrtg) | Points allowed per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[DREB_PCT](https://stats.nba.com/help/glossary/#drebpct) | Ratio of defensive rebounds to available defensive rebounds | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[EFG_PCT](https://stats.nba.com/help/glossary/#efgpct) | Weighted field goal percentage with 3-point field goals weighted 1.5 times 2-point field goals | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
E_DEF_RATING | |
E_NET_RATING | |
E_OFF_RATING | |
E_PACE | |
E_USG_PCT | |
[FTA_RATE](https://stats.nba.com/help/glossary/#fta_rate) | Ratio of free throw attempts to field goal attempts | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
GAME_ID | Unique game identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[MIN](https://stats.nba.com/help/glossary/#min) | Minutes played | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[NET_RATING](https://stats.nba.com/help/glossary/#netrtg) | Point differential per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[OFF_RATING](https://stats.nba.com/help/glossary/#offrtg) | Points scored per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[OPP_EFG_PCT](https://stats.nba.com/help/glossary/#opp_efgpct) | Opponent weighted field goal percentage with 3-point field goals weighted 1.5 times 2-point field goals | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[OPP_FTA_RATE](https://stats.nba.com/help/glossary/#opp_fta_rate) | Opponent ratio of free throw attempts to field goal attempts | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[OPP_OREB_PCT](https://stats.nba.com/help/glossary/#opp_orebpct_) | Opponent ratio of offensive rebounds to available offensive rebounds | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[OPP_TOV_PCT](https://stats.nba.com/help/glossary/#tovpct) | Opponent ratio of turnovers to possessions | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[OREB_PCT](https://stats.nba.com/help/glossary/#orebpct) | Ratio of offensive rebounds to available offensive rebounds | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[PACE](https://stats.nba.com/help/glossary/#pace) | Possessions per 48 minutes | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[PIE](https://stats.nba.com/help/glossary/#pie) | Player Impact Estimate | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
PLAYER_ID | Unique player identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**
PLAYER_NAME | Player first and last name | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**
[REB_PCT](https://stats.nba.com/help/glossary/#rebpct) | Ratio of rebounds to available rebounds | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
START_POSITION | Starting position of player | **boxscoreadvanced2/PlayerStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**
TEAM_ABBREVIATION | Abbreviated team identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
TEAM_CITY | Team city | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
TEAM_ID | Unique team identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
TEAM_NAME | Team name | **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[TM_TOV_PCT](https://stats.nba.com/help/glossary/#tovpct) | Ratio of turnovers to possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[TS_PCT](https://stats.nba.com/help/glossary/#tspct) | Shooting percentage accounting for free throws and three-point field goals | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[USG_PCT](https://stats.nba.com/help/glossary/#usgpct) | Ratio of plays used to possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
