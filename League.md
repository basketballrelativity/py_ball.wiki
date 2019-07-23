This section details all endpoints accessible via the `League` class in [league.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/league.py). Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
commonallplayers | Current roster information if the **current_season** flag is '1', historical player information if the **current_season** flag is '0' | CommonAllPlayers
commonteamyears | Start and end dates for teams in league history | TeamYears
commonplayoffseries | Playoff series matchup breakdown by game | PlayoffSeries
franchisehistory | Current and defunct franchise histories, including performance and franchise metadata | FranchiseHistory, DefunctTeams
playoffpicture | Current state of the playoff picture by conference | EastConfPlayoffPicture, WestConfPlayoffPicture, EastConfStandings, WestConfStandings, EastConfRemainingGames, WestConfRemainingGames

## Parameters

The `League` endpoints require the corresponding parameters below:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
LeagueID | league_id | String of a two-digit number corresponding to the league. '00' is the NBA, '10' is the WNBA, '01' is the ABA, and '20' is the G-League | '00', '01', '10', '20' | All
Season | season | String of a two-year season in a YYYY-ZZ format, where the ZZ are the last two digits of the following year. For example, '2017-18' is a valid value of **season** and represents the 2017-18 NBA season | 'YYYY-ZZ' | 'commonallplayers', 'commonplayoffseries'
SeasonID | season_id | String of a year season in a XYYYY format. X indicates the season type ('1' for preseason, '2' for regular season, '4' for the playoffs). For example, '22017' is a valid value of **season_id** and represents the 2017-18 NBA regular season. **season_id** is required by the 'playoffpicture' endpoint. | 'XYYYY' | 'playoffpicture'
IsOnlyCurrentSeason | current_season | Boolean value ('1' or '0') indicating whether only the current season should be returned ('1'). A value of '0' returns all players in league history | '0', '1' | 'commonallplayers'

## Features

The following table contains features returned in each table from all endpoints:

Column | Definition | Endpoint/Table
--- | --- | ---
ABBREVIATION | Abbreviated team name | **commonteamyears/TeamYears**
AWAY | Record on the road | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CLINCHED_CONFERENCE | Boolean indicating if conference is clinched | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CLINCHED_DIVISION | Boolean indicating if division is clinched | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CLINCHED_PLAYOFFS | Boolean indicating if playoffs are clinched | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CONF | Conference record | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CONFERENCE | Conference | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**, **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
CONF_TITLES | Number of conference titles | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
DISPLAY_FIRST_LAST | Player full name | **commonallplayers/CommonAllPlayers**
DISPLAY_LAST_COMMA_FIRST | Player last, first name | **commonallplayers/CommonAllPlayers**
DIV | Division record | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
DIV_TITLES | Number of division titles | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
ELIMINATED_PLAYOFFS | Boolean indicating elimination from making the playoffs | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
END_YEAR | Final year of franchise | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
FROM_YEAR | First year on team | **commonallplayers/CommonAllPlayers**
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
LEAGUE_ID | String of a two-digit number corresponding to the league | **commonteamyears/TeamYears**, **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
LEAGUE_TITLES | Number of league titles | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
[LOSSES](https://stats.nba.com/help/glossary/#l) | Losses | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**, **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
LOW_SEED_RANK | Playoff rank of the lower seed | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
LOW_SEED_TEAM | Low seed team name | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
LOW_SEED_TEAM_ID | Low seed unique team identifier | **playoffpicture/EastConfPlayoffPicture**, **playoffpicture/WestConfPlayoffPicture**
MAX_YEAR | Team end year | **commonteamyears/TeamYears**
MIN_YEAR | Team origin year | **commonteamyears/TeamYears**
[PCT](https://stats.nba.com/help/glossary/#winpct) | Winning percentage | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
PERSON_ID | Unique person identifier | **commonallplayers/CommonAllPlayers**
PLAYERCODE | Alternative unique player identifier | **commonallplayers/CommonAllPlayers**
PO_APPEARANCES | Number of playoff appearances | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
RANK | Standings ranking | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
RANKING_CRITERIA | Criteria used for standings ranking | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
REMAINING_AWAY_G | Remaining away games | **playoffpicture/EastConfRemainingGames**, **playoffpicture/WestConfRemainingGames**
REMAINING_G | Remaining games | **playoffpicture/EastConfRemainingGames**, **playoffpicture/WestConfRemainingGames**
REMAINING_HOME_G | Remaining home games | **playoffpicture/EastConfRemainingGames**, **playoffpicture/WestConfRemainingGames**
ROSTERSTATUS | Roster status | **commonallplayers/CommonAllPlayers**
SERIES_ID | Unique series identifier | **commonplayoffseries/PlayoffSeries**
SOSA_REMAINING | Winning percentage of remaining opponents | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
START_YEAR | First year of franchise | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
TEAM | Team name | **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**, **playoffpicture/EastConfRemainingGames**, **playoffpicture/WestConfRemainingGames**
TEAM_ABBREVIATION | Abbreviated team name | **commonallplayers/CommonAllPlayers**
TEAM_CITY | Team city | **commonallplayers/CommonAllPlayers**, **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
TEAM_CODE | Alternative unique team identifier | **commonallplayers/CommonAllPlayers**
TEAM_ID | Unique team identifier | **commonallplayers/CommonAllPlayers**, **commonteamyears/TeamYears**, **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**, **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**, **playoffpicture/EastConfRemainingGames**, **playoffpicture/WestConfRemainingGames**
TEAM_NAME | Team name | **commonallplayers/CommonAllPlayers**, **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
TO_YEAR | Last year on team | **commonallplayers/CommonAllPlayers**
VISITOR_TEAM_ID | Unique identifier of the away team | **commonplayoffseries/PlayoffSeries**
[WINS](https://stats.nba.com/help/glossary/#w) | Wins | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**, **playoffpicture/EastConfStandings**, **playoffpicture/WestConfStandings**
[WIN_PCT](https://stats.nba.com/help/glossary/#winpct) | Winning percentage | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**
YEARS | Age in years of franchise | **franchisehistory/FranchiseHistory**, **franchisehistory/DefunctTeams**