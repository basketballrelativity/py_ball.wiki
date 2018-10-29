This page contains documentation for all mapped endpoints and parameters.

## BoxScore

This section details all endpoints accessible via the `BoxScore` class in [boxscore.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/boxscore.py). Endpoints available include:

**Endpoint** | **Base URL** 
--- | --- 
boxscoreadvancedv2 | http://stats.nba.com/stats/boxscoreadvancedv2/
boxscorefourfactorsv2 | http://stats.nba.com/stats/boxscorefourfactorsv2/
boxscoremiscv2 | http://stats.nba.com/stats/boxscoremiscv2/
boxscoreplayertrackv2 | http://stats.nba.com/stats/boxscoreplayertrackv2/
boxscorescoringv2 | http://stats.nba.com/stats/boxscorescoringv2/
boxscoresummaryv2 | http://stats.nba.com/stats/boxscoresummaryv2/
boxscoretraditionalv2 | http://stats.nba.com/stats/boxscoretraditionalv2/
boxscoreusagev2 | http://stats.nba.com/stats/boxscoreusagev2/

### boxscoreadvancedv2

Game boxscore containing several advanced statistics

#### Parameters

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
GameID | game_id | 10-digit string that represents a unique game. The format is two leading zeroes, followed by a season indicator number ('1' for preseason, '2' for regular season, '4' for the post-season), then the trailing digits of the season in which the game took place (e.g. '17' for the 2017-18 season). The following 5 digits increment from '00001' in order as the season progresses. For example, '0021600001' is the **game_id** of the first game of the 2016-17 NBA regular season. | | Yes
