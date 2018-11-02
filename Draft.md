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
BENCH_PRESS | | **draftcombinestats/DraftCombineStats**
BODY_FAT_PCT | | **draftcombinestats/DraftCombineStats** 
FIRST_NAME | | **draftcombinestats/DraftCombineStats** 
HAND_LENGTH | | **draftcombinestats/DraftCombineStats**
HAND_WIDTH | | **draftcombinestats/DraftCombineStats**
HEIGHT_WO_SHOES | | **draftcombinestats/DraftCombineStats**
HEIGHT_WO_SHOES_FT_IN | | **draftcombinestats/DraftCombineStats**
HEIGHT_W_SHOES | | **draftcombinestats/DraftCombineStats**
HEIGHT_W_SHOES_FT_IN | | **draftcombinestats/DraftCombineStats**
LANE_AGILITY_TIME | | **draftcombinestats/DraftCombineStats**
LAST_NAME | | **draftcombinestats/DraftCombineStats**
MAX_VERTICAL_LEAP | | **draftcombinestats/DraftCombineStats**
MODIFIED_LANE_AGILITY_TIME | | **draftcombinestats/DraftCombineStats**
OFF_DRIB_COLLEGE_BREAK_LEFT | | **draftcombinestats/DraftCombineStats**
OFF_DRIB_COLLEGE_BREAK_RIGHT | | **draftcombinestats/DraftCombineStats**
OFF_DRIB_COLLEGE_TOP_KEY | | **draftcombinestats/DraftCombineStats**
OFF_DRIB_FIFTEEN_BREAK_LEFT | | **draftcombinestats/DraftCombineStats**
OFF_DRIB_FIFTEEN_BREAK_RIGHT | | **draftcombinestats/DraftCombineStats**
OFF_DRIB_FIFTEEN_TOP_KEY | | **draftcombinestats/DraftCombineStats**
ON_MOVE_COLLEGE | | **draftcombinestats/DraftCombineStats**
ON_MOVE_FIFTEEN | | **draftcombinestats/DraftCombineStats**
ORGANIZATION | | **drafthistory/DraftHistory**
ORGANIZATION_TYPE | | **drafthistory/DraftHistory**
OVERALL_PICK | | **drafthistory/DraftHistory**
PLAYER_ID | | **draftcombinestats/DraftCombineStats**, **drafthistory/DraftHistory**
PLAYER_NAME | | **draftcombinestats/DraftCombineStats**, **drafthistory/DraftHistory**
POSITION | | **draftcombinestats/DraftCombineStats**
ROUND_NUMBER | | **drafthistory/DraftHistory**
ROUND_PICK | | **drafthistory/DraftHistory**
SEASON | | **draftcombinestats/DraftCombineStats**, **drafthistory/DraftHistory**
SPOT_COLLEGE_BREAK_LEFT | | **draftcombinestats/DraftCombineStats**
SPOT_COLLEGE_BREAK_RIGHT | | **draftcombinestats/DraftCombineStats**
SPOT_COLLEGE_CORNER_LEFT | | **draftcombinestats/DraftCombineStats**
SPOT_COLLEGE_CORNER_RIGHT | | **draftcombinestats/DraftCombineStats**
SPOT_COLLEGE_TOP_KEY | | **draftcombinestats/DraftCombineStats**
SPOT_FIFTEEN_BREAK_LEFT | | **draftcombinestats/DraftCombineStats**
SPOT_FIFTEEN_BREAK_RIGHT | | **draftcombinestats/DraftCombineStats**
SPOT_FIFTEEN_CORNER_LEFT | | **draftcombinestats/DraftCombineStats**
SPOT_FIFTEEN_CORNER_RIGHT | | **draftcombinestats/DraftCombineStats**
SPOT_FIFTEEN_TOP_KEY | | **draftcombinestats/DraftCombineStats**
SPOT_NBA_BREAK_LEFT | | **draftcombinestats/DraftCombineStats**
SPOT_NBA_BREAK_RIGHT | | **draftcombinestats/DraftCombineStats**
SPOT_NBA_CORNER_LEFT | | **draftcombinestats/DraftCombineStats**
SPOT_NBA_CORNER_RIGHT | | **draftcombinestats/DraftCombineStats**
SPOT_NBA_TOP_KEY | | **draftcombinestats/DraftCombineStats**
STANDING_REACH | | **draftcombinestats/DraftCombineStats**
STANDING_REACH_FT_IN | | **draftcombinestats/DraftCombineStats**
STANDING_VERTICAL_LEAP | | **draftcombinestats/DraftCombineStats**
TEAM_ABBREVIATION | | **drafthistory/DraftHistory**
TEAM_CITY | | **drafthistory/DraftHistory**
TEAM_ID | | **drafthistory/DraftHistory**
TEAM_NAME | | **drafthistory/DraftHistory**
THREE_QUARTER_SPRINT | | **draftcombinestats/DraftCombineStats**
WEIGHT | | **draftcombinestats/DraftCombineStats**
WINGSPAN | | **draftcombinestats/DraftCombineStats**
WINGSPAN_FT_IN | | **draftcombinestats/DraftCombineStats**