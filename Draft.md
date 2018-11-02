This section details all endpoints accessible via the `Draft` class in [draft.py](https://github.com/basketballrelativity/py_ball/blob/master/py_ball/draft.py). Note that some features may not be available in certain season-years. Endpoints available include:

**Endpoint** | **Description** | **Tables**
--- | --- | ---
draftcombinestats | Draft combine drill results and measurement data for players | DraftCombineStats
drafthistory | Draft results detailing metadata of draftees by season | DraftHistory

## Parameters

The `Draft` endpoints require the corresponding parameters below:

**API Param** | **Class Param** | **Definition** | **Valid Values** | **Required**
--- | --- | --- | --- | --- 
LeagueID | league_id | String of a two-digit number corresponding to the league. '00' is the NBA, '10' is the WNBA, and '01' is the ABA. Draft data is only available for the NBA | '00' | draftcombinestats, drafthistory
SeasonYear | season_year | SeasonYear in the API. String of a two-year season year in a YYYY-ZZ format, where the ZZ are the last two digits of the following year. For example, '2017-18' is a valid value of **season_year** and represents the 2017-18 NBA season. 'All Time' is a valid value for the 'draftcombinestats' endpoint | | drafthistory

## Features

The following table contains features returned in each table from all endpoints:

Column | Definition | Endpoint/Table
--- | --- | ---