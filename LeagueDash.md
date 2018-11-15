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
AGE | Player age | **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayershotlocations/ShotLocations**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashptdefend/LeagueDashPTDefend** | 'Base', 'Advanced', 'Misc', 'Scoring', 'Usage'
[AST](https://stats.nba.com/help/glossary/#ast) | Assists | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[AST_PCT](https://stats.nba.com/help/glossary/#astpct) | Ratio of player assists to teammate field goals made | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats** | 'Advanced'
AST_PCT_RANK | Rank by assist percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
AST_RANK | Rank by assists | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[AST_RATIO](https://stats.nba.com/help/glossary/#ast_ratio) | Assists per 100 possessions | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
AST_RATIO_RANK | Rank by assist ratio | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
[AST_TO](https://stats.nba.com/help/glossary/#astto) | Ratio of assists to turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
AST_TO_RANK | Rank by assist to turnover ratio | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
[BLK](https://stats.nba.com/help/glossary/#blk) | Blocks | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Misc'
[BLKA](https://stats.nba.com/help/glossary/#blka) | Blocks against | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Misc'
BLKA_RANK | Rank by blocks against | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Misc'
BLK_RANK | Rank by blocks | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Misc'
COLLEGE | College attended | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
COUNTRY | Home country | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
CFID | | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Scoring', 'Usage'
CFPARAMS | Comma-separated Player ID, Team ID | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Scoring', 'Usage'
CLOSE_DEF_PERSON_ID | Unique identifier of closest defender | **leaguedashptdefend/LeagueDashPTDefend** |
[D_FGA](https://stats.nba.com/help/glossary/#dfga) | Defended field goals attempt | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** |
[D_FGM](https://stats.nba.com/help/glossary/#dfgm) | Defended field goals | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** |
[D_FG_PCT](https://stats.nba.com/help/glossary/#dfgpct) | Defended field goal percentage | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** |
[DD2](https://stats.nba.com/help/glossary/#dd2) | Double doubles | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
DD2_RANK | Rank by double doubles | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[DEF_RATING](https://stats.nba.com/help/glossary/#defrtg) | Points allowed per 100 possessions | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
DEF_RATING_RANK | Rank by defensive rating | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
DRAFT_NUMBER | Overall draft number | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
DRAFT_ROUND | Draft round | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
DRAFT_YEAR | Draft year | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
[DREB](https://stats.nba.com/help/glossary/#dreb) | Defensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[DREB_PCT](https://stats.nba.com/help/glossary/#drebpct) | Ratio of defensive rebounds to available defensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
DREB_PCT_RANK | Rank by defensive rebound percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
DREB_RANK | Rank by defensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
E_DEF_RATING | | **leaguedashlineups/Lineups** | 'Advanced'
E_NET_RATING | | **leaguedashlineups/Lineups** | 'Advanced'
E_OFF_RATING | | **leaguedashlineups/Lineups** | 'Advanced'
E_PACE | | **leaguedashlineups/Lineups** | 'Advanced'
[EFG_PCT](https://stats.nba.com/help/glossary/#efgpct) | Weighted field goal percentage with 3-point field goals weighted 1.5 times 2-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashteamptshot/LeagueDashPTShots** | 'Advanced', 'Four Factors'
EFG_PCT_RANK | Rank by effective field goal percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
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
[FGA](https://stats.nba.com/help/glossary/#fga) | Attempted field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base', 'Advanced'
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
FGA_PG | Field goals attempted per game | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
FGA_PG_RANK | Rank by field goals attempted per game | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
FGA_RANK | Rank by attempted field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
[FGM](https://stats.nba.com/help/glossary/#fgm) | Made field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base', 'Advanced'
FGM_PG | Field goals made per game | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
FGM_PG_RANK | Rank by field goals made per game | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
FGM_RANK | Rank by field goals made | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
[FG_PCT](https://stats.nba.com/help/glossary/#fgpct) | Field goal percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base', 'Advanced'
FG_PCT_RANK | Rank by field goal percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced'
[FREQ](https://stats.nba.com/help/glossary/#freq) | Frequency of a given event | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** | 
[FTA](https://stats.nba.com/help/glossary/#fta) | Attempted free throws | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
FTA_RANK | Rank by attempted free throws | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[FTA_RATE](https://stats.nba.com/help/glossary/#fta_rate) | Ratio of free throw attempts to field goal attempts | **leaguedashlineups/Lineups** | 'Four Factors'
[FTM](https://stats.nba.com/help/glossary/#ftm) | Made free throws | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
FTM_RANK | Rank by made free throws | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[FT_PCT](https://stats.nba.com/help/glossary/#ftpct) | Free throw percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
FT_PCT_RANK | Rank by free throw percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[G](https://stats.nba.com/help/glossary/#g) | Games | **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend**, **leaguedashteamptshot/LeagueDashPTShots** |
[GP](https://stats.nba.com/help/glossary/#gp) | Games played | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage'
GP_RANK | Rank by games played | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Scoring', 'Opponent', 'Usage'
GROUP_ID | Dash-separated list of players in group | **leaguedashlineups/Lineups** | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent'
GROUP_NAME | Dash-separated list of player names in group | **leaguedashlineups/Lineups** | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent'
GROUP_SET | Type of group | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage'
L(https://stats.nba.com/help/glossary/#l) | Losses | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage'
L_RANK | Rank by losses | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Scoring', 'Opponent', 'Usage'
[MIN](https://stats.nba.com/help/glossary/#min) | Minutes played | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage'
MIN_RANK | Rank by minutes played | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Scoring', 'Opponent', 'Usage'
[NBA_FANTASY_POINTS](https://stats.nba.com/help/glossary/#fp) | Fantasy points | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Misc'
NBA_FANTASY_PTS_RANK | Rank by fantasy points | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Misc'
[NET_RATING](https://stats.nba.com/help/glossary/#netrtg) | Point differential per 100 possessions | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
NET_RATING_RANK | Rank by net rating | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
[NORMAL_FG_PCT](https://stats.nba.com/help/glossary/#fgpct) | Field goal percentage | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** |
[OFF_RATING](https://stats.nba.com/help/glossary/#offrtg) | Points scored per 100 possessions | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
OFF_RATING_RANK | Rank by offensive rating | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
[OPP_AST](https://stats.nba.com/help/glossary/#opp_ast) | Opponent assists | **leaguedashlineups/Lineups** | 'Opponent'
OPP_AST_RANK | Rank by opponent assists | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_BLK](https://stats.nba.com/help/glossary/#opp_blk) | Opponent blocks | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_BLKA](https://stats.nba.com/help/glossary/#opp_blka) | Opponent blocks against | **leaguedashlineups/Lineups** | 'Opponent'
OPP_BLKA_RANK | Rank by opponent blocks against | **leaguedashlineups/Lineups** | 'Opponent'
OPP_BLK_RANK | Rank by opponent blocks | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_DREB](https://stats.nba.com/help/glossary/#opp_dreb) | Opponent defensive rebounds | **leaguedashlineups/Lineups** | 'Opponent'
OPP_DREB_RANK | Rank by opponent defensive rebounds | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_EFG_PCT](https://stats.nba.com/help/glossary/#opp_efgpct) | Opponent weighted field goal percentage with 3-point field goals weighted 1.5 times 2-point field goals | **leaguedashlineups/Lineups** | 'Four Factors'
[OPP_FG3A](https://stats.nba.com/help/glossary/#opp_3pa) | Opponent three-point field goal attempts | **leaguedashlineups/Lineups** | 'Opponent'
OPP_FG3A_RANK | Rank by opponent three-point field goal attempts | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_FG3M](https://stats.nba.com/help/glossary/#opp_3pm) | Opponent three-point field goals made | **leaguedashlineups/Lineups** | 'Opponent'
OPP_FG3M_RANK | Rank by opponent three-point field goals made | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_FG3_PCT](https://stats.nba.com/help/glossary/#opp_3ppct) | Opponent three-point field goal percentage | **leaguedashlineups/Lineups** | 'Opponent'
OPP_FG3_PCT_RANK | Rank by opponent three-point field goal percentage | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_FGA](https://stats.nba.com/help/glossary/#opp_fga) | Opponent field goal attempts | **leaguedashlineups/Lineups** | 'Opponent'
OPP_FGA_RANK | Rank by opponent field goal attempts | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_FGM](https://stats.nba.com/help/glossary/#opp_fgm) | Opponent field goals made | **leaguedashlineups/Lineups** | 'Opponent'
OPP_FGM_RANK | Rank by opponent field goals made | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_FG_PCT](https://stats.nba.com/help/glossary/#opp_fgpct) | Opponent field goal percentage | **leaguedashlineups/Lineups** | 'Opponent'
OPP_FG_PCT_RANK | Rank by opponent field goal percentage | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_FTA](https://stats.nba.com/help/glossary/#opp_fta) | Opponent free throw attempts | **leaguedashlineups/Lineups** | 'Opponent'
OPP_FTA_RANK | Rank by opponent free throw attempts | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_FTM](https://stats.nba.com/help/glossary/#opp_ftm) | Opponent free throws made | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_FTA_RATE](https://stats.nba.com/help/glossary/#opp_fta_rate) | Opponent ratio of free throw attempts to field goal attempts | **leaguedashlineups/Lineups** | 'Four Factors'
OPP_FTM_RANK | Rank by opponent free throws made | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_FT_PCT](https://stats.nba.com/help/glossary/#opp_ftpct) | Opponent free throw percentage | **leaguedashlineups/Lineups** | 'Opponent'
OPP_FT_PCT_RANK | Rank by opponent free throw percentage | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_OREB](https://stats.nba.com/help/glossary/#opp_oreb) | Opponent offensive rebounds | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_OREB_PCT](https://stats.nba.com/help/glossary/#opp_orebpct_) | Opponent ratio of offensive rebounds to available offensive rebounds | **leaguedashlineups/Lineups** | 'Four Factors'
OPP_OREB_RANK | Rank by opponent offensive rebounds | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_PF](https://stats.nba.com/help/glossary/#opp_pf) | Opponent personal fouls | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_PFD](https://stats.nba.com/help/glossary/#opp_pfd) | Opponent personal fouls drawn | **leaguedashlineups/Lineups** | 'Opponent'
OPP_PFD_RANK | Rank by opponent personal fouls drawn | **leaguedashlineups/Lineups** | 'Opponent'
OPP_PF_RANK | Rank by opponent personal fouls | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_PTS](https://stats.nba.com/help/glossary/#opp_pts) | Opponent points | **leaguedashlineups/Lineups** | 'Opponent'
OPP_PTS_RANK | Rank by opponent points | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_REB](https://stats.nba.com/help/glossary/#opp_reb) | Opponent rebounds | **leaguedashlineups/Lineups** | 'Opponent'
OPP_REB_RANK | Rank by opponent rebounds | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_STL](https://stats.nba.com/help/glossary/#opp_stl) | Opponent steals | **leaguedashlineups/Lineups** | 'Opponent'
OPP_STL_RANK | Rank by opponent steals | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_TOV](https://stats.nba.com/help/glossary/#opp_tov) | Opponent turnovers | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_TOV_PCT](https://stats.nba.com/help/glossary/#tovpct) | Opponent ratio of turnovers to possessions | **leaguedashlineups/Lineups** | 'Four Factors'
OPP_TOV_RANK | Rank by opponent turnovers | **leaguedashlineups/Lineups** | 'Opponent'
[OPP_PTS_2ND_CHANCE](https://stats.nba.com/help/glossary/#opp_2nd_pts) | Opponent second chance points | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
OPP_PTS_2ND_CHANCE_RANK | Rank by opponent second chance points | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
[OPP_PTS_FB](https://stats.nba.com/help/glossary/#opp_fbps) | Opponent fast break points | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
OPP_PTS_FB_RANK | Rank by opponent fast break points | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
[OPP_PTS_OFF_TOV](https://stats.nba.com/help/glossary/#opp_pts_off_to) | Opponent points off turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
OPP_PTS_OFF_TOV_RANK | Rank by opponent points off turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
[OPP_PTS_PAINT](https://stats.nba.com/help/glossary/#opp_pitp) | Opponent points in the paint | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
OPP_PTS_PAINT_RANK | Rank by opponent points in the paint | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
[OREB](https://stats.nba.com/help/glossary/#oreb) | Offensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[OREB_PCT](https://stats.nba.com/help/glossary/#orebpct) | Ratio of offensive rebounds to available offensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats** | 'Advanced', 'Four Factors'
OREB_PCT_RANK | Rank by offensive rebound percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
OREB_RANK | Rank by offensive rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[PACE](https://stats.nba.com/help/glossary/#pace) | Possessions per 48 minutes | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
PACE_RANK | Rank by pace | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
[PCT_AST](https://stats.nba.com/help/glossary/#pctast) | % of team's assists while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_AST_RANK | Rank by % of team's assists while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_AST_2PM](https://stats.nba.com/help/glossary/#2fgm_pctast) | % of two-point field goals made that are assisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_AST_2PM_RANK | Rank by % of two-point field goals made that are assisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_AST_3PM](https://stats.nba.com/help/glossary/#3fgm_pctast) | % of three-point field goals made that are assisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_AST_3PM_RANK | Rank by % of three-point field goals made that are assisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_AST_FGM](https://stats.nba.com/help/glossary/#fgm_pctast) | % of field goals made that are assisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_AST_FGM_RANK | Rank by % of field goals made that are assisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_BLK](https://stats.nba.com/help/glossary/#pctblk) | % of team's blocks while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_BLKA](https://stats.nba.com/help/glossary/#pctblka) | % of team's own blocked attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_BLK_RANK | Rank by % of team's blocks while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_BLKA_RANK | Rank by % of team's own blocked attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_DREB](https://stats.nba.com/help/glossary/#pctdreb) | % of team's defensive rebounds while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_DREB_RANK | Rank by % of team's defensive rebounds while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_FG3A](https://stats.nba.com/help/glossary/#pct3pa) | % of team's three-point field goal attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_FG3A_RANK | Rank by % of team's three-point field goal attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_FG3M](https://stats.nba.com/help/glossary/#pct3pm) | % of team's made three-point field goal attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_FG3M_RANK | Rank by % of team's made three-point field goal attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_FGA](https://stats.nba.com/help/glossary/#pctfga) | % of team's field goal attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_FGA_RANK | Rank by % of team's field goal attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_FGA_2PT](https://stats.nba.com/help/glossary/#pctfga_2pt) | % of field goals attempted that are two-point field goal attempts | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_FGA_2PT_RANK | Rank by % of field goals attempted that are two-point field goal attempts | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_FGA_3PT](https://stats.nba.com/help/glossary/#pctfga_3pt) | % of field goals attempted that are three-point field goal attempts | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_FGA_3PT_RANK | Rank by % of field goals attempted that are three-point field goal attempts | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_FGM](https://stats.nba.com/help/glossary/#pctfgm) | % of team's made field goal attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_FGM_RANK | Rank by % of team's made field goal attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_FTA](https://stats.nba.com/help/glossary/#pctfta) | % of team's free throw attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_FTA_RANK | Rank by % of team's free throw attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_FTM](https://stats.nba.com/help/glossary/#pctftm) | % of team's made free throw attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_FTM_RANK | Rank by % of team's made free throw attempts while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_OREB](https://stats.nba.com/help/glossary/#pctoreb) | % of team's offensive rebounds while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_OREB_RANK | % of team's offensive rebounds while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_PF](https://stats.nba.com/help/glossary/#pctpf) | % of team's personal fouls while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_PFD](https://stats.nba.com/help/glossary/#pctpfd) | % of team's personal fouls drawn while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_PF_RANK | Rank by % of team's personal fouls while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_PFD_RANK | Rank by % of team's personal fouls drawn while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_PLUSMINUS](https://stats.nba.com/help/glossary/#diffpct) | Difference between DFG% and FG% | **leaguedashptdefend/LeagueDashPTDefend**, **leaguedashptteamdefend/LeagueDashPtTeamDefend** |
[PCT_PTS](https://stats.nba.com/help/glossary/#pctpts) | % of team's points while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_PTS_RANK | Rank by % of team's points while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_PTS_2PT](https://stats.nba.com/help/glossary/#pctpts_2pt) | % of points that are from two-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_PTS_2PT_MR](https://stats.nba.com/help/glossary/#pctpts_2pt_mr) | % of points that are from mid-range field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_PTS_2PT_MR_RANK | Rank by % of points that are from mid-range field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_PTS_2PT_RANK | Rank by % of points that are from two-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_PTS_3PT](https://stats.nba.com/help/glossary/#pctpts_3pt) | % of points that are from three-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_PTS_3PT_RANK | Rank by % of points that are from three-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_PTS_FB](https://stats.nba.com/help/glossary/#pctpts_fbps) | % of points that are from fast break opportunities | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_PTS_FB_RANK | Rank by % of points that are from fast break opportunities | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_PTS_FT](https://stats.nba.com/help/glossary/#pctpts_ft) | % of points that are from free throws | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_PTS_FT_RANK | Rank by % of points that are from free throws | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_PTS_OFF_TOV](https://stats.nba.com/help/glossary/#pctpts_off_to) | % of points that are off turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_PTS_OFF_TOV_RANK | Rank by % of points that are off turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_PTS_PAINT](https://stats.nba.com/help/glossary/#pctpts_pitp) | % of points that are from the paint | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_PTS_PAINT_RANK | % of points that are from the paint | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_REB | % of team's rebounds while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_REB_RANK | Rank by % of team's rebounds while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_STL](https://stats.nba.com/help/glossary/#pctstl) | % of team's steals while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_STL_RANK | Rank by % of team's steals while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_TOV](https://stats.nba.com/help/glossary/#pcttov) | % of team's turnovers while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
PCT_TOV_RANK | Rank by % of team's turnovers while on court | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Usage'
[PCT_UAST_2PM](https://stats.nba.com/help/glossary/#2fgm_pctuast) | % of two-point field goals made that are unassisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_UAST_2PM_RANK | Rank by % of two-point field goals made that are unassisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_UAST_3PM](https://stats.nba.com/help/glossary/#3fgm_pctuast) | % of three-point field goals made that are unassisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_UAST_3PM_RANK | Rank by % of three-point field goals made that are unassisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PCT_UAST_FGM](https://stats.nba.com/help/glossary/#fgm_pctuast) | % of field goals made that are unassisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
PCT_UAST_FGM_RANK | Rank by % of field goals made that are unassisted | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Scoring'
[PIE](https://stats.nba.com/help/glossary/#pie) | Player Impact Estimate | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
PIE_RANK | Rank by PIE | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
[PF](https://stats.nba.com/help/glossary/#pf) | Personal fouls | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Misc'
[PFD](https://stats.nba.com/help/glossary/#pfd) | Personal fouls drawn | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Misc'
PFD_RANK | Rank by personal fouls drawn | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Misc'
PF_RANK | Rank by personal fouls | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Misc'
PLAYER_HEIGHT | Player height in FT' IN'' format | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** | 
PLAYER_HEIGHT_INCHES | Player height in inches | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
PLAYER_ID | Unique player identifier | **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayershotlocations/ShotLocations**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Scoring', 'Usage'
PLAYER_LAST_TEAM_ABBREVIATION | Last team abbreviated name | **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashptdefend/LeagueDashPTDefend** | 
PLAYER_LAST_TEAM_ID | Last team unique identifier | **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashptdefend/LeagueDashPTDefend** |
PLAYER_NAME | Player first and last name | **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayershotlocations/ShotLocations**, **leaguedashplayerptshot/LeagueDashPTShots**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashptdefend/LeagueDashPTDefend** | 'Base', 'Advanced', 'Misc', 'Scoring', 'Usage'
PLAYER_POSITION | Player position | **leaguedashptdefend/LeagueDashPTDefend** |
PLAYER_WEIGHT | Player weight in pounds | **leaguedashplayerbiostats/LeagueDashPlayerBioStats** |
[PLUS_MINUS](https://stats.nba.com/help/glossary/#+-) | Point differential while on court | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Opponent'
PLUS_MINUS_RANK | Rank by plus minus | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Opponent'
[PTS](https://stats.nba.com/help/glossary/#pts) | Points scored | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[PTS_2ND_CHANCE](https://stats.nba.com/help/glossary/#2nd_pts) | Second chance points | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
PTS_2ND_CHANCE_RANK | Rank by second chance points | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
[PTS_FB](https://stats.nba.com/help/glossary/#fbps) | Fast break points | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
PTS_FB_RANK | Rank by fast break points | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
[PTS_OFF_TOV](https://stats.nba.com/help/glossary/#pts_off_to) | Points off turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
PTS_OFF_TOV_RANK | Rank by points off turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
[PTS_PAINT](https://stats.nba.com/help/glossary/#pitp) | Points in the paint | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
PTS_PAINT_RANK | Rank by points in the paint | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Misc'
PTS_RANK | Rank by points scored | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[REB](https://stats.nba.com/help/glossary/#reb) | Rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[REB_PCT](https://stats.nba.com/help/glossary/#rebpct) | Ratio of rebounds to available rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
REB_PCT_RANK | Rank by rebound percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
REB_RANK | Rank by rebounds | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[STL](https://stats.nba.com/help/glossary/#stl) | Steals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
STL_RANK | Rank by steals | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[TD3](https://stats.nba.com/help/glossary/#td3) | Triple doubles | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
TD3_RANK | Rank by triple doubles | **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
TEAM_ABBREVIATION | Abbreviated team identifier | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayershotlocations/ShotLocations**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashptteamdefend/LeagueDashPtTeamDefend**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage'
TEAM_ID | Unique team identifier | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayershotlocations/ShotLocations**, **leaguedashplayerstats/LeagueDashPlayerStats**, **leaguedashptteamdefend/LeagueDashPtTeamDefend**, **leaguedashteamptshot/LeagueDashPTShots** | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage'
TEAM_NAME | Team name | **leaguedashptteamdefend/LeagueDashPtTeamDefend**, **leaguedashteamptshot/LeagueDashPTShots** | 
[TM_TOV_PCT](https://stats.nba.com/help/glossary/#tovpct) | Ratio of turnovers to possessions | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced', 'Four Factors'
TM_TOV_PCT_RANK | Rank by team turnovers to possessions | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
[TS_PCT](https://stats.nba.com/help/glossary/#tspct) | Shooting percentage accounting for free throws and three-point field goals | **leaguedashlineups/Lineups**, **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
TS_PCT_RANK | Rank by true shooting percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced'
[TOV](https://stats.nba.com/help/glossary/#tov) | Turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
TOV_RANK | Rank by turnovers | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base'
[USG_PCT](https://stats.nba.com/help/glossary/#usgpct) | Ratio of plays used to possessions | **leaguedashplayerbiostats/LeagueDashPlayerBioStats**, **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced', 'Usage'
USG_PCT_RANK | Rank by ratio of plays used to possessions | **leaguedashplayerclutch/LeagueDashPlayerClutch** | 'Advanced', 'Usage'
[W](https://stats.nba.com/help/glossary/#w) | Wins | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage'
[W_PCT](https://stats.nba.com/help/glossary/#winpct) | Winning percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage'
W_PCT_RANK | Rank by winning percentage | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Scoring', 'Opponent', 'Usage'
W_RANK | Rank by wins | **leaguedashlineups/Lineups**, **leaguedashplayerclutch/LeagueDashPlayerClutch**, **leaguedashplayerstats/LeagueDashPlayerStats** | 'Base', 'Advanced', 'Misc', 'Scoring', 'Opponent', 'Usage'