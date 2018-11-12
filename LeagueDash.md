This section details all endpoints accessible via the `LeagueDash` class in [league_dash.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/league_dash.py). Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
leaguedashlineups | Traditional and plus/minus statistics for sets of lineups between sizes 2 to 5 players, inclusive | Lineups
leaguedashplayerbiostats | Player metadata and performance statistics for a given season | LeagueDashPlayerBioStats
leaguedashplayerclutch | Traditional, plus/minus, and rank statistics for players in a defined clutch period | LeagueDashPlayerClutch
leaguedashplayershotlocations | Player shooting-related statistics by shot distance/type | ShotLocations
leaguedashplayerptshot | Shooting-related statistics for a given season by player | LeagueDashPTShots
leaguedashplayerstats | Traditional, plus/minus, and rank statistics for players | LeagueDashPlayerStats
leaguedashptdefend | Defensive statistics for a given season by player | LeagueDashPTDefend
leaguedashptteamdefend | Defensive statistics for a given season by team | LeagueDashPtTeamDefend
leaguedashteamptshot | Shooting-related statistics for a given season by team | LeagueDashPTShots

## Parameters

The `LeagueDash` endpoints require the corresponding parameters below:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
LeagueID | league_id | String of a two-digit number corresponding to the league. '00' is the NBA, '10' is the WNBA, and '01' is the ABA | '00', '01', '10' | All
GroupQuantity | group_quantity | String of an integer indicating the number of players to include a lineup for the **leaguedashlineups** endpoint | '2', '3', '4', '5' | 'leaguedashlineups'
PerMode | per_mode | String indicating the type of rate stats to be returned | 'Totals', 'PerGame', 'MinutesPer', 'Per48', 'Per40', 'Per36', 'PerMinute', 'PerPossession', 'PerPlay', 'Per100Possessions', 'Per100Plays'| All
PlusMinus | plus_minus | String representing a Boolean value that indicates whether the values being returned should be in plus-minus form. | 'Y', 'N' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
Rank | rank | String representing a Boolean value that indicates whether the values being returned should be in rank form | 'Y', 'N' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
PaceAdjust | pace_adjust | String representing a Boolean value that indicates whether the values being returned should be pace-adjusted | 'Y', 'N' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
MeasureType | measure_type | String indicating the set of statistics to be returned | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage', 'Defense' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
Period | period | String of an integer value that corresponds to a desired quarter for data to be returned. A value of '0' returns data across all quarters | '0' or string of positive integer | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
VsConference | vs_conference | String indicating the conference of the opposing team for data to be returned. An empty string returns data across all conferences | 'East', 'West', '' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
LastNGames | last_n_games | String of an integer indicating the desired number of most recent games for data to be returned. A value of '0' returns data across all previous games, subject to other constraints in the API call | '0' or string of positive integer | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
TeamID | team_id | String of a 10-digit integer that uniquely identifies a team for which data is to be returned |   | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
Location | location | String indicating the game location for the data to be returned. An empty string returns data across both home and road games | 'Home', 'Road', '' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
Outcome | outcome | String indicating the game outcome for the data to be returned. An empty string returns data across both wins and losses | 'W', 'L', '' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
DateFrom | date_from | String of a date in a MM/DD/YYYY format indicating the start date for which data is to be returned | MM/DD/YYYY | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
DateTo | date_to | String of a date in a MM/DD/YYYY format indicating the end date for which data is to be returned | MM/DD/YYYY | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
OpponentTeamID | opp_team_id | String of a 10-digit integer that uniquely identifies an opposing team for which data is to be returned | | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
Season | season | String of a two-year season in a YYYY-ZZ format, where the ZZ are the last two digits of the following year. For example, '2017-18' is a valid value of **season** and represents the 2017-18 NBA season | 'YYYY-ZZ' | All
VsDivision | vs_division | String indicating the division of the opposing team for data to be returned. An empty string returns data across all divisions. The 'East' and 'West' values correspond to conferences | 'Atlantic', 'Central', 'Northwest', 'Pacific', 'Southeast', 'Southwest', 'East', 'West',  '' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
GameSegment | game_segment | String indicating the section of a game for data to be returned. An empty string returns data across all game segments | 'First Half', 'Overtime', 'Second Half', '' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
Month | month | String of an integer corresponding to a month for data to be returned. A value of '0' returns data across all months | '0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11', '12' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
SeasonType | season_type | String indicating the type of season for data to be returned | 'Regular Season', 'Pre Season', 'Playoffs', 'All Star' | All
SeasonSegment | season_segment | String indicating the section of the season for data to be returned. An empty string returns data across all season segments | 'Pre All-Star', 'Post All-Star', '' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
ClutchTime | clutch_time | String that defines the type of clutch time for the data to be returned | 'Last 5 Minutes', 'Last 4 Minutes', 'Last 3 Minutes', 'Last 2 Minutes', 'Last 1 Minute', 'Last 30 Seconds', 'Last 10 Seconds' | 'leaguedashplayerclutch', 'leaguedashteamclutch'
AheadBehind | ahead_behind | String indicating the type of score differential for the data to be returned | 'Ahead or Behind', 'Behind or Tied', 'Ahead or Tied' | 'leaguedashplayerclutch', 'leaguedashteamclutch'
PointDiff | point_diff | String of zero or a positive integer indicating the maximum point differential for data to be returned | '0' or string of positive integer | 'leaguedashplayerclutch', 'leaguedashteamclutch'
GameScope | game_scope | String indicating the recency of the data to be returned. An empty string returns data across all past games, subject to other constraints in the API call | 'Yesterday', 'Last 10', '' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
PlayerExperience | player_experience | String indicating the level of player experience for data to be returned. An empty string returns data across all levels of player experience | 'Rookie', 'Sophomore', 'Veteran', '' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
PlayerPosition | player_position | String indicating the player position for data to be returned. An empty string returns data across all player positions | 'F', 'C', 'G', 'C-F', 'F-C', 'F-G', 'G-F', '' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
StarterBench | starters_bench | String indicating whether data should be returned for either or both starters or bench players. An empty string returns data across both starters and bench players | 'Starters', 'Bench', '' | 'leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats'
DistanceRange | distance_range | String indicating the size/type of the distance range bins for data to be returned | '5ft Range', '8ft Range', 'By Zone' | 'leaguedashplayershotlocations', 'leaguedashteamshotlocations'
DefenseCategory | defense_category | String indicating the shot type of defensive data to be returned | 'Overall', '3 Pointers', '2 Pointers', 'Less Than 6Ft', 'Less Than 10Ft', 'Greater Than 15Ft' | 'leaguedashptdefend', 'leaguedashptteamdefend'

## Features

The following table contains features returned in each table from all endpoints. Certain endpoints ('leaguedashlineups', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats') require the `MeasureType` parameter, which changes the schema of the table returned. When this occurs, the `MeasureType` column below will show the value for which the feature is returned.

Column | Definition | Endpoint/Table | MeasureType
--- | --- | --- | ---
AGE | Player age | **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayershotlocations/ShotLocations**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashptdefend/LeagueDashPTDefend** |
[AST](https://stats.nba.com/help/glossary/#ast) | Assists | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[AST_PCT](https://stats.nba.com/help/glossary/#astpct) | Ratio of player assists to teammate field goals made | **boxscoreadvanced2/PlayerStats**, **boxscoreadvanced2/TeamStats**, **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats** | 'Advanced'
AST_PCT_RANK | Rank by assist percentage | **leaguedashlineups/Lineups** | 'Advanced'
AST_RANK | Rank by assists | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[AST_RATIO](https://stats.nba.com/help/glossary/#ast_ratio) | Assists per 100 possessions | **leaguedashlineups/Lineups** | 'Advanced'
AST_RATIO_RANK | Rank by assist ratio | **leaguedashlineups/Lineups** | 'Advanced'
[AST_TO](https://stats.nba.com/help/glossary/#astto) | Ratio of assists to turnovers | **leaguedashlineups/Lineups** | 'Advanced'
AST_TO_RANK | Rank by assist to turnover ratio | **leaguedashlineups/Lineups** | 'Advanced'
[BLK](https://stats.nba.com/help/glossary/#blk) | Blocks | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[BLKA](https://stats.nba.com/help/glossary/#blka) | Blocks against | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
BLKA_RANK | Rank by blocks against | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
BLK_RANK | Rank by blocks | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
COLLEGE | College attended | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
COUNTRY | Home country | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
CFID | | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** |
CFPARAMS | Comma-separated Player ID, Team ID | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 
CLOSE_DEF_PERSON_ID | Unique identifier of closest defender | **leaguedashptdefend/LeagueDashPTDefend** |
[D_FGA](https://stats.nba.com/help/glossary/#dfga) | Defended field goals attempt | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** |
[D_FGM](https://stats.nba.com/help/glossary/#dfgm) | Defended field goals | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** |
[D_FG_PCT](https://stats.nba.com/help/glossary/#dfgpct) | Defended field goal percentage | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** |
[DD2](https://stats.nba.com/help/glossary/#dd2) | Double doubles | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** |
DD2_RANK | Rank by double doubles | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** |
[DEF_RATING](https://stats.nba.com/help/glossary/#defrtg) | Points allowed per 100 possessions | **leaguedashlineups/Lineups** | 'Advanced'
DEF_RATING_RANK | Rank by defensive rating | **leaguedashlineups/Lineups** | 'Advanced'
DRAFT_NUMBER | Overall draft number | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
DRAFT_ROUND | Draft round | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
DRAFT_YEAR | Draft year | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
[DREB](https://stats.nba.com/help/glossary/#dreb) | Defensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[DREB_PCT](https://stats.nba.com/help/glossary/#drebpct) | Ratio of defensive rebounds to available defensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats** | 'Advanced'
DREB_PCT_RANK | Rank by defensive rebound percentage | **leaguedashlineups/Lineups** | 'Advanced'
DREB_RANK | Rank by defensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
E_DEF_RATING | | **leaguedashlineups/Lineups** | 'Advanced'
E_NET_RATING | | **leaguedashlineups/Lineups** | 'Advanced'
E_OFF_RATING | | **leaguedashlineups/Lineups** | 'Advanced'
E_PACE | | **leaguedashlineups/Lineups** | 'Advanced'
[EFG_PCT](https://stats.nba.com/help/glossary/#efgpct) | Weighted field goal percentage with 3-point field goals weighted 1.5 times 2-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashteamptshot/LeagueDashPTShots** | 'Advanced'
EFG_PCT_RANK | Rank by effective field goal percentage | **leaguedashlineups/Lineups** | 'Advanced'
[FG2A](https://stats.nba.com/help/glossary/#2fga_) | Two-point field goal attempts |  **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashteamptshot/LeagueDashPTShots** | 
[FG2A_FREQUENCY](https://stats.nba.com/help/glossary/#2fg_freq_) | Ratio of two-point field goal attempts to field goal attempts | **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashteamptshot/LeagueDashPTShots** |
[FG2M](https://stats.nba.com/help/glossary/#2fgm) | Two-point field goals |  **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashteamptshot/LeagueDashPTShots** | 
[FG2_PCT](https://stats.nba.com/help/glossary/#2fgpct) | Two-point field goal percentage | **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashteamptshot/LeagueDashPTShots** |
[FG3A](https://stats.nba.com/help/glossary/#3pa) | Attempted three-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base'
[FG3A_FREQUENCY](https://stats.nba.com/help/glossary/#3fg_freq) | Ratio of three-point field goal attempts to field goal attempts | **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashteamptshot/LeagueDashPTShots** | 
FG3A_RANK | Rank by three-point field goal attempts | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[FG3M](https://stats.nba.com/help/glossary/#3pm) | Made three-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base'
FG3M_RANK | Rank by made three-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[FG3_PCT](https://stats.nba.com/help/glossary/#3ppct) | Three-point field goal percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base'
FG3_PCT_RANK | Rank by three-point field goal percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[FGA](https://stats.nba.com/help/glossary/#fga) | Attempted field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base'
FGA_Above_the_Break_3 | Above the break three-point field goal attempts | **leaguedashplayershotlocations/ShotLocations** |
FGA_Backcourt | Backcourt field goal attempts | **leaguedashplayershotlocations/ShotLocations** |
FGA_FREQUENCY | Frequency of field goal attempts | **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashteamptshot/LeagueDashPTShots** |
FGA_In_The_Paint_(Non-RA) | Paint field goal attempts outside the restricted area | **leaguedashplayershotlocations/ShotLocations** |
FGA_Left_Corner_3 | Left corner three-point field goal attempts | **leaguedashplayershotlocations/ShotLocations**
FGA_Mid-Range | Mid-range field goal attempts | **leaguedashplayershotlocations/ShotLocations**
FGA_Restricted_Area | Restricted area field goal attempts | **leaguedashplayershotlocations/ShotLocations**
FGA_Right_Corner_3 | Right corner three-point field goal attempts | **leaguedashplayershotlocations/ShotLocations**
FGM_Above_the_Break_3 | Above the break three-point field goals | **leaguedashplayershotlocations/ShotLocations** |
FGM_Backcourt | Backcourt field goals | **leaguedashplayershotlocations/ShotLocations** |
FGM_In_The_Paint_(Non-RA) | Paint field goals outside the restricted area | **leaguedashplayershotlocations/ShotLocations** | 
FGM_Left_Corner_3 | Left corner three-point field goals | **leaguedashplayershotlocations/ShotLocations** |
FGM_Mid-Range | Mid-range field goals | **leaguedashplayershotlocations/ShotLocations** |
FGM_Restricted_Area | Restricted area field goals | **leaguedashplayershotlocations/ShotLocations** |
FGM_Right_Corner_3 | Right corner three-point field goals | **leaguedashplayershotlocations/ShotLocations** |
FG_PCT_Above_the_Break_3 | Above the break three-point field goal percentage | **leaguedashplayershotlocations/ShotLocations** |
FG_PCT_Backcourt | Backcourt field goal percentage | **leaguedashplayershotlocations/ShotLocations** |
FG_PCT_In_The_Paint_(Non-RA) | Paint field goal percentage outside the restricted area | **leaguedashplayershotlocations/ShotLocations** |
FG_PCT_Left_Corner_3 | Left corner three-point field goal percentage | **leaguedashplayershotlocations/ShotLocations** |
FG_PCT_Mid-Range | Mid-range field goal percentage | **leaguedashplayershotlocations/ShotLocations** |
FG_PCT_Restricted_Area | Restricted area field goal percentage | **leaguedashplayershotlocations/ShotLocations** |
FG_PCT_Right_Corner_3 | Right corner three-point field goal percentage | **leaguedashplayershotlocations/ShotLocations** |
FGA_RANK | Rank by attempted field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[FGM](https://stats.nba.com/help/glossary/#fgm) | Made field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base'
FGM_RANK | Rank by field goals made | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[FG_PCT](https://stats.nba.com/help/glossary/#fgpct) | Field goal percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base'
FG_PCT_RANK | Rank by field goal percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[FREQ](https://stats.nba.com/help/glossary/#freq) | Frequency of a given event | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** | 
[FTA](https://stats.nba.com/help/glossary/#fta) | Attempted free throws | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
FTA_RANK | Rank by attempted free throws | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[FTM](https://stats.nba.com/help/glossary/#ftm) | Made free throws | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
FTM_RANK | Rank by made free throws | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[FT_PCT](https://stats.nba.com/help/glossary/#ftpct) | Free throw percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
FT_PCT_RANK | Rank by free throw percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[G](https://stats.nba.com/help/glossary/#g) | Games | **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend**, **leaguedashteamptshot/LeagueDashPTShots** |
[GP](https://stats.nba.com/help/glossary/#gp) | Games played | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base', 'Advanced'
GP_RANK | Rank by games played | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
GROUP_ID | Dash-separated list of players in group | **leaguedashlineups/Lineups** | 'Base', 'Advanced'
GROUP_NAME | Dash-separated list of player names in group | **leaguedashlineups/Lineups** | 'Base', 'Advanced'
GROUP_SET | Type of group | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Base', 'Advanced'
L(https://stats.nba.com/help/glossary/#l) | Losses | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
L_RANK | Rank by losses | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
[MIN](https://stats.nba.com/help/glossary/#min) | Minutes played | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
MIN_RANK | Rank by minutes played | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
[NBA_FANTASY_POINTS](https://stats.nba.com/help/glossary/#fp) | Fantasy points | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** |
NBA_FANTASY_PTS_RANK | Rank by fantasy points | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** |
[NET_RATING](https://stats.nba.com/help/glossary/#netrtg) | Point differential per 100 possessions | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats** | 'Advanced'
NET_RATING_RANK | Rank by net rating | **leaguedashlineups/Lineups** | 'Advanced'
[NORMAL_FG_PCT](https://stats.nba.com/help/glossary/#fgpct) | Field goal percentage | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** |
[OFF_RATING](https://stats.nba.com/help/glossary/#offrtg) | Points scored per 100 possessions | **leaguedashlineups/Lineups** | 'Advanced'
OFF_RATING_RANK | Rank by offensive rating | **leaguedashlineups/Lineups** | 'Advanced'
[OREB](https://stats.nba.com/help/glossary/#oreb) | Offensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[OREB_PCT](https://stats.nba.com/help/glossary/#orebpct) | Ratio of offensive rebounds to available offensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats** | 'Advanced'
OREB_PCT_RANK | Rank by offensive rebound percentage | **leaguedashlineups/Lineups** | 'Advanced'
OREB_RANK | Rank by offensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[PACE](https://stats.nba.com/help/glossary/#pace) | Possessions per 48 minutes | **leaguedashlineups/Lineups** | 'Advanced'
PACE_RANK | Rank by pace | **leaguedashlineups/Lineups** | 'Advanced'
[PCT_PLUSMINUS](https://stats.nba.com/help/glossary/#diffpct) | Difference between DFG% and FG% | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** |
[PIE](https://stats.nba.com/help/glossary/#pie) | Player Impact Estimate | **leaguedashlineups/Lineups** | 'Advanced'
PIE_RANK | Rank by PIE | **leaguedashlineups/Lineups** | 'Advanced'
[PF](https://stats.nba.com/help/glossary/#pf) | Personal fouls | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[PFD](https://stats.nba.com/help/glossary/#pfd) | Personal fouls drawn | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
PFD_RANK | Rank by personal fouls drawn | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
PF_RANK | Rank by personal fouls | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
PLAYER_HEIGHT | Player height in FT' IN'' format | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** | 
PLAYER_HEIGHT_INCHES | Player height in inches | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
PLAYER_ID | Unique player identifier | **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayershotlocations/ShotLocations**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats** | 
PLAYER_LAST_TEAM_ABBREVIATION | Last team abbreviated name | **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashptdefend/LeagueDashPTDefend** | 
PLAYER_LAST_TEAM_ID | Last team unique identifier | **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashptdefend/LeagueDashPTDefend** |
PLAYER_NAME | Player first and last name | **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayershotlocations/ShotLocations**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashptdefend/LeagueDashPTDefend** |
PLAYER_POSITION | Player position | **leaguedashptdefend/LeagueDashPTDefend** |
PLAYER_WEIGHT | Player weight in pounds | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
[PLUS_MINUS](https://stats.nba.com/help/glossary/#+-) | Point differential while on court | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
PLUS_MINUS_RANK | Rank by plus minus | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[PTS](https://stats.nba.com/help/glossary/#pts) | Points scored | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
PTS_RANK | Rank by points scored | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[REB](https://stats.nba.com/help/glossary/#reb) | Rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[REB_PCT](https://stats.nba.com/help/glossary/#rebpct) | Ratio of rebounds to available rebounds | **leaguedashlineups/Lineups** | 'Advanced'
REB_PCT_RANK | Rank by rebound percentage | **leaguedashlineups/Lineups** | 'Advanced'
REB_RANK | Rank by rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[STL](https://stats.nba.com/help/glossary/#stl) | Steals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
STL_RANK | Rank by steals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[TD3](https://stats.nba.com/help/glossary/#td3) | Triple doubles | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 
TD3_RANK | Rank by triple doubles | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 
TEAM_ABBREVIATION | Abbreviated team identifier | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayershotlocations/ShotLocations**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashptteamdefend/LeagueDashPtTeamDefend**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base', 'Advanced'
TEAM_ID | Unique team identifier | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayershotlocations/ShotLocations**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashptteamdefend/LeagueDashPtTeamDefend**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base', 'Advanced'
TEAM_NAME | Team name | **leaguedashptteamdefend/LeagueDashPtTeamDefend**, **leaguedashteamptshot/LeagueDashPTShots** | 
[TM_TOV_PCT](https://stats.nba.com/help/glossary/#tovpct) | Ratio of turnovers to possessions | **leaguedashlineups/Lineups** | 'Advanced'
TM_TOV_PCT_RANK | Rank by team turnovers to possessions | **leaguedashlineups/Lineups** | 'Advanced'
[TS_PCT](https://stats.nba.com/help/glossary/#tspct) | Shooting percentage accounting for free throws and three-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats** | 'Advanced'
TS_PCT_RANK | Rank by true shooting percentage | **leaguedashlineups/Lineups** | 'Advanced'
[TOV](https://stats.nba.com/help/glossary/#tov) | Turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
TOV_RANK | Rank by turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[USG_PCT](https://stats.nba.com/help/glossary/#usgpct) | Ratio of plays used to possessions | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** | 
[W](https://stats.nba.com/help/glossary/#w) | Wins | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
[W_PCT](https://stats.nba.com/help/glossary/#winpct) | Winning percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
W_PCT_RANK | Rank by winning percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
W_RANK | Rank by wins | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'