This section details all endpoints accessible via the `BoxScore` class in [boxscore.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/boxscore.py). Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
boxscoreadvancedv2 | Game boxscore containing several advanced statistics | PlayerStats, TeamStats
boxscorefourfactorsv2 | Game boxscore containing statistics related to the Four Factors, for team and opponent | sqlPlayersFourFactors, sqlTeamsFourFactors
boxscoremiscv2 | Game boxscore containing points scored by type of change (paint, fastbreak, etc.) for team and opponent | sqlPlayersMisc, sqlTeamsMisc
boxscoreplayertrackv2 | Game boxscore containing aggregated player tracking statistics | PlayerStats, TeamStats
boxscorescoringv2 | Game boxscore containing percentage scoring statistics broken down by shot type | sqlPlayersScoring, sqlTeamsScoring
boxscoresummaryv2 | Game boxscore containing a summary of a particular matchup (including game metadata and results) | GameSummary, OtherStats, Officials, InactivePlayers, GameInfo, LineScore, LastMeeting, SeasonSeries, AvailableVideo
boxscoretraditionalv2 | Game boxscore containing basic statistics | PlayerStats, TeamStats, TeamStarterBenchStats
boxscoreusagev2 | Game boxscore containing usage statistics and percentage | sqlPlayersUsage, sqlTeamsUsage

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
[AST](https://stats.nba.com/help/glossary/#ast) | Assists | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**, **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[AST_PCT](https://stats.nba.com/help/glossary/#astpct) | Ratio of player assists to teammate field goals made | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[AST_RATIO](https://stats.nba.com/help/glossary/#ast_ratio) | Assists per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[AST_TOV](https://stats.nba.com/help/glossary/#astto) | Ratio of assists to turnovers | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
ATTENDANCE | Official game attendance | **boxscoresummaryv2/GameInfo**
[BLK](https://stats.nba.com/help/glossary/#blk) | Blocks | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[BLKA](https://stats.nba.com/help/glossary/#blka) | Blocks against | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[CFGA](https://stats.nba.com/help/glossary/#cfga) | Contested field goal attempts | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[CFGM](https://stats.nba.com/help/glossary/#cfgm) | Contested field goals made | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[CFG_PCT](https://stats.nba.com/help/glossary/#cfgpct) | Contested field goal percentage | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
COMMENT | Free text field for notes | **boxscoreadvanced2/PlayerStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscorescoringv2/sqlPlayersScoring**, **boxscoretraditionalv2/PlayerStats**, **boxscoreusagev2/sqlPlayersUsage**
[DEF_RATING](https://stats.nba.com/help/glossary/#defrtg) | Points allowed per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[DFGA](https://stats.nba.com/help/glossary/#dfga) | Defended field goal attempts at rim | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[DFGM](https://stats.nba.com/help/glossary/#dfgm) | Defended field goals made at rim | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[DFG_PCT](https://stats.nba.com/help/glossary/#dfgpct) | Defended field goal percentage at rim | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[DIST](https://stats.nba.com/help/glossary/#dist_miles) | Distance traveled in miles | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[DRBC](https://stats.nba.com/help/glossary/#dreb_chances) | Defensive rebound chances | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[DREB](https://stats.nba.com/help/glossary/#dreb) | Defensive rebounds | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[DREB_PCT](https://stats.nba.com/help/glossary/#drebpct) | Ratio of defensive rebounds to available defensive rebounds | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[EFG_PCT](https://stats.nba.com/help/glossary/#efgpct) | Weighted field goal percentage with 3-point field goals weighted 1.5 times 2-point field goals | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
E_DEF_RATING | | **boxscoreadvancedv2/PlayerStats**, **boxscoreadvancedv2/TeamStats**
E_NET_RATING | | **boxscoreadvancedv2/PlayerStats**, **boxscoreadvancedv2/TeamStats**
E_OFF_RATING | | **boxscoreadvancedv2/PlayerStats**, **boxscoreadvancedv2/TeamStats**
E_PACE | | **boxscoreadvancedv2/PlayerStats**, **boxscoreadvancedv2/TeamStats**
E_USG_PCT | | **boxscoreadvancedv2/PlayerStats**, **boxscoreadvancedv2/TeamStats**
FIRST_NAME | First name | **boxscoresummaryv2/Officials**, **boxscoresummaryv2/InactivePlayers**
[FG_PCT](https://stats.nba.com/help/glossary/#fgpct) | Field goal percentage | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[FG3A](https://stats.nba.com/help/glossary/#3pa) | Attempted three-point field goals | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[FG3M](https://stats.nba.com/help/glossary/#3pm) | Made three-point field goals | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[FG3_PCT](https://stats.nba.com/help/glossary/#3ppct) | Three-point field goal percentage | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[FGA](https://stats.nba.com/help/glossary/#fga) | Attempted field goals | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[FGM](https://stats.nba.com/help/glossary/#fgm) | Made field goals | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[FG_PCT](https://stats.nba.com/help/glossary/#fgpct) | Field goal percentage | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[FTA](https://stats.nba.com/help/glossary/#fta) | Attempted free throws | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[FTM](https://stats.nba.com/help/glossary/#ftm) | Made free throws | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[FT_PCT](https://stats.nba.com/help/glossary/#ftpct) | Free throw percentage | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[FTA_RATE](https://stats.nba.com/help/glossary/#fta_rate) | Ratio of free throw attempts to field goal attempts | **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[FTAST](https://stats.nba.com/help/glossary/#ft_assists) | Free throw assists | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
GAME_DATE | Game date in [day of week], [month] [day], [year] format | **boxscoresummaryv2/GameInfo**
GAME_DATE_EST | Game date in YYYY-MM-DD format | **boxscoresummaryv2/GameSummary**, **boxscoresummaryv2/LineScore**, **boxscoresummaryv2/SeasonSeries**
GAME_ID | Unique game identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**, **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**, **boxscoresummaryv2/GameSummary**, **boxscoresummaryv2/LineScore**, **boxscoresummaryv2/LastMeeting**, **boxscoresummaryv2/SeasonSeries**, **boxscoresummaryv2/AvailableVideo**, **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**, **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
GAME_SEQUENCE | | **boxscoresummaryv2/GameSummary**, **boxscoresummaryv2/LineScore**
GAME_STATUS_ID | Unique game status identifier | **boxscoresummaryv2/GameSummary**
GAME_STATUS_TEXT | Unique game status text | **boxscoresummaryv2/GameSummary**
GAME_TIME | Game time | **boxscoresummaryv2/GameInfo**
GAMECODE | Unique game identifier | **boxscoresummaryv2/GameSummary**
HISTORICAL_STATUS | | **boxscoresummaryv2/AvailableVideo**
HOME_TEAM_ID | Unique identifier of the home team | **boxscoresummaryv2/GameSummary**, **boxscoresummaryv2/SeasonSeries**
HOME_TEAM_LOSSES | Number of home team losses | **boxscoresummaryv2/SeasonSeries**
HOME_TEAM_WINS | Number of home team wins | **boxscoresummaryv2/SeasonSeries**
HUSTLE_STATUS | | **boxscoresummaryv2/AvailableVideo**
JERSEY_NUM | Jersey number | **boxscoresummaryv2/Officials**, **boxscoresummaryv2/InactivePlayers**
LARGEST_LEAD | Largest lead in a game | **boxscoresummaryv2/OtherStats**
LAST_GAME_DATE_EST | Last dame date in YYYY-MM-DD format | **boxscoresummaryv2/LastMeeting**
LAST_GAME_HOME_TEAM_ABBREVIATION | Abbreviated previous home team identifier | **boxscoresummaryv2/LastMeeting**
LAST_GAME_HOME_TEAM_CITY | Previous home team city | **boxscoresummaryv2/LastMeeting**
LAST_GAME_HOME_TEAM_ID | Previous unique home team identifier | **boxscoresummaryv2/LastMeeting**
LAST_GAME_HOME_TEAM_NAME | Previous home team name | **boxscoresummaryv2/LastMeeting**
LAST_GAME_HOME_TEAM_POINTS | Previous home team points | **boxscoresummaryv2/LastMeeting**
LAST_GAME_ID | Previous unique game identifier | **boxscoresummaryv2/LastMeeting**
LAST_GAME_VISITOR_TEAM_CITY | Previous visiting team city | **boxscoresummaryv2/LastMeeting**
LAST_GAME_VISITOR_TEAM_CITY1 | Previous visiting team city | **boxscoresummaryv2/LastMeeting**
LAST_GAME_VISITOR_TEAM_ID | Previous unique visiting team identifier | **boxscoresummaryv2/LastMeeting**
LAST_GAME_VISITOR_TEAM_NAME | Previous visiting team name | **boxscoresummaryv2/LastMeeting**
LAST_GAME_VISITOR_TEAM_POINTS | Previous visiting team points | **boxscoresummaryv2/LastMeeting**
LAST_NAME | Last name | **boxscoresummaryv2/Officials**, **boxscoresummaryv2/InactivePlayers**
LEAD_CHANGES | Number of lead changes in a game | **boxscoresummaryv2/OtherStats**
LEAGUE_ID | Unique league identifier | **boxscoresummaryv2/OtherStats**
LIVE_PC_TIME | Current game time | **boxscoresummaryv2/GameSummary**
LIVE_PERIOD | Current game period | **boxscoresummaryv2/GameSummary**
LIVE_PERIOD_TIME_BCAST | Current game period, time, and broadcast | **boxscoresummaryv2/GameSummary**
[MIN](https://stats.nba.com/help/glossary/#min) | Minutes played | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**, **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**, **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**, **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
NATL_TV_BROADCASTER_ABBREVIATION | TV broadcaster abbreviation | **boxscoresummaryv2/GameSummary**
[NET_RATING](https://stats.nba.com/help/glossary/#netrtg) | Point differential per 100 possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
OFFICIAL_ID | Unique official identifier | **boxscoresummaryv2/Officials**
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
[OREB](https://stats.nba.com/help/glossary/#oreb) | Offensive rebounds | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[OREB_PCT](https://stats.nba.com/help/glossary/#orebpct) | Ratio of offensive rebounds to available offensive rebounds | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[PACE](https://stats.nba.com/help/glossary/#pace) | Possessions per 48 minutes | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[PASS](https://stats.nba.com/help/glossary/#pass) | Passes made or received | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[PCT_AST](https://stats.nba.com/help/glossary/#pctast) | % of team's assists while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_AST_2PM](https://stats.nba.com/help/glossary/#2fgm_pctast) | % of two-point field goals made that are assisted | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_AST_3PM](https://stats.nba.com/help/glossary/#3fgm_pctast) | % of three-point field goals made that are assisted | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_AST_FGM](https://stats.nba.com/help/glossary/#fgm_pctast) | % of field goals made that are assisted | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_BLK](https://stats.nba.com/help/glossary/#pctblk) | % of team's blocks while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_BLKA](https://stats.nba.com/help/glossary/#pctblka) | % of team's own blocked attempts while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_DREB](https://stats.nba.com/help/glossary/#pctdreb) | % of team's defensive rebounds while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_FG3A](https://stats.nba.com/help/glossary/#pct3pa) | % of team's three-point field goal attempts while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_FG3M](https://stats.nba.com/help/glossary/#pct3pm) | % of team's made three-point field goal attempts while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_FGA](https://stats.nba.com/help/glossary/#pctfga) | % of team's field goal attempts while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_FGA_2PT](https://stats.nba.com/help/glossary/#pctfga_2pt) | % of field goals attempted that are two-point field goal attempts | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_FGA_3PT](https://stats.nba.com/help/glossary/#pctfga_3pt) | % of field goals attempted that are three-point field goal attempts | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_FGM](https://stats.nba.com/help/glossary/#pctfgm) | % of team's made field goal attempts while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_FTA](https://stats.nba.com/help/glossary/#pctfta) | % of team's free throw attempts while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_FTM](https://stats.nba.com/help/glossary/#pctftm) | % of team's made free throw attempts while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_OREB](https://stats.nba.com/help/glossary/#pctoreb) | % of team's offensive rebounds while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_PF](https://stats.nba.com/help/glossary/#pctpf) | % of team's personal fouls while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_PFD](https://stats.nba.com/help/glossary/#pctpfd) | % of team's personal fouls drawn while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_PTS](https://stats.nba.com/help/glossary/#pctpts) | % of team's points while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_PTS_2PT](https://stats.nba.com/help/glossary/#pctpts_2pt) | % of points that are from two-point field goals | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_PTS_2PT_MR](https://stats.nba.com/help/glossary/#pctpts_2pt_mr) | % of points that are from mid-range field goals | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_PTS_3PT](https://stats.nba.com/help/glossary/#pctpts_3pt) | % of points that are from three-point field goals | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_PTS_FB](https://stats.nba.com/help/glossary/#pctpts_fbps) | % of points that are from fast break opportunities | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_PTS_FT](https://stats.nba.com/help/glossary/#pctpts_ft) | % of points that are from free throws | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_PTS_OFF_TOV](https://stats.nba.com/help/glossary/#pctpts_off_to) | % of points that are off turnovers | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_PTS_PAINT](https://stats.nba.com/help/glossary/#pctpts_pitp) | % of points that are from the paint | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
PCT_REB | % of team's rebounds while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_STL](https://stats.nba.com/help/glossary/#pctstl) | % of team's steals while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_TOV](https://stats.nba.com/help/glossary/#pcttov) | % of team's turnovers while on court | **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
[PCT_UAST_2PM](https://stats.nba.com/help/glossary/#2fgm_pctuast) | % of two-point field goals made that are unassisted | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_UAST_3PM](https://stats.nba.com/help/glossary/#3fgm_pctuast) | % of three-point field goals made that are unassisted | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PCT_UAST_FGM](https://stats.nba.com/help/glossary/#fgm_pctuast) | % of field goals made that are unassisted | **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**
[PF](https://stats.nba.com/help/glossary/#pf) | Personal fouls | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[PFD](https://stats.nba.com/help/glossary/#pfd) | Personal fouls drawn | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
[PIE](https://stats.nba.com/help/glossary/#pie) | Player Impact Estimate | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
PLAYER_ID | Unique player identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscorescoringv2/sqlPlayersScoring**, **boxscoresummaryv2/InactivePlayers**, **boxscoretraditionalv2/PlayerStats**, **boxscoreusagev2/sqlPlayersUsage**
PLAYER_NAME | Player first and last name | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscorescoringv2/sqlPlayersScoring**, **boxscoretraditionalv2/PlayerStats**, **boxscoreusagev2/sqlPlayersUsage**
[PLUS_MINUS](https://stats.nba.com/help/glossary/#+-) | Point differential while on court | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**
PT_AVAILABLE | | **boxscoresummaryv2/AvailableVideo**
PT_XYZ_AVAILABLE | | **boxscoresummaryv2/AvailableVideo**
## [PTS](https://stats.nba.com/help/glossary/#pts) | Points scored | **boxscoresummaryv2/LineScore**, **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[PTS_2ND_CHANCE](https://stats.nba.com/help/glossary/#2nd_pts) | Second chance points | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoresummaryv2/OtherStats**
[PTS_FB](https://stats.nba.com/help/glossary/#fbps) | Fast break points | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoresummaryv2/OtherStats**
[PTS_OFF_TO](https://stats.nba.com/help/glossary/#pts_off_to) | Points off turnovers | **boxscoresummaryv2/OtherStats**
[PTS_OFF_TOV](https://stats.nba.com/help/glossary/#pts_off_to) | Points off turnovers | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**
PTS_OT1 | Points scored in the first overtime period | **boxscoresummaryv2/LineScore**
PTS_OT10 | Points scored in the tenth overtime period | **boxscoresummaryv2/LineScore**
PTS_OT2 | Points scored in the second overtime period | **boxscoresummaryv2/LineScore**
PTS_OT3 | Points scored in the third overtime period | **boxscoresummaryv2/LineScore**
PTS_OT4 | Points scored in the fourth overtime period | **boxscoresummaryv2/LineScore**
PTS_OT5 | Points scored in the fifth overtime period | **boxscoresummaryv2/LineScore**
PTS_OT6 | Points scored in the sixth overtime period | **boxscoresummaryv2/LineScore**
PTS_OT7 | Points scored in the seventh overtime period | **boxscoresummaryv2/LineScore**
PTS_OT8 | Points scored in the eighth overtime period | **boxscoresummaryv2/LineScore**
PTS_OT9 | Points scored in the ninth overtime period | **boxscoresummaryv2/LineScore**
[PTS_PAINT](https://stats.nba.com/help/glossary/#pitp) | Points in the paint | **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoresummaryv2/OtherStats**
PTS_QTR1 | Points scored in the first quarter | **boxscoresummaryv2/LineScore**
PTS_QTR2 | Points scored in the second quarter | **boxscoresummaryv2/LineScore**
PTS_QTR3 | Points scored in the third quarter | **boxscoresummaryv2/LineScore**
PTS_QTR4 | Points scored in the fourth quarter | **boxscoresummaryv2/LineScore**
[RBC](https://stats.nba.com/help/glossary/#reb_chances) | Rebound chances | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[REB](https://stats.nba.com/help/glossary/#reb) | Rebounds | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[REB_PCT](https://stats.nba.com/help/glossary/#rebpct) | Ratio of rebounds to available rebounds | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
[SAST](https://stats.nba.com/help/glossary/#sast) | Screen assists | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
SEASON | Current season | **boxscoresummaryv2/GameSummary**
SERIES_LEADER | Team city of series leader | **boxscoresummaryv2/SeasonSeries**
[SPD](https://stats.nba.com/help/glossary/#avg_speed) | Speed in MPH of all movement | **boxscoreplayertrackv2/PlayerStats**
START_POSITION | Starting position of player | **boxscoreadvanced2/PlayerStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscorescoringv2/sqlPlayersScoring**, **boxscoretraditionalv2/PlayerStats**, **boxscoreusagev2/sqlPlayersUsage**
STARTERS_BENCH | Text designating a player as starter or bench | **boxscoretraditionalv2/TeamStarterBenchStats**
[STL](https://stats.nba.com/help/glossary/#stl) | Steals | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[TCHS](https://stats.nba.com/help/glossary/#touches) | Touches | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
TEAM_ABBREVIATION | Abbreviated team identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**, **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**, **boxscoresummaryv2/OtherStats**, **boxscoresummaryv2/InactivePlayers**, **boxscoresummaryv2/LineScore**, **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**, **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
TEAM_CITY | Team city | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**, **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**, **boxscoresummaryv2/OtherStats**, **boxscoresummaryv2/InactivePlayers**, **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**, **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
TEAM_CITY_NAME | Team city | **boxscoresummaryv2/LineScore**
TEAM_ID | Unique team identifier | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlPlayersMisc**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**, **boxscorescoringv2/sqlPlayersScoring**, **boxscorescoringv2/sqlTeamsScoring**, **boxscoresummaryv2/OtherStats**, **boxscoresummaryv2/InactivePlayers**, **boxscoresummaryv2/LineScore**, **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**, **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
TEAM_NAME | Team name | **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlTeamsFourFactors**, **boxscoremiscv2.sqlTeamsMisc**, **boxscoreplayertrackv2/TeamStats**, **boxscorescoringv2/sqlTeamsScoring**, **boxscoresummaryv2/InactivePlayers**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**, **boxscoreusagev2/sqlTeamsUsage**
TEAM_NICKNAME | Team name | **boxscoresummaryv2/LineScore**
[TEAM_REBOUNDS](https://stats.nba.com/help/glossary/#reb) | Team rebounds | **boxscoresummaryv2/OtherStats**
TEAM_TURNOVERS | Turnovers attributed to the team | **boxscoresummaryv2/OtherStats**
TEAM_WINS_LOSSES | Team W-L record | **boxscoresummaryv2/LineScore**
TIMES_TIED | Number of times the game is tied | **boxscoresummaryv2/OtherStats**
[TO](https://stats.nba.com/help/glossary/#tov) | Turnovers | **boxscoretraditionalv2/PlayerStats**, **boxscoretraditionalv2/TeamStats**, **boxscoretraditionalv2/TeamStarterBenchStats**
[TOTAL_TURNOVERS]((https://stats.nba.com/help/glossary/#tov)) | Total turnovers of the team | **boxscoresummaryv2/OtherStats**
[TM_TOV_PCT](https://stats.nba.com/help/glossary/#tovpct) | Ratio of turnovers to possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscorefourfactorsv2/sqlPlayersFourFactors**, **boxscorefourfactorsv2/sqlTeamsFourFactors**
[TS_PCT](https://stats.nba.com/help/glossary/#tspct) | Shooting percentage accounting for free throws and three-point field goals | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**
UFGA | Uncontested field goal attempts | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
UFGM | Uncontested field goals made | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
UFG_PCT | Uncontested field goal percentage | **boxscoreplayertrackv2/PlayerStats**, **boxscoreplayertrackv2/TeamStats**
[USG_PCT](https://stats.nba.com/help/glossary/#usgpct) | Ratio of plays used to possessions | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **boxscoreusagev2/sqlPlayersUsage**, **boxscoreusagev2/sqlTeamsUsage**
VIDEO_AVAILABLE_FLAG | Boolean indicating video availability | **boxscoresummaryv2/AvailableVideo**
VISITOR_TEAM_ID | Unique identifier of the visiting team | **boxscoresummaryv2/GameSummary**, **boxscoresummaryv2/SeasonSeries**
WH_STATUS | | **boxscoresummaryv2/GameSummary**, **boxscoresummaryv2/AvailableVideo**