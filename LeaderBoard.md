This section details all endpoints accessible via the `LeaderBoard` class in [leaderboard.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/leaderboard.py). Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
homepageleaders | Top 5 leaders in a number of statistical categories | HomePageLeaders, LeagueAverage, LeagueMax
homepagev2 | Groups of top 5 leaders in statistical categories related to a given concept | HomePageStat1, HomePageStat2, HomePageStat3, HomePageStat4, HomePageStat5, HomePageStat6, HomePageStat7, HomePageStat8
leaderstiles | Top 5 leaders in a number of statistical categories, some included in 'homepageleaders' and some not | LeadersTiles, AllTimeSeasonHigh, LastSeasonHigh, LowSeasonHigh
leagueleaders | Longer list of league leaders in a number of statistical categories | LeagueLeaders

## Parameters

The `LeaderBoard` endpoints require the corresponding parameters below:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
LeagueID | league_id | String of a two-digit number corresponding to the league. '00' is the NBA, '10' is the WNBA, and '01' is the ABA. Draft data is only available for the NBA | '00' | All
StatCategory | stat_category | StatCategory in the API. String corresponding to the **stat_category** desired in the API response | 'Points', 'Rebounds', 'Assists', 'Defense', 'Clutch', 'Playmaking', 'Efficiency', 'Fast Break', 'Scoring Breakdown' | homepageleaders
StatCategory | stat_category_ll | String corresponding to the **stat_category** desired in the API response | 'MIN', 'FGM', 'FGA', 'FG_PCT', 'FG3M', 'FG3A', 'FG3_PCT', 'FTM', 'FTA', 'FT_PCT', 'OREB', 'DREB', 'REB', 'AST', 'STL', 'BLK', 'TOV', 'PTS', 'EFF' | leagueleaders
StatType | stat_type | String corresponding to the **stat_type** desired in the API response | 'Traditional', 'Advanced', 'Tracking' | homepagev2
Stat | stat | String corresponding to the **stat** desired in the API response | 'PTS', 'REB', 'AST', 'FG_PCT', 'FT_PCT', 'FG3_PCT', 'STL', 'BLK' | leaderstiles
Season | season | Season in the API. String of a two-year season in a YYYY-ZZ format, where the ZZ are the last two digits of the following year. For example, '2017-18' is a valid value of **season** and represents the 2017-18 NBA season | 'YYYY-ZZ' | All
SeasonType | season_type | String indicating the type of season for which data is desired | 'Regular Season', 'Pre Season', 'Playoffs' | All
PlayerOrTeam | player_or_team | String indicating whether data returned is for 'Player' or 'Team' leaders | 'Player', 'Team' | All
GameScope | game_scope | String indicating the period of time for which data is desired | 'Season', 'Last 10', 'Yesterday', 'Finals' | All
PlayerScope | player_scope | String indicating the type of players for which data is desired | 'All Players', 'Rookies' | All
PerMode | per_mode | String indicating the rate of the statistics to be returned | 'Totals', 'PerGame', 'Per48' | leagueleaders
Scope | scope | String indicating the type of players for which data is desired. This is nearly identical to **player_scope** above, but for the 'leagueleaders' endpoint | 'S' (All players), 'Rookies' | leagueleaders

## Features

Depending on the values of the parameters above, the features returned in the tables are different. The following table contains features returned in each table from all endpoints:

Column | Definition | Endpoint/Table
--- | --- | ---
EFG_PCT | | **homepageleaders/HomePageLeaders**
FG3_PCT | | **homepageleaders/HomePageLeaders**
FG_PCT | | **homepageleaders/HomePageLeaders**
FT_PCT | | **homepageleaders/HomePageLeaders**
PLAYER | | **homepageleaders/HomePageLeaders**
PLAYERID | | **homepageleaders/HomePageLeaders**
PTS | | **homepageleaders/HomePageLeaders**
PTS_PER48 | | **homepageleaders/HomePageLeaders**
RANK | | **homepageleaders/HomePageLeaders**
TEAM_ABBREVIATION | | **homepageleaders/HomePageLeaders**
TEAM_ID | | **homepageleaders/HomePageLeaders**
TEAM_NAME | | **homepageleaders/HomePageLeaders**
TS_PCT | | **homepageleaders/HomePageLeaders**