This section details all endpoints accessible via the `Player` class in [player.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/player.py). Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
playercareerstats | Season and career stats for a given player, broken down by season type (including college) | SeasonTotalsRegularSeason, CareerTotalsRegularSeason, SeasonTotalsPostSeason, CareerTotalsPostSeason, SeasonTotalsAllStarSeason, CareerTotalsAllStarSeason, SeasonTotalsCollegeSeason, CareerTotalsCollegeSeason, SeasonRankingsRegularSeason, SeasonRankingsPostSeason
playercompare | Individual and combined (overall) statistics for a given list of players and opposing players | OverallCompare, Individual
playerdashboardbyclutch | Traditional and rank statistics broken down by different definitions of clutch for a player | OverallPlayerDashboard, Last5Min5PointPlayerDashboard, Last3Min5PointPlayerDashboard, Last1Min5PointPlayerDashboard, Last30Sec3PointPlayerDashboard, Last10Sec3PointPlayerDashboard, Last5MinPlusMinus5PointPlayerDashboard, Last3MinPlusMinus5PointPlayerDashboard, Last1MinPlusMinus5PointPlayerDashboard, Last30Sec3Point2PlayerDashboard, Last10Sec3Point2PlayerDashboard
playerdashboardbygamesplits | Traditional and rank statistics broken down by different splits (half, quarter, and score differential) | OverallPlayerDashboard, ByHalfPlayerDashboard, ByPeriodPlayerDashboard, ByScoreMarginPlayerDashboard, ByActualMarginPlayerDashboard
playerdashboardbygeneralsplits | Traditional and rank statistics broken down by different splits (win/loss, location, month, pre/post All-Star, days rest) | OverallPlayerDashboard, LocationPlayerDashboard, WinsLossesPlayerDashboard, MonthPlayerDashboard, PrePostAllStarPlayerDashboard, StartingPosition, DaysRestPlayerDashboard
playerdashboardbylastngames | Traditional and rank statistics broken down by the number of n recent games and game number bins | OverallPlayerDashboard, Last5PlayerDashboard, Last10PlayerDashboard, Last15PlayerDashboard, Last20PlayerDashboard, GameNumberPlayerDashboard
playerdashboardbyopponent | Traditional and rank statistics broken down by opponent splits (conference, division, and individual team) | OverallPlayerDashboard, ConferencePlayerDashboard, DivisionPlayerDashboard, OpponentPlayerDashboard
playerdashboardbyshootingsplits | Traditional and rank statistics broken down by shooting splits (shot distance, shot area, assisted/unassisted, shot type, and indivdual assistant) | OverallPlayerDashboard, Shot5FTPlayerDashboard, Shot8FTPlayerDashboard, ShotAreaPlayerDashboard, AssitedShotPlayerDashboard, ShotTypeSummaryPlayerDashboard, ShotTypePlayerDashboard, AssistedBy
playerdashboardbyteamperformance | Traditional and rank statistics broken down by team performance splits (win/loss, score differential, points for, and points against) | OverallPlayerDashboard, ScoreDifferentialPlayerDashboard, PointsScoredPlayerDashboard, PontsAgainstPlayerDashboard
playerdashboardbyyearoveryear | Traditional and rank statistics broken down by year | OverallPlayerDashboard, ByYearPlayerDashboard
playerdashptpass | Shooting statistics for passes to and from a player broken down by teammates | PassesMade, PassesReceived
playerdashptreb | Rebound statistics broken down by shot type, contesting players, and shot/rebound distance | OverallRebounding, ShotTypeRebounding, NumContestedRebounding, ShotDistanceRebounding, RebDistanceRebounding
playerdashptshotdefend | Defensive statistics broken down by shot type/distance | DefendingShots
playerdashptshots | Shooting statistics broken down by shot type, shot clock time, number of tribbles, defender proximity, and length of touch | Overall, GeneralShooting, ShotClockShooting, DribbleShooting, ClosestDefenderShooting, ClosestDefender10ftPlusShooting, TouchTimeShooting
playergamelog | Game log statistics for a given year | PlayerGameLog
playerprofilev2 | Career and season summary statistics broken down by season type | SeasonTotalsRegularSeason, CareerTotalsRegularSeason, SeasonTotalsPostSeason, CareerTotalsPostSeason, SeasonTotalsAllStarSeason, CareerTotalsAllStarSeason, SeasonTotalsCollegeSeason, CareerTotalsCollegeSeason, SeasonTotalsPreseason, CareerTotalsPreseason, SeasonRankingsRegularSeason, SeasonRankingsPostSeason, SeasonHighs, CareerHighs, NextGame
playervsplayer | Player statistics versus a given opponent player broken down by several shooting related splits (shot distance and area) | Overall, OnOffCourt, ShotDistanceOverall, ShotDistanceOnCourt, ShotDistanceOffCourt, ShotAreaOverall, ShotAreaOnCourt, ShotAreaOffCourt, PlayerInfo, VsPlayerInfo
shotchartdetail | Player and league shot chart data giving results and location-related information for several player actions, such as shots and fouls | Shot_Chart_Detail, LeagueAverages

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

Certain endpoints ('playercompare', 'leaguedashplayerclutch', 'leaguedashplayershotlocations', 'leaguedashplayerstats') require the `MeasureType` parameter, which changes the schema of the table returned. When this occurs, the `MeasureType` column in the features table will show the value for which the feature is returned. The table below shows the valid values of MeasureType for each endpoint:

Endpoint | Valid MeasureType values
--- | ---
'leaguedashlineups' | 'Base', 'Advanced', 'Misc', 'Four Factors', 'Scoring', 'Opponent'
'leaguedashplayerclutch' | 'Base', 'Advanced', 'Misc', 'Scoring', 'Usage'
'leaguedashplayershotlocations' | 'Base', 'Opponent'
'leaguedashplayerstats' | 'Base', 'Advanced', 'Misc', 'Scoring', 'Usage', 'Defense'

The following table contains features returned in each table from all endpoints.

Column | Definition | Endpoint/Table | MeasureType
--- | --- | --- | ---
[AST](https://stats.nba.com/help/glossary/#ast) | Assists | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[AST_PCT](https://stats.nba.com/help/glossary/#astpct) | Ratio of player assists to teammate field goals made | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
AST_PCT_RANK | Rank by assist percentage | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[AST_RATIO](https://stats.nba.com/help/glossary/#ast_ratio) | Assists per 100 possessions | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
AST_RATIO_RANK | Rank by assist ratio | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[AST_TO](https://stats.nba.com/help/glossary/#astto) | Ratio of assists to turnovers | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
AST_TO_RANK | Rank by assist to turnover ratio | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[BLK](https://stats.nba.com/help/glossary/#blk) | Blocks | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base, Misc
[BLKA](https://stats.nba.com/help/glossary/#blka) | Blocks against | **playercompare/OverallCompare**, **playercompare/Individual** | Base, Misc
BLKA_RANK | Rank by blocks against | **playercompare/Individual** | Misc
BLK_RANK | Rank by blocks | **playercompare/Individual** | Misc
[DEF_RATING](https://stats.nba.com/help/glossary/#defrtg) | Points allowed per 100 possessions | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
DEF_RATING_RANK | Rank by defensive rating | **playercompare/OverallCompare**, **playercompare/Individual** | 'Advanced'
DESCRIPTION | Textual description of the statistics returned in the table | **playercompare/OverallCompare**, **playercompare/Individual** | Base, Advanced, Misc, Scoring, Usage
[DREB](https://stats.nba.com/help/glossary/#dreb) | Defensive rebounds | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[DREB_PCT](https://stats.nba.com/help/glossary/#drebpct) | Ratio of defensive rebounds to available defensive rebounds | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
DREB_PCT_RANK | Rank by defensive rebound percentage | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[EFG_PCT](https://stats.nba.com/help/glossary/#efgpct) | Weighted field goal percentage with 3-point field goals weighted 1.5 times 2-point field goals | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
EFG_PCT_RANK | Rank by effective field goal percentage | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[FG3A](https://stats.nba.com/help/glossary/#3pa) | Attempted three-point field goals | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[FG3M](https://stats.nba.com/help/glossary/#3pm) | Made three-point field goals | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[FG3_PCT](https://stats.nba.com/help/glossary/#3ppct) | Three-point field goal percentage | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[FGA](https://stats.nba.com/help/glossary/#fga) | Attempted field goals | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base, Advanced
FGA_PG | Field goal attempts per game | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
FGA_PG_RANK | Rank by field goal attempts per game | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
FGA_RANK | Rank by field goal attempts | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[FGM](https://stats.nba.com/help/glossary/#fgm) | Made field goals | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base, Advanced
FGM_PG_RANK | Rank by field goals per game | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
FGM_RANK | Rank by field goals | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[FG_PCT](https://stats.nba.com/help/glossary/#fgpct) | Field goal percentage | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base, Advanced
FG_PCT_RANK | Rank by field goal percentage | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[FTA](https://stats.nba.com/help/glossary/#fta) | Attempted free throws | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[FTM](https://stats.nba.com/help/glossary/#ftm) | Made free throws | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[FT_PCT](https://stats.nba.com/help/glossary/#ftpct) | Free throw percentage | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[GP](https://stats.nba.com/help/glossary/#gp) | Games played | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
GP_RANK | Rank by games played | **playercompare/OverallCompare**, **playercompare/Individual | Advanced, Misc, Scoring, Usage
GROUP_SET | Type of group | **playercompare/OverallCompare**, **playercompare/Individual** | Base, Advanced, Misc, Scoring, Usage
GS | Games started | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** |
L_RANK | Rank by losses | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced, Misc, Scoring, Usage
LEAGUE_ID | Unique league identifier | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
[MIN](https://stats.nba.com/help/glossary/#min) | Minutes played | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base, Advanced, Misc, Scoring, Usage
MIN_RANK | Rank by minutes played | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced, Misc, Scoring, Usage
[NBA_FANTASY_POINTS](https://stats.nba.com/help/glossary/#fp) | Fantasy points | **playercompare/Individual** | Misc
NBA_FANTASY_PTS_RANK | Rank by fantasy points | **playercompare/Individual** | Misc
[NET_RATING](https://stats.nba.com/help/glossary/#netrtg) | Point differential per 100 possessions | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
NET_RATING_RANK | Rank by net rating | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[OFF_RATING](https://stats.nba.com/help/glossary/#offrtg) | Points scored per 100 possessions | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
OFF_RATING_RANK | Rank by offensive rating | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[OPP_PTS_2ND_CHANCE](https://stats.nba.com/help/glossary/#opp_2nd_pts) | Opponent second chance points | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
OPP_PTS_2ND_CHANCE | Rank by opponent second chance points | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
[OPP_PTS_FB](https://stats.nba.com/help/glossary/#opp_fbps) | Opponent fast break points | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
OPP_PTS_FB_RANK | Rank by opponent fast break points | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
[OPP_PTS_OFF_TOV](https://stats.nba.com/help/glossary/#opp_pts_off_to) | Opponent points off turnovers | **playercompare/OverallCompare** , **playercompare/Individual**| Misc
OPP_PTS_OFF_TOV_RANK | Opponent points off turnovers | **playercompare/OverallCompare** , **playercompare/Individual**| Misc
[OPP_PTS_PAINT](https://stats.nba.com/help/glossary/#opp_pitp) | Opponent points in the paint | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
OPP_PTS_PAINT_RANK | Opponent points in the paint | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
[OREB](https://stats.nba.com/help/glossary/#oreb) | Offensive rebounds | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[OREB_PCT](https://stats.nba.com/help/glossary/#orebpct) | Ratio of offensive rebounds to available offensive rebounds | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
OREB_PCT_RANK | Rank by offensive rebound percentage | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
ORGANIZATION_ID | Unique college identifier | **playercareerstats/CareerTotalsCollegeSeason** | 
[PACE](https://stats.nba.com/help/glossary/#pace) | Possessions per 48 minutes | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
PACE_RANK | Rank by pace | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[PCT_AST](https://stats.nba.com/help/glossary/#pctast) | % of team's assists while on court | **playercompare/OverallCompare** | Usage
PCT_AST_RANK | Rank by % of team's assists while on court | **playercompare/OverallCompare** | Usage
[PCT_AST_2PM](https://stats.nba.com/help/glossary/#2fgm_pctast) | % of two-point field goals made that are assisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_AST_2PM_RANK | Rank by % of two-point field goals made that are assisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_AST_3PM](https://stats.nba.com/help/glossary/#3fgm_pctast) | % of three-point field goals made that are assisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_AST_3PM_RANK | Rank by % of three-point field goals made that are assisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_AST_FGM](https://stats.nba.com/help/glossary/#fgm_pctast) | % of field goals made that are assisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_AST_FGM_RANK | Rank by % of field goals made that are assisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_BLK](https://stats.nba.com/help/glossary/#pctblk) | % of team's blocks while on court | **playercompare/OverallCompare** | Usage
[PCT_BLKA](https://stats.nba.com/help/glossary/#pctblka) | % of team's own blocked attempts while on court | **playercompare/OverallCompare** | Usage
PCT_BLK_RANK | Rank by % of team's blocks while on court | **playercompare/OverallCompare** | Usage
PCT_BLKA_RANK | Rank by % of team's own blocked attempts while on court | **playercompare/OverallCompare** | Usage
[PCT_DREB](https://stats.nba.com/help/glossary/#pctdreb) | % of team's defensive rebounds while on court | **playercompare/OverallCompare** | Usage
PCT_DREB_RANK | Rank by % of team's defensive rebounds while on court | **playercompare/OverallCompare** | Usage
[PCT_FG3A](https://stats.nba.com/help/glossary/#pct3pa) | % of team's three-point field goal attempts while on court | **playercompare/OverallCompare** | Usage
PCT_FG3A_RANK | Rank by % of team's three-point field goal attempts while on court | **playercompare/OverallCompare** | Usage
[PCT_FG3M](https://stats.nba.com/help/glossary/#pct3pm) | % of team's made three-point field goal attempts while on court | **playercompare/OverallCompare** | Usage
PCT_FG3M_RANK | Rank by % of team's made three-point field goal attempts while on court | **playercompare/OverallCompare** | Usage
[PCT_FGA](https://stats.nba.com/help/glossary/#pctfga) | % of team's field goal attempts while on court | **playercompare/OverallCompare** | Usage
PCT_FGA_RANK | Rank by % of team's field goal attempts while on court | **playercompare/OverallCompare** | Usage
[PCT_FGA_2PT](https://stats.nba.com/help/glossary/#pctfga_2pt) | % of field goals attempted that are two-point field goal attempts | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_FGA_2PT_RANK | Rank by % of field goals attempted that are two-point field goal attempts | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_FGA_3PT](https://stats.nba.com/help/glossary/#pctfga_3pt) | % of field goals attempted that are three-point field goal attempts | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_FGA_3PT_RANK | Rank by % of field goals attempted that are three-point field goal attempts | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_FGM](https://stats.nba.com/help/glossary/#pctfgm) | % of team's made field goal attempts while on court | **playercompare/OverallCompare** | Usage
PCT_FGM_RANK | Rank by % of team's made field goal attempts while on court | **playercompare/OverallCompare** | Usage
[PCT_FTA](https://stats.nba.com/help/glossary/#pctfta) | % of team's free throw attempts while on court | **playercompare/OverallCompare** | Usage
PCT_FTA_RANK | Rank by % of team's free throw attempts while on court | **playercompare/OverallCompare** | Usage
[PCT_FTM](https://stats.nba.com/help/glossary/#pctftm) | % of team's made free throw attempts while on court | **playercompare/OverallCompare** | Usage
PCT_FTM_RANK | Rank by % of team's made free throw attempts while on court | **playercompare/OverallCompare** | Usage
[PCT_OREB](https://stats.nba.com/help/glossary/#pctoreb) | % of team's offensive rebounds while on court | **playercompare/OverallCompare** | Usage
PCT_OREB_RANK | % of team's offensive rebounds while on court | **playercompare/OverallCompare** | Usage
[PCT_PF](https://stats.nba.com/help/glossary/#pctpf) | % of team's personal fouls while on court | **playercompare/OverallCompare** | Usage
[PCT_PFD](https://stats.nba.com/help/glossary/#pctpfd) | % of team's personal fouls drawn while on court | **playercompare/OverallCompare** | Usage
PCT_PF_RANK | Rank by % of team's personal fouls while on court | **playercompare/OverallCompare** | Usage
PCT_PFD_RANK | Rank by % of team's personal fouls drawn while on court | **playercompare/OverallCompare** | Usage
[PCT_PTS](https://stats.nba.com/help/glossary/#pctpts) | % of team's points while on court | **playercompare/OverallCompare** | Usage
PCT_PTS_RANK | Rank by % of team's points while on court | **playercompare/OverallCompare** | Usage
[PCT_PTS_2PT](https://stats.nba.com/help/glossary/#pctpts_2pt) | % of points that are from two-point field goals | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_PTS_2PT_MR](https://stats.nba.com/help/glossary/#pctpts_2pt_mr) | % of points that are from mid-range field goals | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_PTS_2PT_MR_RANK | Rank by % of points that are from mid-range field goals | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_PTS_2PT_RANK | Rank by % of points that are from two-point field goals | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_PTS_3PT](https://stats.nba.com/help/glossary/#pctpts_3pt) | % of points that are from three-point field goals  | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_PTS_3PT_RANK | Rank by % of points that are from three-point field goals | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_PTS_FB](https://stats.nba.com/help/glossary/#pctpts_fbps) | % of points that are from fast break opportunities | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_PTS_FB_RANK | Rank by % of points that are from fast break opportunities | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_PTS_FT](https://stats.nba.com/help/glossary/#pctpts_ft) | % of points that are from free throws | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_PTS_FT_RANK | Rank by % of points that are from free throws | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_PTS_OFF_TOV](https://stats.nba.com/help/glossary/#pctpts_off_to) | % of points that are off turnovers | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_PTS_OFF_TOV_RANK | Rank by % of points that are off turnovers | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_PTS_PAINT](https://stats.nba.com/help/glossary/#pctpts_pitp) | % of points that are from the paint | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_PTS_PAINT_RANK | % of points that are from the paint | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_STL](https://stats.nba.com/help/glossary/#pctstl) | % of team's steals while on court | **playercompare/OverallCompare** | Usage
PCT_STL_RANK | Rank by % of team's steals while on court | **playercompare/OverallCompare** | Usage
[PCT_TOV](https://stats.nba.com/help/glossary/#pcttov) | % of team's turnovers while on court | **playercompare/OverallCompare** | Usage
PCT_TOV_RANK | Rank by % of team's turnovers while on court | **playercompare/OverallCompare** | Usage
[PCT_UAST_2PM](https://stats.nba.com/help/glossary/#2fgm_pctuast) | % of two-point field goals made that are unassisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_UAST_2PM_RANK | Rank by % of two-point field goals made that are unassisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_UAST_3PM](https://stats.nba.com/help/glossary/#3fgm_pctuast) | % of three-point field goals made that are unassisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_UAST_3PM_RANK | Rank by % of three-point field goals made that are unassisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PCT_UAST_FGM](https://stats.nba.com/help/glossary/#fgm_pctuast) | % of field goals made that are unassisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
PCT_UAST_FGM_RANK | Rank by % of field goals made that are unassisted | **playercompare/OverallCompare**, **playercompare/Individual** | Scoring
[PF](https://stats.nba.com/help/glossary/#pf) | Personal fouls | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base, Misc
[PFD](https://stats.nba.com/help/glossary/#pfd) | Personal fouls drawn | **playercompare/OverallCompare**, **playercompare/Individual** | Base, Misc
PFD_RANK | Rank by personal fouls drawn | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
PF_RANK | Rank by personal fouls | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
[PIE](https://stats.nba.com/help/glossary/#pie) | Player Impact Estimate | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
PIE_RANK | Rank by PIE | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
PLAYER_AGE | Player age in years | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
PLAYER_ID | Unique player identifier | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
[PLUS_MINUS](https://stats.nba.com/help/glossary/#+-) | Point differential while on court | **playercompare/OverallCompare**, **playercompare/Individual**  | Base
[PTS](https://stats.nba.com/help/glossary/#pts) | Points scored | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[PTS_2ND_CHANCE](https://stats.nba.com/help/glossary/#2nd_pts) | Second chance points | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
PTS_2ND_CHANCE_RANK | Rank by second chance points | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
[PTS_FB](https://stats.nba.com/help/glossary/#fbps) | Fast break points | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
PTS_FB_RANK | Rank by fast break points | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
[PTS_OFF_TOV](https://stats.nba.com/help/glossary/#pts_off_to) | Points off turnovers | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
PTS_OFF_TOV_RANK | Points off turnovers | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
[PTS_PAINT](https://stats.nba.com/help/glossary/#pitp) | Points in the paint | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
PTS_PAINT_RANK | Points in the paint | **playercompare/OverallCompare**, **playercompare/Individual** | Misc
RANK_FG3_PCT | Rank by three-point field goal percentage | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_FG_PCT | Rank by field goal percentage | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_FT_PCT | Rank by free throw percentage | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_AST | Rank by assists per game | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_BLK | Rank by blocks per game | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_DREB | Rank by defensive rebounds per game | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_EFF | Rank by efficiency per game | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_FG3A | Rank by three-point field goal attempts | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_FG3M | Rank by three-point field goals | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_FGA | Rank by field goal attempts | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_FGM | Rank by field goals | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_FTA | Rank by free throw attempts | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_FTM | Rank by free throws | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_MIN | Rank by minutes per game | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_OREB | Rank by offensive rebounds per game | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_PTS | Rank by points per game | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_REB | Rank by rebounds per game | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_STL | Rank by steals per game | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
RANK_PG_TOV | Rank by turnovers per game | **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
[REB](https://stats.nba.com/help/glossary/#reb) | Rebounds | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[REB_PCT](https://stats.nba.com/help/glossary/#rebpct) | Ratio of rebounds to available rebounds | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
REB_PCT_RANK | Rank by rebound percentage | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
SCHOOL_NAME | Name of college attended | **playercareerstats/SeasonTotalsCollegeSeason** | 
SEASON_ID | Unique season identifier | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
[STL](https://stats.nba.com/help/glossary/#stl) | Steals | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
TEAM_ABBREVIATION | Abbreviated team identifier | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
TEAM_ID | Unique team identifier | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonRankingsRegularSeason**, **playercareerstats/SeasonRankingsPostSeason** | 
[TM_TOV_PCT](https://stats.nba.com/help/glossary/#tovpct) | Ratio of turnovers to possessions | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
TM_TOV_PCT_RANK | Rank by team turnovers to possessions | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[TOV](https://stats.nba.com/help/glossary/#tov) | Turnovers | **playercareerstats/SeasonTotalsRegularSeason**, **playercareerstats/CareerTotalsRegularSeason**, **playercareerstats/SeasonTotalsPostSeason**, **playercareerstats/CareerTotalsPostSeason**, **playercareerstats/SeasonTotalsAllStarSeason**, **playercareerstats/CareerTotalsAllStarSeason**, **playercareerstats/SeasonTotalsCollegeSeason**, **playercareerstats/CareerTotalsCollegeSeason**, **playercompare/OverallCompare**, **playercompare/Individual** | Base
[TS_PCT](https://stats.nba.com/help/glossary/#tspct) | Shooting percentage accounting for free throws and three-point field goals | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
TS_PCT_RANK | Rank by true shooting percentage | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
[USG_PCT](https://stats.nba.com/help/glossary/#usgpct) | Ratio of plays used to possessions | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced, Usage
USG_PCT_RANK | Rank by ratio of plays used to possessions | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced, Usage
[W_PCT](https://stats.nba.com/help/glossary/#winpct) | Winning percentage | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced
W_PCT_RANK | Rank by winning percentage | **playercompare/OverallCompare**, **playercompare/Individual** | Misc, Scoring, Usage
W_RANK | Rank by wins | **playercompare/OverallCompare**, **playercompare/Individual** | Advanced, Misc, Scoring, Usage
