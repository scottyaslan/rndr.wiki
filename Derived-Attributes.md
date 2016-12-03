## The `ngRndr.derivers` module

The `ngRndr.derivers` singleton | object of "deriver generator" functions | (various derivers) | is a dictionary of functions which can be used to *generate* a function for the confiugred data view meta. Each `DataView` object factory has the `ngRndr.aggregators` in scope however so creating and configuring a new/custom "aggregator" to play nicely with the new/custom "data view" should be straight forward (see [Writing your own aggregators](#adding-aggregators)). The following are shipped with `ngRndr.aggregators` by default:

* `add(name, deriverGenerator)`: Adds an `deriverGenerator` function by `name` for fast lookup..
* `list()`,  Lists the available `deriverGenerator` plugins.

In addition to these two methods some built-in "deriver generators" are available under the `ngRndr.derivers` module as follows:

## Built-in derivers

As it happens, 'binning' high-cardinality attributes like age into lower-cardinality buckets is a pretty frequent use-case, so ng-rndr actually provides a helper to do the above:

```javascript
var ageBinDeriver = derivers.bin("Age", 10);
```

Another frequently-encountered use-case is to bin date or date-time values by day, hour, minute, week, month etc, so ng-rndr provides a helper for that too:

```javascript
var monthAndDayDeriver = derivers.dateFormat("Name of Attribute", "%m/%d")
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

## Writing your own deriver

Here is the source for a very simple deriver, which will look for an existing attribute called `Age` and return the decade that age belongs to:

```javascript
var ageBinDeriver = function(record) {
  return record.Age - record.Age % 10;
}
```

You can configure "deriver generator" functions such that they will be available throughout the ng-rndr modules by registering a `deriverGenerator` function with the `ngRndr.derivers` module:

```javascript
derivers.add("Deriver Name", deriverGeneratorFunction);
```

or the [[RenderingEngie]] `draw()` method takes as a parameter a dictionary of "deriver generator" functions to be applied during the creation of the `dataView`.

## Adding a derived attribute to a `renderingEngine`

Assuming the confiugred data view for the rendering engine supports derived attributes you can add new attributes to the original data set, derived from the existing ones. (This can be useful to make the data more pivot-friendly in the case of a [[PivotData]] `dataView`.) This parameter should be a dictionary of "deriver generator" functions: the keys are the names of the new attributes, and the functions take an existing record and return the value of the new attribute. You can add them directly to a `renderingEngine` by setting a dictionary of "deriver generator" functions to the `renderingEngine.dataView.meta.derivedAttributes` (see the configured DataView's `meta` object documentation for `derivedAttributes` support). Alternatively the [[RenderingEngine]] `setDerivedAttributes()` method can be used.

*DataView note:* Remember that when using the [[PivotData]] `dataView` it uses a fairly simple natural sort so if you want to pivot across, say, month names (%n) then make sure you include the month number first (i.e. use "%m-%n" as your formatting string) otherwise your months will be sorted alphabetically!

*Localization note:* The third and fourth parameters to the `dateFormat` deriver are arrays of locale-specific month and day names, and they default to English values.
