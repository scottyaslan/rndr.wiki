## The `PivotData` Object factory

The `PivotData` is one type of `dataView` object factory that ships with ng-rndr and may be passed into any `PivotData` compatable `renderer` plugin. It essentially wraps a tree of aggregator objects and provides some accessors to list all the `rowKey` and `colKey` values in the tree, and some other information useful to generate views of data:

* `getAggregator(rowKey, colKey)`: returns the aggregator object at that point in the tree. Passing in the empty arrary `[]` for either or both parameter will return a total aggregator: row totals by passing in `[]` for `colKey`, column totals by passing in `[]` for `rowKey` and an overall total by passing in `[]` for both parameters.
* `getColKeys()`, `getRowKeys()`: return arrays of values that can be passed into `getAggregator()`. These values are arrays of attribute-values from the underlying data set, so these functions return arrays of arrays of strings.

Once a renderer has queried out an aggregator object, it can get the value by calling `value()`.

## Registering the `PivotData` data view object factory

In order to use this data view you must first include the `PivotData.js` file. This Universal Module Definition (UMD) can be loaded with AMD or CJS and will add itself to `window.ngRndr.plugins.DataViews.PivotData`. Once loaded then register the data view:

```javascript
// for the purpose of this example let's assume that variable `dataViews` is the `ngRndr.dataViews` module and is available in the current lexical scope (it could have been injected, created, or passed in).
dataViews.add('PivotData', window.ngRndr.plugins.DataViews.PivotData);
```

The PivotData object factory leverages the following options that may be set during configuration:

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`sorters` | (optional) function | function() {} | The "sort function generator " function used to sort attributes for rows and cols. If the not set a fairly simple `naturalSort()` provided by the `ngRndr.dataUtils` module will be used.

## The `PivotData` meta data

The `meta` for a `PivotData` object is an object with the following keys:

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`rows`  | array of strings | [] | The array of attribute names to use as rows
`cols` | array of strings | [] | The array of attribute names for use as columns
`hiddenAttributes` | array of strings | [] |  The attribute names to omit
`attributeFilterExclusions` | object of arrays of strings | {} | object whose keys are attribute names and values are arrays of attribute values which denote records to exclude from rendering.
`sorters` | object | {} | The dictionary of sorting functions where the key is the name of the attribute to which the sorting function will be applied.

## The `PivotData` data input formats

The input data is a set of **records** with **attributes** rather than rows with columns, as the pivot table output of the DataTables `renderer` has rows and columns and having separate nomenclature keeps things from getting confusing.

PivotData can consume:

###CSV Files

Output of [jquery-csv](https://code.google.com/p/jquery-csv/)

```html
<script>
    var input = $.csv.toArrays(csvString);
</script>
```

###Arrays of objects

One object per record, the object's keys are the attribute names.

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

One sub-array per record, the first sub-array contains the attribute names.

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