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
[AST](https://stats.nba.com/help/glossary/#ast) | Assists | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[AST_PCT](https://stats.nba.com/help/glossary/#astpct) | Ratio of player assists to teammate field goals made| **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[AST_RATIO](https://stats.nba.com/help/glossary/#ast_ratio) | Assists per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[AST_TOV](https://stats.nba.com/help/glossary/#astto) | Ratio of assists to turnovers | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[BLK](https://stats.nba.com/help/glossary/#blk) | Blocks | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[BLKA](https://stats.nba.com/help/glossary/#blka) | Blocks against | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[CFGA](https://stats.nba.com/help/glossary/#cfga) | Contested field goal attempts | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[CFGM](https://stats.nba.com/help/glossary/#cfgm) | Contested field goals made | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[CFG_PCT](https://stats.nba.com/help/glossary/#cfgpct) | Contested field goal percentage | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
COMMENT | Free text field for notes | **boxscoreadvanced2/PlayerStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoreplayertrackv2/PlayerStats**
[DEF_RATING](https://stats.nba.com/help/glossary/#defrtg) | Points allowed per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[DFGA](https://stats.nba.com/help/glossary/#dfga) | Defended field goal attempts at rim | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[DFGM](https://stats.nba.com/help/glossary/#dfgm) | Defended field goals made at rim | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[DFG_PCT](https://stats.nba.com/help/glossary/#dfgpct) | Defended field goal percentage at rim | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[DIST](https://stats.nba.com/help/glossary/#dist_miles) | Distance traveled in miles | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[DRBC](https://stats.nba.com/help/glossary/#dreb_chances) | Defensive rebound chances | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[DREB_PCT](https://stats.nba.com/help/glossary/#drebpct) | Ratio of defensive rebounds to available defensive rebounds | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[EFG_PCT](https://stats.nba.com/help/glossary/#efgpct) | Weighted field goal percentage with 3-point field goals weighted 1.5 times 2-point field goals | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
E_DEF_RATING | |
E_NET_RATING | |
E_OFF_RATING | |
E_PACE | |
E_USG_PCT | |
[FG_PCT](https://stats.nba.com/help/glossary/#fgpct) | Field goal percentage | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[FTA_RATE](https://stats.nba.com/help/glossary/#fta_rate) | Ratio of free throw attempts to field goal attempts | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[FTAST](https://stats.nba.com/help/glossary/#ft_assists) | Free throw assists | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
GAME_ID | Unique game identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[MIN](https://stats.nba.com/help/glossary/#min) | Minutes played | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[NET_RATING](https://stats.nba.com/help/glossary/#netrtg) | Point differential per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[OFF_RATING](https://stats.nba.com/help/glossary/#offrtg) | Points scored per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[OPP_EFG_PCT](https://stats.nba.com/help/glossary/#opp_efgpct) | Opponent weighted field goal percentage with 3-point field goals weighted 1.5 times 2-point field goals | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[OPP_FTA_RATE](https://stats.nba.com/help/glossary/#opp_fta_rate) | Opponent ratio of free throw attempts to field goal attempts | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[OPP_OREB_PCT](https://stats.nba.com/help/glossary/#opp_orebpct_) | Opponent ratio of offensive rebounds to available offensive rebounds | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[OPP_PTS_2ND_CHANCE](https://stats.nba.com/help/glossary/#opp_2nd_pts) | Opponent second chance points | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[OPP_PTS_FB](https://stats.nba.com/help/glossary/#opp_fbps) | Opponent fast break points | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[OPP_PTS_OFF_TOV](https://stats.nba.com/help/glossary/#opp_pts_off_to) | Opponent points off turnovers | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[OPP_PTS_PT](https://stats.nba.com/help/glossary/#opp_pitp) | Opponent points in the paint | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[OPP_TOV_PCT](https://stats.nba.com/help/glossary/#tovpct) | Opponent ratio of turnovers to possessions | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[ORBC](https://stats.nba.com/help/glossary/#oreb_chances) | Offensive rebound chances | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[OREB_PCT](https://stats.nba.com/help/glossary/#orebpct) | Ratio of offensive rebounds to available offensive rebounds | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[PACE](https://stats.nba.com/help/glossary/#pace) | Possessions per 48 minutes | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[PASS](https://stats.nba.com/help/glossary/#pass) | Passes made or received | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[PF](https://stats.nba.com/help/glossary/#pf) | Personal fouls | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[PFD](https://stats.nba.com/help/glossary/#pfd) | Personal fouls drawn | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[PIE](https://stats.nba.com/help/glossary/#pie) | Player Impact Estimate | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
PLAYER_ID | Unique player identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoreplayertrackv2/PlayerStats**
PLAYER_NAME | Player first and last name | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoreplayertrackv2/PlayerStats**
[PTS_2ND_CHANCE](https://stats.nba.com/help/glossary/#2nd_pts) | Second chance points | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[PTS_FB](https://stats.nba.com/help/glossary/#fbps) | Fast break points | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[PTS_OFF_TOV](https://stats.nba.com/help/glossary/#pts_off_to) | Points off turnovers | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[PTS_PAINT](https://stats.nba.com/help/glossary/#pitp) | Points in the paint | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[RBC](https://stats.nba.com/help/glossary/#reb_chances) | Rebound chances | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[REB_PCT](https://stats.nba.com/help/glossary/#rebpct) | Ratio of rebounds to available rebounds | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[SAST](https://stats.nba.com/help/glossary/#sast) | Screen assists | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[SPD](https://stats.nba.com/help/glossary/#avg_speed) | Speed in MPH of all movement | **boxscoreplayertrackv2/PlayerStats**
START_POSITION | Starting position of player | **boxscoreadvanced2/PlayerStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoreplayertrackv2/PlayerStats**
[TCHS](https://stats.nba.com/help/glossary/#touches) | Touches | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
TEAM_ABBREVIATION | Abbreviated team identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
TEAM_CITY | Team city | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
TEAM_ID | Unique team identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
TEAM_NAME | Team name | **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/TeamStats**
[TM_TOV_PCT](https://stats.nba.com/help/glossary/#tovpct) | Ratio of turnovers to possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[TS_PCT](https://stats.nba.com/help/glossary/#tspct) | Shooting percentage accounting for free throws and three-point field goals | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
UFGA | Uncontested field goal attempts | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
UFGM | Uncontested field goals made | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
UFG_PCT | Uncontested field goal percentage | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[USG_PCT](https://stats.nba.com/help/glossary/#usgpct) | Ratio of plays used to possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
