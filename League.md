This section details all endpoints accessible via the `League` class in [league.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/league.py). Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
commonallplayers | Current roster information if the **current_season** flag is '1', historical player information if the **current_season** flag is '0' | CommonAllPlayers
commonteamyears | Start and end dates for teams in league history | TeamYears
commonplayoffseries | Playoff series matchup breakdown by game | PlayoffSeries
franchisehistory | Current and defunct franchise histories, including performance and franchise metadata | FranchiseHistory, DefunctTeams
playerindex | Historical player metadata for all players in league history | PlayerIndex
playoffpicture | Current state of the playoff picture by conference | EastConfPlayoffPicture, WestConfPlayoffPicture, EastConfStandings, WestConfStandings, EastConfRemainingGames, WestConfRemainingGames

## Parameters

The `League` endpoints require the corresponding parameters below:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
LeagueID | league_id | String of a two-digit number corresponding to the league. '00' is the NBA, '10' is the WNBA, '01' is the ABA, and '20' is the G-League | '00', '01', '10', '20' | All
Season | season | String of a two-year season in a YYYY-ZZ format, where the ZZ are the last two digits of the following year. For example, '2017-18' is a valid value of **season** and represents the 2017-18 NBA season | 'YYYY-ZZ' | 'commonallplayers', 'commonplayoffseries'
SeasonID | season_id | String of a year season in a XYYYY format. X indicates the season type ('1' for preseason, '2' for regular season, '4' for the playoffs). For example, '22017' is a valid value of **season_id** and represents the 2017-18 NBA regular season. **season_id** is required by the 'playoffpicture' endpoint. | 'XYYYY' | 'playoffpicture'
IsOnlyCurrentSeason | current_season | Boolean value ('1' or '0') indicating whether only the current season should be returned ('1'). A value of '0' returns all players in league history | '0', '1' | 'commonallplayers'
College | college | College that a player attended |  | 'playerindex'
Country | country | Home country for a player | | 'playerindex'
DraftPick | draft_pick | Overall pick number at which a player was drafted | '1'-'60' | 'playerindex'
DraftRound | draft_round | Round in which a player was drafted | '1', '2' | 'playerindex'
DraftYear | draft_year | Year in which a player was drafted | | 'playerindex'
Height | height | Player height | | 'playerindex'
Weight | weight | Player weight | | 'playerindex'
Historical | historical | Boolean indicator whether to return historical players | '0', '1' | 'playerindex'
SeasonType | season_type | String indicating the type of season for data to be returned | 'Regular Season', 'Pre Season', 'Playoffs', 'All Star' | 'playerindex'
TeamID | team_id | String of a 10-digit integer that uniquely identifies a team for which data is to be returned | | 'playerindex'
PerMode | per_mode | String indicating the type of rate stats to be returned | 'Totals', 'PerGame', 'MinutesPer', 'Per48', 'Per40', 'Per36', 'PerMinute', 'PerPossession', 'PerPlay', 'Per100Possessions', 'Per100Plays'| 'playerindex'
TopX | top_x | Number of stat leaders to return | | 'playerindex'
DateFrom | date_from | String of a date in a MM/DD/YYYY format indicating the start date for which data is to be returned | | 'playerindex'
DateTo | date_to | String of a date in a MM/DD/YYYY format indicating the end date for which data is to be returned | | 'playerindex'
Direction | direction | Direction of sorting | 'ASC', 'DESC' | 'playerindex'
PlayerOrTeam | player_or_team | Indicator to return stats for a player or team | 'P', 'T' | 'playerindex'
Sorter | sorter | Field by which data will be sorted | | 'playerindex'

## Features

The following table contains features returned in each table from all endpoints:

Column | Definition | Endpoint/Table
--- | --- | ---
ABBREVIATION | Abbreviated team name | **commonteamyears/TeamYears**
[AST](https://www.nba.com/stats/help/glossary#ast) | Assists | **playerindex/PlayerIndex**
AWAY | Record on the road | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CLINCHED_CONFERENCE | Boolean indicating if conference is clinched | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CLINCHED_DIVISION | Boolean indicating if division is clinched | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CLINCHED_PLAYOFFS | Boolean indicating if playoffs are clinched | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
COLLEGE | College a player attended | **playerindex/PlayerIndex**
CONF | Conference record | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CONFERENCE | Conference | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**, **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CONF_TITLES | Number of conference titles | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
COUNTRY | Home country of a player | **playerindex/PlayerIndex**
DISPLAY_FIRST_LAST | Player full name | **commonallplayers/CommonAllPlayers**
DISPLAY_LAST_COMMA_FIRST | Player last, first name | **commonallplayers/CommonAllPlayers**
DIV | Division record | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
DIV_TITLES | Number of division titles | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
DRAFT_NUMBER | Overall pick number at which a player was drafted | **playerindex/PlayerIndex**
DRAFT_ROUND | Round in which a player was drafted | **playerindex/PlayerIndex**
DRAFT_YEAR | Year in which a player was drafted | **playerindex/PlayerIndex**
ELIMINATED_PLAYOFFS | Boolean indicating elimination from making the playoffs | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
END_YEAR | Final year of franchise | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
FROM_YEAR | First year on team | **commonallplayers/CommonAllPlayers**, **playerindex/PlayerIndex**
[GAMES](https://stats.nba.com/help/glossary/#g) | Number of games played | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
GAME_ID | Unique game identifier | **commonplayoffseries/PlayoffSeries**
GAME_NUM | Series game number | **commonplayoffseries/PlayoffSeries**
GAMES_PLAYED_FLAG | Boolean ('Y' or 'N') indicating if games were played | **commonallplayers/CommonAllPlayers**
GB | Games back | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
GR_OVER_500 | Games remaining against teams over .500 | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
GR_OVER_500_AWAY | Road games remaining against teams over .500 | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
GR_OVER_500_HOME | Home games remaining against teams over .500 | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
GR_UNDER_500 | Games remaining against teams under .500 | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
GR_UNDER_500_AWAY | Road games remaining against teams under .500 | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
GR_UNDER_500_HOME | Home games remaining against teams under .500 | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
HEIGHT | Player height | **playerindex/PlayerIndex**
HIGH_SEED_RANK | Playoff rank of the higher seed | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
HIGH_SEED_SERIES_L | High seed series losses | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
HIGH_SEED_SERIES_REMAINING_AWAY_G | High seed remaining series away games | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
HIGH_SEED_SERIES_REMAINING_G | High seed remaining series games | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
HIGH_SEED_SERIES_REMAINING_HOME_G | High seed remaining series home games | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
HIGH_SEED_SERIES_W | High seed series wins | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
HIGH_SEED_TEAM | High seed team name | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
HIGH_SEED_TEAM_ID | High seed unique team identifier | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
HOME | Record at home | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
HOME_TEAM_ID | Unique identifier of the home team | **commonplayoffseries/PlayoffSeries**
IS_DEFUNCT | Boolean indicating if a team is defunct | **playerindex/PlayerIndex**
JERSEY_NUMBER | Jersey number for a player | **playerindex/PlayerIndex**
LEAGUE_ID | String of a two-digit number corresponding to the league | **commonteamyears/TeamYears**, **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
LEAGUE_TITLES | Number of league titles | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
[LOSSES](https://stats.nba.com/help/glossary/#l) | Losses | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**, **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
LOW_SEED_RANK | Playoff rank of the lower seed | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
LOW_SEED_TEAM | Low seed team name | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
LOW_SEED_TEAM_ID | Low seed unique team identifier | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
MAX_YEAR | Team end year | **commonteamyears/TeamYears**
MIN_YEAR | Team origin year | **commonteamyears/TeamYears**
[PCT](https://stats.nba.com/help/glossary/#winpct) | Winning percentage | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
PERSON_ID | Unique person identifier | **commonallplayers/CommonAllPlayers**, **playerindex/PlayerIndex**
PLAYERCODE | Alternative unique player identifier | **commonallplayers/CommonAllPlayers**
PLAYER_FIRST_NAME | First name of a player | **playerindex/PlayerIndex**
PLAYER_LAST_NAME | Last name of a player | **playerindex/PlayerIndex**
PLAYER_SLUG | Unique part of web address for a player's page | **playerindex/PlayerIndex**
[PTS](https://www.nba.com/stats/help/glossary#pts) | Points | **playerindex/PlayerIndex**
POSITION | Player position | **playerindex/PlayerIndex**
PO_APPEARANCES | Number of playoff appearances | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
RANK | Standings ranking | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
RANKING_CRITERIA | Criteria used for standings ranking | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
[REB](https://www.nba.com/stats/help/glossary#reb) | Rebounds | **playerindex/PlayerIndex**
REMAINING_AWAY_G | Remaining away games | **playoffpicture/EastConfRemainingGames**, **playoffpicture/WestConfRemainingGames**
REMAINING_G | Remaining games | **playoffpicture/EastConfRemainingGames**, **playoffpicture/WestConfRemainingGames**
REMAINING_HOME_G | Remaining home games | **playoffpicture/EastConfRemainingGames**, **playoffpicture/WestConfRemainingGames**
ROSTERSTATUS | Roster status | **commonallplayers/CommonAllPlayers**
ROSTER_STATUS | Roster status | **playerindex/PlayerIndex**
SERIES_ID | Unique series identifier | **commonplayoffseries/PlayoffSeries**
SOSA_REMAINING | Winning percentage of remaining opponents | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
START_YEAR | First year of franchise | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
STATS_TIMELINE | Timeline covered by stats | **playerindex/PlayerIndex**
TEAM | Team name | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**, **playoffpicture/EastConfRemainingGames**, **playoffpicture/WestConfRemainingGames**
TEAM_ABBREVIATION | Abbreviated team name | **commonallplayers/CommonAllPlayers**, **playerindex/PlayerIndex**
TEAM_CITY | Team city | **commonallplayers/CommonAllPlayers**, **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**, **playerindex/PlayerIndex**
TEAM_CODE | Alternative unique team identifier | **commonallplayers/CommonAllPlayers**
TEAM_ID | Unique team identifier | **commonallplayers/CommonAllPlayers**, **commonteamyears/TeamYears**, **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**, **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**, **playoffpicture/EastConfRemainingGames**, **playoffpicture/WestConfRemainingGames**, **playerindex/PlayerIndex**
TEAM_NAME | Team name | **commonallplayers/CommonAllPlayers**, **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**, **playerindex/PlayerIndex**
TEAM_SLUG | Unique part of a web address for a team | **playerindex/PlayerIndex**
TO_YEAR | Last year on team | **commonallplayers/CommonAllPlayers**, **playerindex/PlayerIndex**
VISITOR_TEAM_ID | Unique identifier of the away team | **commonplayoffseries/PlayoffSeries**
WEIGHT | Player weight | **playerindex/PlayerIndex**
[WINS](https://stats.nba.com/help/glossary/#w) | Wins | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**, **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
[WIN_PCT](https://stats.nba.com/help/glossary/#winpct) | Winning percentage | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
YEARS | Age in years of franchise | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**