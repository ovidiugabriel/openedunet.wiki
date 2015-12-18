The goal of this page: To associate PHP functions to main datetime conversions in MicrosoftSQL.

Examples at:
* http://linesofcode.net/snippets/45 (**ERR_NAME_NOT_RESOLVED** last time)
* http://www.w3schools.com/sql/func_convert.asp

**Note**: Instead of `datetime` you may have `varchar`.

|   | Example | Format | Function |
|---|---------|--------|----------|
| 100| `convert(datetime, 'Oct 23 2012 11:01AM', 100)` | mon dd yyyy hh:mmAM (or PM)       |              
| - | `convert(datetime, 'Oct 23 2012 11:01AM')` | 2012-10-23 11:01:00.000 | |
| 0 | `convert(datetime, 'Oct 23 12 11:01AM', 0)`| mon dd yy hh:mmAM (or PM) | |
| - | `convert(datetime, 'Oct 23 12 11:01AM')` | 2012-10-23 11:01:00.000 | |
| 101 | `convert(datetime, '10/23/2016', 101)` | mm/dd/yyyy | |
| 102 | `convert(datetime, '2016.10.23', 102)` | yyyy.mm.dd | |
| 103 | `convert(datetime, '23/10/2016', 103)` | dd/mm/yyyy | |
| 104 | `convert(datetime, '23.10.2016', 104)` | dd.mm.yyyy | |
| 105 | `convert(datetime, '23-10-2016', 105)` | dd-mm-yyyy | |
| 106 | `convert(datetime, '23 OCT 2016', 106)` | dd mon yyyy | |
| 107 | `convert(datetime, 'Oct 23, 2016', 107)` | mon dd, yyyy | |
| 108 | `convert(datetime, '20:10:44', 108)` | hh:mm:ss | |
| 109 | `convert(datetime, 'Oct 23 2016 11:02:44:013AM', 109)` | | |
| 110 | `convert(datetime, '10-23-2016', 110)` | mm-dd-yyyy | |
| 111 | `convert(datetime, '2016/10/23', 111)` | yyyy/mm/dd | |
| 112 | `convert(datetime, '20161023', 112)` | yyyymmdd | |
| 113 | `convert(datetime, '23 Oct 2016 11:02:07:577', 113)` | | |
| 114 | `convert(datetime, '20:10:25:300', 114)` | | |
| 120 | `convert(datetime, '2016-10-23 20:44:11', 120)` | | | 
| 121 | `convert(datetime, '2016-10-23 20:44:11.500', 121)` | yyyy-mm-dd hh:mm:ss.mmm | |
| 126 | `convert(datetime, '2008-10-23T18:52:47.513', 126)` | yyyy-mm-ddThh:mm:ss.mmm | |
| 105 | `convert(datetime, STUFF(STUFF('31012016',3,0,'-'),6,0,'-'), 105)` | | |
| 1 | `convert(datetime, '10/23/16', 1)` |  mm/dd/yy | |
| 2 | `convert(datetime, '16.10.23', 2)` | yy.mm.dd | |
| 3 | `convert(datetime, '23/10/16', 3)`  |                -- dd/mm/yy  | |
| 4 | `convert(datetime, '23.10.16', 4)` |                 -- dd.mm.yy  | |
| 5 | `convert(datetime, '23-10-16', 5)`  |                -- dd-mm-yy  | |
| 6 | `convert(datetime, '23 OCT 16', 6)` |               -- dd mon yy  | |
| 7 | `convert(datetime, 'Oct 23, 16', 7)` |              -- mon dd, yy  | |
| 8 | `convert(datetime, '20:10:44', 8)` |             -- hh:mm:ss  | |
| 9 | `convert(datetime, 'Oct 23 16 11:02:44:013AM', 9)` | |
| 10 | `convert(datetime, '10-23-16', 10)` |            -- mm-dd-yy  | |
| 11 | `convert(datetime, '16/10/23', 11)` |           -- yy/mm/dd  | |
| 12 | `convert(datetime, '161023', 12)` |          -- yymmdd  | |
| 13 | `convert(datetime, '23 Oct 16 11:02:07:577', 13)`  |     -- dd mon yy hh:mm:ss:mmm  | |
| 14 | `convert(datetime, '20:10:25:300', 14)` |    -- hh:mm:ss:mmm(24h)  | |
| 20 | `convert(datetime, '2016-10-23 20:44:11',20)` |   -- yyyy-mm-dd hh:mm:ss(24h)  | |
| 21 | `convert(datetime, '2016-10-23 20:44:11.500', 21)` |  -- yyyy-mm-dd hh:mm:ss.mm  | |