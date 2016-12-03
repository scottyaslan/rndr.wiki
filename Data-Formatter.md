##Data Formatters

The built-in `ngRndr.dataUtils.numberFormat` helper can be used to create formatters. For example let's say I wanted a `successRate` aggregator with French-style number formatting. I could use:

```javascript
var sumOverSum = aggregatorTemplates.sumOverSum;
var numberFormat = dataUtils.numberFormat;
var frFormat = numberFormat({thousandsSep:" ", decimalSep:","});
var successRate = function() { return sumOverSum(frFormat)(["successes", "trials"]); }
```

If you wanted an aggregator more like the built-in one where the user could specify which fields are "successes" and "trials", but still with French-style number formatting, then you would peel off one layer of function calls:

```javascript
var sumOverSum = aggregatorTemplates.sumOverSum;
var numberFormat = dataUtils.numberFormat;
var frFormat = numberFormat({thousandsSep:" ", decimalSep:","});
var frenchSumOverSum = sumOverSum(frFormat);
```

##Built-in Data Formatters

Some built-in data formatters are available in the `ngRndr.dataUtils` dictionary, and these are created by using the built-in `ngRndr.dataUtils.numberFormat` helper described above. The following are shipped with `ngRndr.dataUtils` by default:

* `usFmt()`: returns a function that returns a standard US formatted number.
* `usFmtInt()`: returns a function that returns a standard US formatted integer.
* `usFmtPct()`: returns a function that returns a standard US formatted percentage.