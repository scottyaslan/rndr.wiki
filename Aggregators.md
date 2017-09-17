The `aggregator` property of an instantiated [[RenderingEngine]] will be injected into the `dataView` during construction and is an object with the following keys:

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`name`  | string | 'Count' | The name of the aggregator.
`aggregate`  | function | ... | The aggregator generating function.
`aggInputAttributeName`  | array | [] | The string names of the attributes to use as inputs for the aggregator.

The `aggregator.aggregate` function *generates* a function that defines how data is aggregated (in the case of [[PivotData]] it defines what will end up in the cells of the pivot table). It should take as an argument an array of attribute-names (which is specified by the instantiated [[RenderingEngine]]'s `aggregator.aggInputAttributeName` parameter), and which returns a function that is appropriate and consumable by the instantiated [[RenderingEngine]]'s configured `dataView`.

Aggregator functions receive 3 parameters: a `dataView` object, a `rowKey` and a `colKey`. The key parameters define where in the table this aggregator is located, and the reference to the `dataView` object allows cell values to depend upon each other. Your can also use the `rowKey` and `colKey` parameters to determine if you are in a total cell (`null` for `rowKey` means you are in a column total cell, `null` for `colKey` means you are in a row total cell, and `null` for both means you are in the grand total cell). These parameters are useful for accessing row/col/overall 'total' values for normalization. See the `fractionOf` aggregatorTemplate in the source for an example of how to do this.

Here is an example aggregator "count", which will just return the number of records which match the cell:

```javascript
var count = function(data, rowKey, colKey) {
  return {
    count: 0,
    push: function(record) { this.count++; },
    value: function() { return this.count; },
    format: function(x) { return x; },
 };
};
```

This function is what defines the aggregate values for visualization. It needs to be a function which gets called once per 'cell' (in the tabular view of the data) and returns an object with the following keys:

* `push`: a function which takes a record from the input, this function is called once per record which matches the cell
* `value`: a function which returns the value to be stored in the cell
* `format`: a function which takes a value and returns a formatted string representation
* `numInputs`: (defaults to 0) an integer which specifies how many input parameters should be set as inputs for this aggregator

##Built-in `$rndrAggregators`

The `$rndrAggregators` singleton | object of `aggregator` functions | (various aggregators) | is a dictionary of functions which can be used for the `aggregator.aggregate` parameter. All `$rndrAggregators` functions have been tested with the [[PivotData]] but users should note these may not work with any new or custom [[DataViews]]. Each `DataView` object factory has the `Aggregators` in scope however so creating and configuring a new/custom "aggregator" to play nicely with the new/custom "data view" should be straight forward (see [Writing your own aggregators](#adding-aggregators)). The following are shipped with `$rndrAggregators` by default:

* `aggregators['Count'](aggInputAttributeName)`: takes as an argument an array of attribute-names and returns the US integer formatted count of the number of values observed of the given attribute for records which match the cell.
* `aggregators['Count Unique Values'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US integer formatted count of the number of unique values observed.
* `aggregators['List Unique Values'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns a CSV string listing of the unique values observed.
* `aggregators['Sum'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US floating formatted sum of the values observed.
* `aggregators['Integer Sum'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US integer formatted sum of the values observed.
* `aggregators['Average'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US floating formatted average of the values observed.
* `aggregators['Minimum'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US floating formatted minimum value of the unique values observed.
* `aggregators['Maximum'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US floating formatted maximum value of the unique values observed.
* `aggregators['Sum over Sum'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US floating formatted quotient of the values observed.
* `aggregators['80% Upper Bound'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US floating formatted quotient "upper" 80% bound of the values observed.
* `aggregators['80% Lower Bound'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US floating formatted quotient "lower" 80% bound of the values observed.
* `aggregators['Sum as Fraction of Total'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US percentage formatted quotiant of the sum of the values observed to the 'total'.
* `aggregators['Sum as Fraction of Rows'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US percentage formatted quotiant of the sum of the values observed to the 'row'.
* `aggregators['Sum as Fraction of Columns'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US percentage formatted quotiant of the sum of the values observed to the 'col'.
* `aggregators['Count as Fraction of Total'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US percentage formatted quotiant of the count of the values observed to the 'total'.
* `aggregators['Count as Fraction of Rows'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US percentage formatted quotiant of the count of the values observed to the 'row'.
* `aggregators['Count as Fraction of Columns'](aggInputAttributeName)`:  takes as an argument an array of attribute-names and returns the US percentage formatted quotiant of the count of the values observed to the 'col'.
* `add(name, aggregator)`: Adds an `aggregator` function by `name` for fast lookup..
* `list()`,  Lists the available `aggregator` plugins.

##The `ngRndr.aggregatorTemplates` module

The built-in aggregator generators available in the `$rndrAggregators` module are created by using the less-specialized `ngRndr.aggregatorTemplates` singleton object of aggregator generator generators functions described under [[AggregatorTemplates]].

For example, calculating the sort of rate above is pretty common, so ng-rndr already includes a `sumOverSum` aggregator template that you can wrap for this purpose, like this:

```javascript
// for the purpose of this example let's assume that the variable `aggregatorTemplates` is the `ngRndr.aggregatorTemplates` module and the variable `aggregators` is the `$rndrAggregators` module and both are available in the current lexical scope (they could have been injected, created, or passed in).
var sumOverSum = aggregatorTemplates.sumOverSum;
var successRate = function() { return sumOverSum()(["successes", "trials"]); }
//configure the new aggregator-generating function 
aggregators.add('Success Rate', successRate);
```

The careful reader will note an extra set of parentheses in the snippet above: `sumOverSum()(["successes", "trials"])`. This is where you can pass in extra parameters to the template, most usefully a custom output formatting function. If you are writing a 'language pack' for [[Localization]] purposes, this is where you can specify your thousands and decimal separators etc. Additionally, if you are creating an aggregator you know will be used for percentages, you can add `%` as a suffix, or if you know the aggregator operates on currencies, you can prefix a `$` and put negative values in parentheses.

## <a name="adding-aggregators">Writing your own aggregators

There are a couple situations where you will find you will need to develop you own aggregators. One such situation would be when creating and configuring a new `DataView` (please see [[DataViews]] for more details). Another situation is if you are using ng-rndr in a context where you already know the attribute-names in the data, as well as the types of cell-values your users will want to see (i.e. you are writing a reporting system) then you can create your own aggregation functions.

As an example, let's say you are using ng-rndr to generate summary tables for  data which has a `trials` attribute and a `successes` attribute and you know that your users will care a lot about the success rate, which is defined as the sum of successes over the sum of trials. You could therefore create an aggregator-generating function and add it to the `aggregators` dictionary as follows:

```javascript
// for the purpose of this example let's assume that the variable `aggregators` is the `$rndrAggregators` module and is available in the current lexical scope (they could have been injected, created, or passed in).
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