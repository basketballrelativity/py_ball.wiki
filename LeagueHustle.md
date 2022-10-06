This section details all endpoints accessible via the `LeagueHustle` class in [league_hustle.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/league_hustle.py). Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
leaguehustlestatsplayer | Hustle-related statistics by player | HustleStatsPlayer
leaguehustlestatsteam | Hustle-related statistics by team | HustleStatsTeam

## Parameters

The `LeagueHustle` endpoints require the corresponding parameters below:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
LeagueID | league_id | String of a two-digit number corresponding to the league. '00' is the NBA, '10' is the WNBA, '01' is the ABA, and '20' is the G-League | '00', '01', '10', '20' | All
PerMode | per_mode | String indicating the type of rate stats to be returned | 'Totals', 'PerGame', 'MinutesPer', 'Per48', 'Per40', 'Per36', 'PerMinute', 'PerPossession', 'PerPlay', 'Per100Possessions', 'Per100Plays'| All
PlusMinus | plus_minus | String representing a Boolean value that indicates whether the values being returned should be in plus-minus form. | 'Y', 'N' | All
Rank | rank | String representing a Boolean value that indicates whether the values being returned should be in rank form. Flip to 'N' for 'leaguedashptstats' | 'Y', 'N' | All
PaceAdjust | pace_adjust | String representing a Boolean value that indicates whether the values being returned should be pace-adjusted | 'Y', 'N' | All
MeasureType | measure_type | String indicating the set of statistics to be returned | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage', 'Defense' | All
Period | period | String of an integer value that corresponds to a desired quarter for data to be returned. A value of '0' returns data across all quarters | '0' or string of positive integer | All
VsConference | vs_conference | String indicating the conference of the opposing team for data to be returned. An empty string returns data across all conferences | 'East', 'West', '' | All
LastNGames | last_n_games | String of an integer indicating the desired number of most recent games for data to be returned. A value of '0' returns data across all previous games, subject to other constraints in the API call | '0' or string of positive integer | All
TeamID | team_id | String of a 10-digit integer that uniquely identifies a team for which data is to be returned |   | All
Location | location | String indicating the game location for the data to be returned. An empty string returns data across both home and road games | 'Home', 'Road', '' | All
Outcome | outcome | String indicating the game outcome for the data to be returned. An empty string returns data across both wins and losses | 'W', 'L', '' | All
DateFrom | date_from | String of a date in a MM/DD/YYYY format indicating the start date for which data is to be returned | MM/DD/YYYY | All
DateTo | date_to | String of a date in a MM/DD/YYYY format indicating the end date for which data is to be returned | MM/DD/YYYY | All
OpponentTeamID | opp_team_id | String of a 10-digit integer that uniquely identifies an opposing team for which data is to be returned | | All
Season | season | String of a two-year season in a YYYY-ZZ format, where the ZZ are the last two digits of the following year. For example, '2017-18' is a valid value of **season** and represents the 2017-18 NBA season | 'YYYY-ZZ' | All
VsDivision | vs_division | String indicating the division of the opposing team for data to be returned. An empty string returns data across all divisions. The 'East' and 'West' values correspond to conferences | 'Atlantic', 'Central', 'Northwest', 'Pacific', 'Southeast', 'Southwest', 'East', 'West',  '' | All
GameSegment | game_segment | String indicating the section of a game for data to be returned. An empty string returns data across all game segments | 'First Half', 'Overtime', 'Second Half', '' | All
Month | month | String of an integer corresponding to a month for data to be returned. A value of '0' returns data across all months | '0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11', '12' | All
SeasonType | season_type | String indicating the type of season for data to be returned | 'Regular Season', 'Pre Season', 'Playoffs', 'All Star' | All
SeasonSegment | season_segment | String indicating the section of the season for data to be returned. An empty string returns data across all season segments | 'Pre All-Star', 'Post All-Star', '' | All
GameScope | game_scope | String indicating the recency of the data to be returned. An empty string returns data across all past games, subject to other constraints in the API call | 'Yesterday', 'Last 10', '' | All
PlayerExperience | player_experience | String indicating the level of player experience for data to be returned. An empty string returns data across all levels of player experience | 'Rookie', 'Sophomore', 'Veteran', '' | All
PlayerPosition | player_position | String indicating the player position for data to be returned. An empty string returns data across all player positions | 'F', 'C', 'G', 'C-F', 'F-C', 'F-G', 'G-F', '' | All
StarterBench | starters_bench | String indicating whether data should be returned for either or both starters or bench players. An empty string returns data across both starters and bench players | 'Starters', 'Bench', '' | All
PORound | po_round | Playoff round | 1, 2, 3, 4 | All
ShotClockRange | shot_clock_rank | Shot clock range | "24-22", "22-18", "18-15", "15-7", "7-4", "4-0" | All
TwoWay | two_way | Boolean indicating whether to return data for players on two-way contracts | All
DraftPick | draft_pick | String indicating overall draft pick number | leaguehustlestatsplayer
DraftYear | draft_year | String indicating draft year | leaguehustlestatsplayer
Height | height | Player height | leaguehustlestatsplayer
Weight | weight | Player weight | leaguehustlestatsplayer

The following table contains features returned in each table from all endpoints.

Column | Definition | Endpoint/Table
--- | --- | ---
AGE | Player age | **leaguehustlestatsplayer/HustleStatsPlayer**
[BOXOUTS](https://www.nba.com/stats/help/glossary/#boxouts) | The number of boxouts by a player or team | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
BOX_OUT_PLAYER_REBS | The number of rebounds by a player on boxouts by the same player | **leaguehustlestatsplayer/HustleStatsPlayer**
BOX_OUT_PLAYER_TEAM_REBS | The number of team rebounds on boxouts by a player or team | **leaguehustlestatsplayer/HustleStatsPlayer**
[CHARGES_DRAWN](https://www.nba.com/stats/help/glossary/#charges_drawn) | The number of charges drawn by a player or team | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[CONTESTED_SHOTS](https://www.nba.com/stats/help/glossary/#contested_shots) | The number of times a player or team contests a shot | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
CONTESTED_SHOTS_2PT | The number of times a player or team contests a two-point shot | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
CONTESTED_SHOTS_3PT | The number of times a player or team contests a three-point shot | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[DEF_BOXOUTS](https://www.nba.com/stats/help/glossary/#boxouts) | The number of defensive boxouts by a player or team | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[DEF_LOOSE_BALLS_RECOVERED](https://www.nba.com/stats/help/glossary/#loose_balls_recovered) | Loose balls recovered while on defense | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[DEFLECTIONS](https://www.nba.com/stats/help/glossary/#deflections) | The number of times a player or team touches a non-shot attempt | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[G](https://stats.nba.com/help/glossary/#g) | Games | **leaguehustlestatsplayer/HustleStatsPlayer**
[LOOSE_BALLS_RECOVERED](https://www.nba.com/stats/help/glossary/#loose_balls_recovered) | Loose balls recovered | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[MIN](https://stats.nba.com/help/glossary/#min) | Minutes played | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[OFF_BOXOUTS](https://www.nba.com/stats/help/glossary/#boxouts) | The number of offensive boxouts by a player or team | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[OFF_LOOSE_BALLS_RECOVERED](https://www.nba.com/stats/help/glossary/#loose_balls_recovered) | Loose balls recovered while on offense | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[PCT_BOX_OUTS_DEF](https://www.nba.com/stats/help/glossary/#boxouts) | The percentage of boxouts on potential defensive rebounds | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[PCT_BOX_OUTS_OFF](https://www.nba.com/stats/help/glossary/#boxouts) | The percentage of boxouts on potential offensive rebounds | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[PCT_BOX_OUTS_REB](https://www.nba.com/stats/help/glossary/#boxouts) | The percentage of rebounds secured by a player on boxouts by the same player | **leaguehustlestatsplayer/HustleStatsPlayer**
[PCT_BOX_OUTS_TEAM_REB](https://www.nba.com/stats/help/glossary/#boxouts) | The percentage of rebounds secured on team boxouts | **leaguehustlestatsplayer/HustleStatsPlayer**
[PCT_LOOSE_BALLS_RECOVERED](https://www.nba.com/stats/help/glossary/#loose_balls_recovered) | Percentage of available loose balls recovered | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[PCT_LOOSE_BALLS_RECOVERED_DEF](https://www.nba.com/stats/help/glossary/#loose_balls_recovered) | Percentage of available defensive loose balls recovered | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
[PCT_LOOSE_BALLS_RECOVERED_OFF](https://www.nba.com/stats/help/glossary/#loose_balls_recovered) | Percentage of available offensive loose balls recovered | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
PLAYER_ID | Unique player identifier | **leaguehustlestatsplayer/HustleStatsPlayer**
PLAYER_NAME | Player first and last name | **leaguehustlestatsplayer/HustleStatsPlayer**
[SCREEN_ASSISTS](https://www.nba.com/stats/help/glossary/#sast) | The number of times a player or team sets a screen for a teammate that immediately makes a field goal | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
SCREEN_AST_PTS | The number of points scored on screen assists by a player or team | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
TEAM_ID | Unique team identifier | **leaguehustlestatsplayer/HustleStatsPlayer**, **leaguehustlestatsteam/HustleStatsTeam**
TEAM_ABBREVIATION | Abbreviated team identifier | **leaguehustlestatsplayer/HustleStatsPlayer**
TEAM_NAME | Team name | **leaguehustlestatsteam/HustleStatsTeam**