## The `PivotData` Object factory

The `PivotData` is one type of `dataView` object factory that ships with ng-rndr and may be passed into any `PivotData` compatable `renderer` function. It essentially wraps a tree of aggregator objects and provides some accessors to list all the `rowKey` and `colKey` values in the tree, and some other information useful to generate views of data:

* `getAggregator(rowKey, colKey)`: returns the aggregator object at that point in the tree. Passing in the empty arrary `[]` for either or both parameter will return a total aggregator: row totals by passing in `[]` for `colKey`, column totals by passing in `[]` for `rowKey` and an overall total by passing in `[]` for both parameters.
* `getColKeys()`, `getRowKeys()`: return arrays of values that can be passed into `getAggregator()` above. These values are arrays of attribute-values from the underlying data set, so these functions return arrays of arrays of strings.
* `colVars`, `rowVars`: these are arrays of attribute-names from the underlying data set which define the `PivotData` structure

Once a renderer has queried out an aggregator object, it can get the value by calling `value()`.

## Registering the `PivotData` `dataView`

```javascript
// for the purpose of this example let's assume that variabled `PivotData` is an object factory and is available in the current lexical scope (it could have been injected, created, or passed in).
dataViews.add('PivotData', PivotData, function() {
    return {
        rows: [],
        cols: [],
        derivedAttributes: {},
        hiddenAttributes: [],
        attributesAvailableForRowsAndCols: [],
        aggInputAttributeName: [],
        sorted: false,
        attributeFilterExclusions: {}
    }
});
```

The `meta` is an object with the following keys:

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`rows`  | array of strings | [] | array of attribute names to use as rows
`cols` | array of strings | [] | array of attribute names for use as columns
`aggregator` | function | `count()`  | constructor for an object which will aggregate results per cell (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Aggregators))
`aggregatorName` | string | `"Count"`  | Name of the aggregator, used for display purposes in some renderers
`renderer` | function | `table()` | generates output from pivot data structure (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Renderers))
`derivedAttributes` | object of functions | {} | object to define derived attributes (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Derived-Attributes))
`dataClass` | function | `$.pivotUtilities.PivotData` | Constructor for the data class to be built and passed to the Renderer (should be a subclass of the default)
`filter` | function | `function(){return true;}` | called on each record, returns `false` if the record is to be excluded from the input before rendering or `true` otherwise
`sorters` | function | `function(){}` |  called with an attribute name and can return a function which can be used as an argument to `Array.sort` for output purposes. If no function is returned, the default sorting mechanism is a built-in "natural sort" implementation. Useful for sorting attributes like month names, see [example](http://nicolas.kruchten.com/pivottable/examples/montreal_2014.html).
`rendererOptions` | object | {} | object passed through to renderer as options
`localeStrings` | object | `en` strings | locale-specific strings for error messages (see `locale` parameter below)
`rows` | array of strings | [] | attribute names to prepopulate in row area
`cols` | array of strings | [] | attribute names to prepopulate in cols area
`vals` | array of strings | [] | attribute names to prepopulate in vals area (gets passed to aggregator generating function)
`aggregators` | object of functions | (common aggregators) | dictionary of generators for aggregation functions in dropdown (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Aggregators))
`aggregatorName` | string | first key in `aggregators` | aggregator to prepopulate in dropdown i.e. key to `aggregators` object 
`renderers` | object of functions | (various renderers) | dictionary of rendering functions (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Renderers))
`rendererName` | string | first key in `renderers` | renderer to prepopulate in dropdown, i.e key to `renderers` object
`derivedAttributes` | object of functions | {} | defines derived attributes (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Derived-Attributes))
`dataClass` | function | `$.pivotUtilities.PivotData` | Constructor for the data class to be built and passed to the Renderer (should be a subclass of the default)
`filter` | function | `function(){return true;}` | called on each record, returns `false` if the record is to be excluded from the input before rendering or `true` otherwise 
`inclusions` | object of arrays of strings | {} | object whose keys are attribute names and values are arrays of attribute values which denote records to include in rendering; used to prepopulate the filter menus that appear on double-click (overrides `exclusions` below)
`exclusions` | object of arrays of strings | {} | object whose keys are attribute names and values are arrays of attribute values which denote records to exclude from rendering; used to prepopulate the filter menus that appear on double-click
`hiddenAttributes` | array of strings | [] |  contains attribute names to omit from the UI
`sorters` | function | `function(){}` | called with an attribute name and can return a function which can be used as an argument to `array.sort` for output purposes. If no function is returned, the default sorting mechanism is a built-in "natural sort" implementation. Useful for sorting attributes like month names, see [example](http://nicolas.kruchten.com/pivottable/examples/montreal_2014.html).
`onRefresh` | function | `function(){}` | called upon renderer refresh with an object representing the current UI settings (see [example](http://nicolas.kruchten.com/pivottable/examples/onrefresh.html))
`menuLimit` | integer | 50 | maximum number of values to list in the double-click menu 
`autoSortUnusedAttrs` | boolean | false | controls whether or not unused attributes are kept sorted in the UI
`unusedAttrsVertical` | boolean or integer | 85 | controls whether or not unused attributes are shown vertically instead of the default which is horizontally. true means always vertical, false means always horizontal. If set to a number (as is the default) then if the attributes' names' combined length in characters exceeds the number then the attributes will be shown vertically
`rendererOptions` | object | {} | passed through to renderer as options
`localeStrings` | object | `en` strings | locale-specific strings for UI display (see `locale` parameter below)

## The `PivotData` `aggregator` key

The `aggregator` key of the `PivotData` object defines what will end up in the cells of the pivot table. It needs to be a function which gets called once per cell in the pivot table and returns an object with the following keys:

* `push`: a function which takes a record from the input, this function is called once per record which matches the cell
* `value`: a function which returns the value to be stored in the cell
* `format`: a function which takes a value and returns a formatted string representation
* `numInputs`: (defaults to 0) an integer which specifies how many input parameters should be set as inputs for this aggregator

Aggregator functions receive 3 parameters: a `PivotData` object, a `rowKey` and a `colKey`. The key parameters define where in the table this aggregator is located, and the reference to the `PivotData` object allows cell values to depend upon each other. Your can also use the `rowKey` and `colKey` parameters to determine if you are in a total cell (`null` for `rowKey` means you are in a column total cell, `null` for `colKey` means you are in a row total cell, and `null` for both means you are in the grand total cell). See the [[PivotData]] documentation for a description of the `PivotData` object. These parameters are useful for accessing row/col/overall 'total' values for normalization. See the `fractionOf` aggregatorTemplate in the source for an example of how to do this.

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

## The `PivotData` data input formats

The input data is a set of **records** with **attributes** rather than rows with columns, as the pivot table output has rows and columns and having separate nomenclature keeps things from getting confusing.

PivotData can consume:

###CSV Files

the output of [jquery-csv](https://code.google.com/p/jquery-csv/)

```html
<script>
    var input = $.csv.toArrays(csvString);
</script>
```

###Arrays of objects

one object per record, the object's keys are the attribute names.

```html
<script>
    var input = [
        {
            "attr1": "value1_attr1",
            "attr2": "value1_attr2",
            //...
        },
        {
            "attr1": "value2_attr1",
            "attr2": "value2_attr2",
            //...
        },
        //...
    ];
</script>
```

###Arrays of arrays

one sub-array per record, the first sub-array contains the attribute names.

```html
<script>
    var input = [
        ["attr1", "attr2"],
        ["value1_attr1", "value1_attr2"],
        ["value2_attr1", "value2_attr2"],
        //...
    ];
</script>
```

###Functions that call back

The function will be called with a callback that takes an object as a parameter.

```html
<script>
    var input = function(callback) {
        callback({
            "attr1": "value1_attr1",
            "attr2": "value1_attr2",
            //...
        });
        callback({
            "attr1": "value2_attr1",
            "attr2": "value2_attr2",
            //...
        };
        //...
    };
</script>
```

###jQuery References to Simple Tables

If there exists in the DOM a table with a `thead` and `tbody` then a jQuery reference to that table will be accepted as input. Attribute names are assumed to be in `th` elements in `thead` and values are assumed to be in `td` elements in `tbody`

```html
<script>
    var input = $("#input");
</script>

<table id="input">
    <thead>
        <tr>
            <th>attr1</th>
            <th>attr2</th>
            <!-- etc... -->
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>value1_attr1</td>
            <td>value1_attr2</td>
        </tr>
        <tr>
            <td>value2_attr1</td>
            <td>value2_attr2</td>
        </tr>
            <!-- etc... -->
    </tbody>
</table>
```