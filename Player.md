This section details all endpoints accessible via the `Player` class in [player.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/player.py). Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
playercareerstats | Season and career stats for a given player, broken down by season type (including college) | SeasonTotalsRegularSeason, CareerTotalsRegularSeason, SeasonTotalsPostSeason, CareerTotalsPostSeason, SeasonTotalsAllStarSeason, CareerTotalsAllStarSeason, SeasonTotalsCollegeSeason, 'CareerTotalsCollegeSeason, SeasonRankingsRegularSeason, SeasonRankingsPostSeason
playercompare | Individual and combined (overall) statistics for a given list of players and opposing players | OverallCompare, Individual
playerdashboardbyclutch | Traditional and rank statistics broken down by different definitions of clutch for a player | 
playerdashboardbygamesplits | Traditional and rank statistics broken down by different splits (half, quarter, and score differential) | 
playerdashboardbygeneralsplits | Traditional and rank statistics broken down by different splits (win/loss, location, month, pre/post All-Star, days rest) | 
playerdashboardbylastngames | Traditional and rank statistics broken down by the number of n recent games and game number bins | 
playerdashboardbyopponent | Traditional and rank statistics broken down by opponent splits (conference, division, and individual team) | 
playerdashboardbyshootingsplits | Traditional and rank statistics broken down by shooting splits (shot distance, shot area, assisted/unassisted, shot type, and indivdual assistant) | 
playerdashboardbyteamperformance | Traditional and rank statistics broken down by team performance splits (win/loss, score differential, points for, and points against) | 
playerdashboardbyyearoveryear | Traditional and rank statistics broken down by year | 
playerdashptpass | Shooting statistics for passes to and from a player broken down by teammates |
playerdashptreb | Rebound statistics broken down by shot type, contesting players, and shot/rebound distance |
playerdashptshotdefend | Defensive statistics broken down by shot type/distance | 
playerdashptshots | Shooting statistics broken down by shot type, shot clock time, number of tribbles, defender proximity, and length of touch |
playergamelog | Game log statistics for a given year |
playerprofilev2 | Career and season summary statistics broken down by season type |
playervsplayer | Player statistics versus a given opponent player broken down by several shooting related splits (shot distance and area) |
shotchartdetail | Player and league shot chart data giving results and location-related information for several player actions, such as shots and fouls | 

## Parameters

The `Player` endpoints require the corresponding parameters below:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
LeagueID | league_id | String of a two-digit number corresponding to the league. '00' is the NBA, '10' is the WNBA, and '01' is the ABA | '00', '01', '10' | All
PlayerID | player_id | String of an integer corresponding to a player ID for a given player | | All
PlayerIDList | player_id_list | String of a comma-separated list of player IDs for player comparisons to the players given in **vs_player_id_list** | | 'playercompare'
VsPlayerIDList | vs_player_id_list | String of a comma-separated list of player IDs for player comparisons to the players given in **player_id_list** | | 'playercompare'
PerMode | per_mode | String indicating the type of rate stats to be returned | 'Totals', 'PerGame', 'MinutesPer', 'Per48', 'Per40', 'Per36', 'PerMinute', 'PerPossession', 'PerPlay', 'Per100Possessions', 'Per100Plays'| 'playercareerstats', 'playercompare', 'playerdashboardbyclutch', 'playerdashboardbygamesplits', 'playerdashboardbygeneralsplits', 'playerdashboardbylastngames', 'playerdashboardbyopponent', 'playerdashboardbyshootingsplits', 'playerdashboardbyteamperformance', 'playerdashboardbyyearoveryear', 'playerdashptpass', 'playerdashptreb', 'playerdashptshotdefend', 'playerdashptshots', 'playerprofilev2', 'playervsplayer', 'shotchartdetail'
PlusMinus | plus_minus | String representing a Boolean value that indicates whether the values being returned should be in plus-minus form. | 'Y', 'N' | 'playercompare', 'playerdashboardbyclutch', 'playerdashboardbygamesplits', 'playerdashboardbygeneralsplits', 'playerdashboardbylastngames', 'playerdashboardbyopponent', 'playerdashboardbyshootingsplits', 'playerdashboardbyteamperformance', 'playerdashboardbyyearoveryear', 'playervsplayer', 'shotchartdetail'
Rank | rank | String representing a Boolean value that indicates whether the values being returned should be in rank form | 'Y', 'N' | 'playercompare', 'playerdashboardbyclutch', 'playerdashboardbygamesplits', 'playerdashboardbygeneralsplits', 'playerdashboardbylastngames', 'playerdashboardbyopponent', 'playerdashboardbyshootingsplits', 'playerdashboardbyteamperformance', 'playerdashboardbyyearoveryear', 'playervsplayer', 'shotchartdetail'
PaceAdjust | pace_adjust | String representing a Boolean value that indicates whether the values being returned should be pace-adjusted | 'Y', 'N' | 'playercompare', 'playerdashboardbyclutch', 'playerdashboardbygamesplits', 'playerdashboardbygeneralsplits', 'playerdashboardbylastngames', 'playerdashboardbyopponent', 'playerdashboardbyshootingsplits', 'playerdashboardbyteamperformance', 'playerdashboardbyyearoveryear', 'playervsplayer', 'shotchartdetail'
MeasureType | measure_type | String indicating the set of statistics to be returned | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent', 'Usage', 'Defense' | 'playercompare', 'playerdashboardbyclutch', 'playerdashboardbygamesplits', 'playerdashboardbygeneralsplits', 'playerdashboardbylastngames', 'playerdashboardbyopponent', 'playerdashboardbyshootingsplits', 'playerdashboardbyteamperformance', 'playerdashboardbyyearoveryear', 'playervsplayer', 'shotchartdetail'
Period | period | String of an integer value that corresponds to a desired quarter for data to be returned. A value of '0' returns data across all quarters | '0' or string of positive integer | 'playercompare', 'playerdashboardbyclutch', 'playerdashboardbygamesplits', 'playerdashboardbygeneralsplits', 'playerdashboardbylastngames', 'playerdashboardbyopponent', 'playerdashboardbyshootingsplits', 'playerdashboardbyteamperformance', 'playerdashboardbyyearoveryear', 'playerdashptreb','playerdashptshotdefend', 'playerdashptshots', 'playervsplayer', 'shotchartdetail'
VsConference | vs_conference | String indicating the conference of the opposing team for data to be returned. An empty string returns data across all conferences | 'East', 'West', '' | 'playercompare', 'playerdashboardbyclutch', 'playerdashboardbygamesplits', 'playerdashboardbygeneralsplits', 'playerdashboardbylastngames', 'playerdashboardbyopponent', 'playerdashboardbyshootingsplits', 'playerdashboardbyteamperformance', 'playerdashboardbyyearoveryear', playerdashptpass, 'playerdashptreb', 'playerdashptshotdefend', 'playerdashptshots', 'playervsplayer', 'shotchartdetail'

## Features

The following table contains features returned in each table from all endpoints.

Column | Definition | Endpoint/Table
--- | --- | ---