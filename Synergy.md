This section details all endpoints accessible via the `Synergy` class in [synergy.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/synergy.py). Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
synergyplaytypes | Season Synergy play type stats by player or team | SynergyPlayType

## Parameters

The `Synergy` endpoints require the corresponding parameters below:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
LeagueID | league_id | String of a two-digit number corresponding to the league. '00' is the NBA, '10' is the WNBA, '01' is the ABA, and '20' is the G-League | '00', '01', '10', '20' | All
SeasonYear | season_year | String of a two-year season in a YYYY-ZZ format, where the ZZ are the last two digits of the following year. For example, '2017-18' is a valid value of **season_year** and represents the 2017-18 NBA season | 'YYYY-ZZ' | All
SeasonType | season_type | String indicating the type of season for data to be returned | 'Regular Season', 'Pre Season', 'Playoffs', 'All Star' | All
PerMode | per_mode | String indicating the type of rate stats to be returned | 'Totals', 'PerGame', 'MinutesPer', 'Per48', 'Per40', 'Per36', 'PerMinute', 'PerPossession', 'PerPlay', 'Per100Possessions', 'Per100Plays'| All
PlayerOrTeam | player_or_team | String indicating whether to return data for players ('P') or teams ('T') | 'P', 'T' | All
PlayType | play_type | String indicating the type of play as defined by Synergy | 'Cut', 'Handoff', 'Isolation', 'Misc', 'OffScreen', 'Postup', 'PRBallHandler', 'PRRollman', 'OffRebound', 'Spotup', 'Transition' | All
TypeGrouping | type_grouping | String indicating the side of the ball for the statistics to be returned | 'offensive', 'defensive' | All

## Features

Column | Definition | Endpoint/Table |
--- | --- | ---
SEASON_ID | String of a year season in a XYYYY format. X indicates the season type ('1' for preseason, '2' for regular season, '4' for the playoffs). For example, '22017' is a valid value of **season_id** and represents the 2017-18 NBA regular season. | **synergyplaytypes/SynergyPlayType**
PLAYER_ID | String of an integer corresponding to a player ID for a given player | **synergyplaytypes/SynergyPlayType**
PLAYER_NAME | Name of player | **synergyplaytypes/SynergyPlayType**
TEAM_NAME | Name of team | **synergyplaytypes/SynergyPlayType**
TEAM_ABBREVIATION | Abbreviated team identifier | **synergyplaytypes/SynergyPlayType**
TEAM_ID | Unique team identifier | **synergyplaytypes/SynergyPlayType**
PLAY_TYPE | Synergy play type | **synergyplaytypes/SynergyPlayType**
TYPE_GROUPING | Synergy type grouping, 'Offensive' or 'Defensive' | **synergyplaytypes/SynergyPlayType**
PERCENTILE | Points per possession percentile | **synergyplaytypes/SynergyPlayType**
[GP](https://stats.nba.com/help/glossary/#gp) | Games played | **synergyplaytypes/SynergyPlayType**
POSS_PCT | Percentage of plays of the corresponding play type | **synergyplaytypes/SynergyPlayType**
[PPP](https://stats.nba.com/help/glossary/#ppp) | Points per possession | **synergyplaytypes/SynergyPlayType**
[FG_PCT](https://stats.nba.com/help/glossary/#fgpct) | Field goal percentage | **synergyplaytypes/SynergyPlayType**
FT_POSS_PCT | Free throw frequency | **synergyplaytypes/SynergyPlayType**
TOV_POSS_PCT | Turnover frequency | **synergyplaytypes/SynergyPlayType**
SF_POSS_PCT | Shooting foul drawn frequency | **synergyplaytypes/SynergyPlayType**
PLUSONE_POSS_PCT | And-1 frequency | **synergyplaytypes/SynergyPlayType**
SCORE_POSS_PCT | Scoring frequency | **synergyplaytypes/SynergyPlayType**
[EFG_PCT](https://stats.nba.com/help/glossary/#efgpct) | Effective field goal percentage | **synergyplaytypes/SynergyPlayType**
[POSS](https://stats.nba.com/help/glossary/#poss) | Possessions | **synergyplaytypes/SynergyPlayType**
[PTS](https://stats.nba.com/help/glossary/#pts) | Points | **synergyplaytypes/SynergyPlayType**
[FGM](https://stats.nba.com/help/glossary/#fgm) | Field goals made | **synergyplaytypes/SynergyPlayType**
[FGA](https://stats.nba.com/help/glossary/#fga) | Field goals attempted | **synergyplaytypes/SynergyPlayType**
FGMX | Field goals missed | **synergyplaytypes/SynergyPlayType**