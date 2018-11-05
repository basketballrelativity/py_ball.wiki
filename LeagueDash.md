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
Season | season | String of a two-year season in a YYYY-ZZ format, where the ZZ are the last two digits of the following year. For example, '2017-18' is a valid value of **season** and represents the 2017-18 NBA season | 'YYYY-ZZ' | 'leaguedashplayerbiostats', 'leaguedashplayerptshot', 'leaguedashteamptshot', 'leaguedashptdefend', 'leaguedashptteamdefend'

## Features

The following table contains features returned in each table from all endpoints:

Column | Definition | Endpoint/Table
--- | --- | ---