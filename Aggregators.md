The `aggregator` key of an instantiated [[RenderingEngine]] is an object with the following keys:

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`name`  | string | 'Count' | The name of the aggregator for this rendering engine.
`aggregate`  | function | see [[Aggregators]] | The aggregator function for this rendering engine.
`numInputsToProcess`  | array | [] | The number of aggregator inputs for this rendering engine.
`aggInputAttributeName`  | array | [] | The name of the aggregator inputs for this rendering engine.

The `aggregate()` defines how data is aggregated (in the case of [[PivotData]] it defines what will end up in the cells of the pivot table). It should take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter), and which returns a function that is appropriate and consumable by the instantiated [[RenderingEngine]]'s configured `dataView`.

The `ngRndr.aggregators` singleton | object of `aggregator` functions | (various aggregators) | is a dictionary of functions which can be used to *generate* a function for the `aggregator.aggregate` parameter. All `ngRndr.aggregators` `aggregator` functions have been tested with the [[PivotData]] but users should note these probably will not work with any new or custom [[DataViews]]. Each `DataView` object factory has the `ngRndr.aggregators` in scope however so creating and configuring a new/custom "aggregator" to play nicely with the new/custom "data view" should be straight forward (see [Writing your own aggregators](#adding-aggregators)). The following are shipped with `ngRndr.aggregators` by default:

* `aggregators['Count'](aggInputAttributeName)`: take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the US integer formatted count of the number of values observed of the given attribute for records which match the cell.
* `aggregators['Count Unique Values'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the US integer formatted count of the number of unique values observed. 
* `aggregators['List Unique Values'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns a CSV string listing of the unique values observed.
* `aggregators['Sum'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the US floating formatted sum of the values observed.
* `aggregators['Integer Sum'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the US integer formatted sum of the values observed.
* `aggregators['Average'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the US floating formatted average of the values observed.
* `aggregators['Minimum'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the US floating formatted minimum value of the unique values observed.
* `aggregators['Maximum'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the US floating formatted maximum value of the unique values observed.
* `aggregators['Sum over Sum'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the US floating formatted quotient of the values observed.
* `aggregators['80% Upper Bound'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the US floating formatted quotient "upper" 80% bound of the values observed.
* `aggregators['80% Lower Bound'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the US floating formatted quotient "lower" 80% bound of the values observed.
* `aggregators['Sum as Fraction of Total'](aggInputAttributeName)`:  take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter) and returns the formatted fraction percentage of the values observed to the `type` ('total', 'row', and 'col' are the only valid values for `type`).



* `fractionOf(wrapped, type, formatter)`: take as arguments an aggregator-generating function, a string to denote the selector type, and a [[Data-Formatter]] and returns an aggregator-generating function and returns the formatted fraction percentage of the values observed to the `type` ('total', 'row', and 'col' are the only valid values for `type`).

The `aggregator` which will be used by the instantiated [[RenderingEngine]]'s `dataView` will be the one denoted by the `aggregatorName` parameter of the  [[RenderingEngine]] `draw()` or the configured value of the [[RenderingEngine]] `aggregator.name`. Any desired `aggregator`'s must be configured with the `ngRndr.aggregators` module.

* `add(name, aggregator)`: Adds an `aggregator` function by `name` for fast lookup..
* `list()`,  Lists the available `aggregator` plugins.

##Built-in `ngRndr.aggregators` and `ngRndr.aggregatorTemplates` modules

Some built-in aggregator generators are available in the `ngRndr.aggregators` dictionary, and these are created by using less-the specialized `ngRndr.aggregatorTemplates` singleton object of aggregator generator generators functions described under [[AggregatorTemplates]].

For example, calculating the sort of rate above is pretty common, so ng-rndr already includes a `sumOverSum` aggregator template that you can wrap for this purpose, like this:

```javascript
// for the purpose of this example let's assume that variables `aggregatorTemplates` is a dictionary of `functions for creating aggregator-generating functions' and `aggregators`is a dictionary of  functions which can be used to *generate* an `renderingEngine.aggregator.aggregate` function (see [[RenderingEngine]] for more details) is available in the current lexical scope (they could have been injected, created, or passed in).
var sumOverSum = aggregatorTemplates.sumOverSum;
var successRate = function() { return sumOverSum()(["successes", "trials"]); }
//configure the new aggregator-generating function 
aggregators.add('Success Rate', successRate);
```

The careful reader will note an extra set of parentheses in the snippet above: `sumOverSum()(["successes", "trials"])`. This is where you can pass in extra parameters to the template, most usefully a custom output formatting function. If you are writing a 'language pack' for [[Localization]] purposes, this is where you can specify your thousands and decimal separators etc. Additionally, if you are creating an aggregator you know will be used for percentages, you can add `%` as a suffix, or if you know the aggregator operates on currencies, you can prefix a `$` and put negative values in parentheses.

## <a name="adding-aggregators">Writing your own aggregators

There are a couple situations where you will find you will need to develop you own aggregators.

One such situation would be when creating and configuring a new `DataView` (please see [[DataViews]] for more details). Another situation is if you are using ng-rndr in a context where you already know the attribute-names in the data, as well as the types of cell-values your users will want to see (i.e. you are writing a reporting system) then you can create your own aggregation functions.

As an example, let's say you are using ng-rndr to generate summary tables for  data which has a `trials` attribute and a `successes` attribute and you know that your users will care a lot about the success rate, which is defined as the sum of successes over the sum of trials. You could therefore create an aggregator-generating function and add it to the `aggregators` dictionary as follows:

```javascript
var successRate = function() {
  return function() {
    return {
      sumSuccesses: 0,
      sumTrials: 0,
      push: function(record) {
        if (!isNaN(parseFloat(record.successes))) {
          this.sumSuccesses += parseFloat(record.successes);
        }
        if (!isNaN(parseFloat(record[denom]))) {
          return this.sumTrials += parseFloat(record.trials);
        }
      },
      value: function() { return this.sumSuccesses / this.sumTrials; },
      format: function(x) { return x; },
      numInputs: 0
    };
  };
};

aggregators.add('Success Rate', successRate);
```