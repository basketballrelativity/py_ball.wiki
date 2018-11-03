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
LeagueID | league_id | String of a two-digit number corresponding to the league. '00' is the NBA, '10' is the WNBA, and '01' is the ABA | '00', '01', '10' | All
Season | season | String of a two-year season in a YYYY-ZZ format, where the ZZ are the last two digits of the following year. For example, '2017-18' is a valid value of **season** and represents the 2017-18 NBA season | 'YYYY-ZZ' | 'commonallplayers', 'commonplayoffseries'
SeasonID | season_id | String of a year season in a YYYY format. For example, '2017' is a valid value of **season_id** and represents the 2017-18 NBA season | 'YYYY' | 'playoffpicture'
IsOnlyCurrentSeason | current_season | Boolean value ('1' or '0') indicating whether only the current season should be returned ('1'). A value of '0' returns all players in league history | '0', '1' | 'commonallplayers'

## Features