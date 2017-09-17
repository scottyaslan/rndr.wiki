## The `$rndrDeriverTemplates` module

The `$rndrDeriverTemplates` object ships with `rndr` and essentially provides some functions for generating an "attribute generating" function compatible with the `$rndrDerivedAttributes` dictionary.

* `bin(col, binWidth)`: Takes in a column and a width and performs a 'binning' of high-cardinality attributes into a lower-cardinality bucket.
* `dataFormat(col, formatString, utcOutput, mthNames, dayNames)`: Takes in a column, a format string, a boolean for whether or not to display the string 'UTC' in the output, a dictionary of month names (where the string name of the month is the key), and a dictionary of day name (where the string name of the day is the key) and performs a 'binning' of  date or date-time values by day, hour, minute, week, month etc.*Localization note:* The third and fourth parameters to the `dateFormat` deriver are arrays of locale-specific month and day names, and they default to English values.
* `add(name, deriverGenerator)`: Adds an `deriverGenerator` function by `name` for fast lookup..
* `list()`,  Lists the available `deriverGenerator` plugins.