## The `$rndrDerivedAttributes` module

The `$rndrDerivedAttributes` module can be used to add new attributes to the original data set, derived from existing attributes. It is a dictionary of "attribute generator" functions where the keys are the names of the new (derived) attribute, and the functions take an existing record and return the value of the new attribute. See the [[RenderingEngine]] `derivedAttributes` property for information on how to add derived attributes to its `dataView`

## <a name="adding-aggregators">Writing your own attribute generator

Here is the source for a very simple "attribute generator" function, which will look for an existing attribute called `Age` and return the decade that age belongs to. You can configure it by registering it with the `$rndrDerivedAttributes` module:

```javascript
// for the purpose of this example let's assume that variable `derivedAttribute` is the `$rndrDerivedAttributes` module and is available in the current lexical scope (it could have been injected, created, or passed in).
var decade = function(record) {
  return record.Age - record.Age % 10;
}
derivedAttribute.add("decade", decade);
```

As it happens, 'binning' high-cardinality attributes like age into lower-cardinality buckets is a pretty frequent use-case, so `rndr` actually provides a less-specialized `$rndrDeriverTemplates` singleton object of attribute generating generators functions described under [[DeriverTemplates]]. 

For example, to 'bin' age:

```javascript
// for the purpose of this example let's assume that the variable `deriverTemplates` is the `$rndrDeriverTemplates` module and the variable `derivedAttribute` is the `$rndrDerivedAttribute` module and both are available in the current lexical scope (it could have been injected, created, or passed in).
var ageBinDeriver = deriverTemplates.bin("Age", 10);
derivedAttribute.add("ageBin", ageBinDeriver);
```

Another frequently-encountered use-case is to bin date or date-time values by day, hour, minute, week, month etc, so `rndr` provides a helper for that too:

```javascript
// for the purpose of this example let's assume that the variable `deriverTemplates` is the `$rndrDeriverTemplates` module and the variable `derivedAttribute` is the `$rndrDerivedAttributes` module and both are available in the current lexical scope (it could have been injected, created, or passed in).
var monthAndDayDeriver = deriverTemplates.dateFormat("Name of Attribute", "%m/%d");
derivedAttribute.add("monthAndDayBin", monthAndDayDeriver);
```

The second parameter interpolates as follows:

* **%y**: date.getFullYear()
* **%m**: zeroPad(date.getMonth()+1)
* **%n**: mthNames[date.getMonth()]
* **%d**: zeroPad(date.getDate())
* **%w**: dayNames[date.getDay()]
* **%x**: date.getDay()
* **%H**: zeroPad(date.getHours())
* **%M**: zeroPad(date.getMinutes())
* **%S**: zeroPad(date.getSeconds())

*DataView note:* Remember that when using the [[PivotData]] data view it uses a fairly simple natural sort so if you want to pivot across, say, month names (%n) then make sure you include the month number first (i.e. use "%m-%n" as your formatting string) otherwise your months will be sorted alphabetically!
