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
SeasonYear | season_year | SeasonYear in the API. String of a two-year season year in a YYYY-ZZ format, where the ZZ are the last two digits of the following year. For example, '2017-18' is a valid value of **season_year** and represents the 2017-18 NBA season. 'All Time' is a valid value for the 'draftcombinestats' endpoint | | draftcombinestats

## Features

The following table contains features returned in each table from all endpoints:

Column | Definition | Endpoint/Table
--- | --- | ---
[BENCH_PRESS](https://stats.nba.com/help/glossary/#max_bench_press_repetitions) | Number of repetitions | **draftcombinestats/DraftCombineStats**
[BODY_FAT_PCT](https://stats.nba.com/help/glossary/#body_fat_pct) | Body fat percentage | **draftcombinestats/DraftCombineStats** 
FIRST_NAME | First name | **draftcombinestats/DraftCombineStats** 
[HAND_LENGTH](https://stats.nba.com/help/glossary/#hand_length_inches) | Player hand length in inches | **draftcombinestats/DraftCombineStats**
[HAND_WIDTH](https://stats.nba.com/help/glossary/#hand_width_inches) | Player hand width in inches | **draftcombinestats/DraftCombineStats**
[HEIGHT_WO_SHOES](https://stats.nba.com/help/glossary/#height_wo_shoes) | Height without shoes in inches | **draftcombinestats/DraftCombineStats**
[HEIGHT_WO_SHOES_FT_IN](https://stats.nba.com/help/glossary/#height_wo_shoes) | Height without shoes in FT' IN'' format | **draftcombinestats/DraftCombineStats**
[HEIGHT_W_SHOES](https://stats.nba.com/help/glossary/#height_w_shoes) | Height with shoes in inches | **draftcombinestats/DraftCombineStats**
[HEIGHT_W_SHOES_FT_IN](https://stats.nba.com/help/glossary/#height_w_shoes) | Height with shoes in FT' IN'' format | **draftcombinestats/DraftCombineStats**
[LANE_AGILITY_TIME](https://stats.nba.com/help/glossary/#lane_agility_time_seconds) | Lane agility drill time in seconds | **draftcombinestats/DraftCombineStats**
LAST_NAME | Last name | **draftcombinestats/DraftCombineStats**
[MAX_VERTICAL_LEAP](https://stats.nba.com/help/glossary/#max_vertical_leap_inches) | Maximum vertical leap in inches | **draftcombinestats/DraftCombineStats**
MODIFIED_LANE_AGILITY_TIME | | **draftcombinestats/DraftCombineStats**
[OFF_DRIB_COLLEGE_BREAK_LEFT](https://stats.nba.com/help/glossary/#off_dribble_college_break_left) | Made off dribble shots from college three-point left break area | **draftcombinestats/DraftCombineStats**
[OFF_DRIB_COLLEGE_BREAK_RIGHT](https://stats.nba.com/help/glossary/#off_dribble_college_break_right) | Made off dribble shots from college three-point left break area | **draftcombinestats/DraftCombineStats**
[OFF_DRIB_COLLEGE_TOP_KEY](https://stats.nba.com/help/glossary/#off_dribble_college_top_key) | Made dribble shots from the top of the key | **draftcombinestats/DraftCombineStats**
[OFF_DRIB_FIFTEEN_BREAK_LEFT](https://stats.nba.com/help/glossary/#off_dribble_fifteen_break_left) | Made dribble shots from 15 ft near left break area | **draftcombinestats/DraftCombineStats**
[OFF_DRIB_FIFTEEN_BREAK_RIGHT](https://stats.nba.com/help/glossary/#off_dribble_fifteen_break_right) | Made dribble shots from 15 ft near right break area | **draftcombinestats/DraftCombineStats**
[OFF_DRIB_FIFTEEN_TOP_KEY](https://stats.nba.com/help/glossary/#off_dribble_fifteen_top_key) | Made dribble shots from 15 ft near the top of the key | **draftcombinestats/DraftCombineStats**
[ON_MOVE_COLLEGE](https://stats.nba.com/help/glossary/#on_the_move_college) | Made shots on the move from college three-point range | **draftcombinestats/DraftCombineStats**
[ON_MOVE_FIFTEEN](https://stats.nba.com/help/glossary/#on_the_move_fifteen) | Made shots on the move from 15 ft | **draftcombinestats/DraftCombineStats**
ORGANIZATION | Organization from which a player was drafted | **drafthistory/DraftHistory**
ORGANIZATION_TYPE | Type of organization from which a player was drafted | **drafthistory/DraftHistory**
OVERALL_PICK | Overall pick number | **drafthistory/DraftHistory**
PLAYER_ID | Unique player identifier | **draftcombinestats/DraftCombineStats**, **drafthistory/DraftHistory**
PLAYER_NAME | Player first and last name | **draftcombinestats/DraftCombineStats**, **drafthistory/DraftHistory**
POSITION | Player position | **draftcombinestats/DraftCombineStats**
ROUND_NUMBER | Draft round number | **drafthistory/DraftHistory**
ROUND_PICK | Draft pick number within round | **drafthistory/DraftHistory**
SEASON | Season corresponding to draft year | **draftcombinestats/DraftCombineStats**, **drafthistory/DraftHistory**
[SPOT_COLLEGE_BREAK_LEFT](https://stats.nba.com/help/glossary/#college_break_left) | Made spot-up shots from college three-point left break area | **draftcombinestats/DraftCombineStats**
[SPOT_COLLEGE_BREAK_RIGHT](https://stats.nba.com/help/glossary/#college_break_right) | Made spot-up shots from college three-point right break area | **draftcombinestats/DraftCombineStats**
[SPOT_COLLEGE_CORNER_LEFT](https://stats.nba.com/help/glossary/#college_corner_left) | Made spot-up shots from the college three-point left corner | **draftcombinestats/DraftCombineStats**
[SPOT_COLLEGE_CORNER_RIGHT](https://stats.nba.com/help/glossary/#college_corner_right) | Made spot-up shots from the college three-point right corner | **draftcombinestats/DraftCombineStats**
[SPOT_COLLEGE_TOP_KEY](https://stats.nba.com/help/glossary/#college_top_key) | Made spot-up shots from the college three-point top of the key | **draftcombinestats/DraftCombineStats**
[SPOT_FIFTEEN_BREAK_LEFT](https://stats.nba.com/help/glossary/#fifteen_break_left) | Made spot-up shots from 15 ft near left break area | **draftcombinestats/DraftCombineStats**
[SPOT_FIFTEEN_BREAK_RIGHT](https://stats.nba.com/help/glossary/#fifteen_break_right) | Made spot-up shots from 15 ft near right break area | **draftcombinestats/DraftCombineStats**
[SPOT_FIFTEEN_CORNER_LEFT](https://stats.nba.com/help/glossary/#fifteen_corner_left) | Made spot-up shots from 15 feet near left corner | **draftcombinestats/DraftCombineStats**
[SPOT_FIFTEEN_CORNER_RIGHT](https://stats.nba.com/help/glossary/#fifteen_corner_right) | Made spot-up shots from 15 feet near right corner | **draftcombinestats/DraftCombineStats**
[SPOT_FIFTEEN_TOP_KEY](https://stats.nba.com/help/glossary/#fifteen_top_key) | Made spot-up shots from 15 feet near top of the key | **draftcombinestats/DraftCombineStats**
[SPOT_NBA_BREAK_LEFT](https://stats.nba.com/help/glossary/#nba_break_left) | Made spot-up shots from NBA three-point left break area | **draftcombinestats/DraftCombineStats**
[SPOT_NBA_BREAK_RIGHT](https://stats.nba.com/help/glossary/#nba_break_right) | Made spot-up shots from NBA three-point right break area | **draftcombinestats/DraftCombineStats**
[SPOT_NBA_CORNER_LEFT](https://stats.nba.com/help/glossary/#nba_corner_left) | Made spot-up shots from NBA three-point left corner | **draftcombinestats/DraftCombineStats**
[SPOT_NBA_CORNER_RIGHT](https://stats.nba.com/help/glossary/#nba_corner_right) | Made spot-up shots from NBA three-point right corner | **draftcombinestats/DraftCombineStats**
[SPOT_NBA_TOP_KEY](https://stats.nba.com/help/glossary/#nba_top_key) | Made spot-up shots from NBA three-point top of the key | **draftcombinestats/DraftCombineStats**
[STANDING_REACH](https://stats.nba.com/help/glossary/#standing_reach) | Standing reach in inches | **draftcombinestats/DraftCombineStats**
[STANDING_REACH_FT_IN](https://stats.nba.com/help/glossary/#standing_reach) | Standing reach in FT' IN'' format | **draftcombinestats/DraftCombineStats**
[STANDING_VERTICAL_LEAP](https://stats.nba.com/help/glossary/#standing_vertical_leap_inches) | Standing vertical leap in inches | **draftcombinestats/DraftCombineStats**
TEAM_ABBREVIATION | Abbreviated team identifier | **drafthistory/DraftHistory**
TEAM_CITY | Team city | **drafthistory/DraftHistory**
TEAM_ID | Unique team identifier | **drafthistory/DraftHistory**
TEAM_NAME | Team name | **drafthistory/DraftHistory**
[THREE_QUARTER_SPRINT](https://stats.nba.com/help/glossary/#three_quarter_sprint_seconds) | Sprint time in seconds | **draftcombinestats/DraftCombineStats**
WEIGHT | Weight in pounds | **draftcombinestats/DraftCombineStats**
[WINGSPAN](https://stats.nba.com/help/glossary/#wingspan) | Wingspan in inches | **draftcombinestats/DraftCombineStats**
[WINGSPAN_FT_IN](https://stats.nba.com/help/glossary/#wingspan) | Wingspan in FT' IN'' format | **draftcombinestats/DraftCombineStats**