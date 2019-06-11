This section details all endpoints accessible via the `TeamSalaries` and `HistoricalSalaries` classes in [salaries.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/salaries.py). Endpoints available include:

**Endpoint** | **Description** |
--- | --- |
salaries | Current and future yearly salaries by team |
salaries/YYYY-ZZZZ | Historical salaries and inflation-adjusted salaries by team |
salaries/team | Current and future yearly salaries by player on team |
salaries/team/YYYY-ZZZZ | Historical salaries and inflation-adjusted salaries by player on team |

## Parameters

The `TeamSalaries` endpoint requires no parameters, but the `HistoricalSalaries` endpoint requires `season`:

**Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- 
season | String of a one-year season in a YYYY-ZZZZ format. For example, '2017-2018' is a valid value of **season** and represents the 2017-2018 NBA season. | String of two dash-separated positive integers corresponding to two years | Yes

## Features

The following table contains features returned by the `TeamSalaries` class:

Column | Definition
--- | --- |
**totals** | Dictionary keyed by NBA team ID with a list of yearly salaries (followed by team salary URL) as values |
**totals_columns** | List of column names for team salary information |
**team_player_salaries** | Dictionary keyed by both NBA team ID and Hoopshype player ID with values containing both salary and option information |
**team_player_columns** | List of column names for team-player salary information

The following table contains features returned by the `HistoricalSalaries` class:

Column | Definition
--- | --- |
**totals** |  Dictionary keyed by NBA team ID with a list of salaries and inflation-adjusted salaries (followed by team salary URL) as values |
**totals_columns** | List of column names for historical team salary information |
**team_player_salaries** | Dictionary keyed by both NBA team ID and Hoopshype player ID with values containing salary information |
**team_player_columns** | List of column names for historical team-player salary information |