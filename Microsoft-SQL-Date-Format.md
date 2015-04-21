The goal of this page: To associate PHP functions to main datetime conversions in MicrosoftSQL.

Examples at: http://linesofcode.net/snippets/45

|   | Example | Format | Function |
|---|---------|--------|----------|
|**100**| `SELECT convert(datetime, 'Oct 23 2012 11:01AM', 100)` | `mon dd yyyy hh:mmAM (or PM)`       |              |
|---| `SELECT convert(datetime, 'Oct 23 2012 11:01AM')` | `2012-10-23 11:01:00.000` | |