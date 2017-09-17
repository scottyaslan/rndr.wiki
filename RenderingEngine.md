The `ngRndr.RenderingEngine` is an object factory representing the meta data model of the data visualization. It takes as arguements the `renderer` plugin name, the title (optional, defaults to 'Untitled'), the UUID (optional, if not given one is generated), the aggregator name (optional, defaults to 'Count'), the locale name (optional, defaults to 'en'), the derived attributes dictionary (optional, defaults to {}), and the aggregator input attributes names array (optional, defaults to []). An instantiated rendering engine has the following keys:

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`id` | string | 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx' | The UUID of this rendering engine.
`title` | string | 'Untitiled' | The title of this rendering engine.
`rendererName` | string | 'Untitiled' | The name of the `renderer` plugin.
`aggregator.name` | string | 'Count' | The name of the `aggregator` to configure for this rendering engine.
`aggregator.aggregate` | function | $rndrAggregators['Count'].aggregate | The name of the `aggregator` for this rendering engine.
`aggregator.aggInputAttributeName` | array | [] | The array of attribute names to input into the `aggregator.aggregate`.
`dataView` | object | {} | The `dataView` to pass to the configured `renderer` plugin for interaction with the data. The accepted format of this object is dependant upon the data view object factory being used )See [[PivotData]] as an example).
`localeName` | string | 'en' | The name of the locale to use with the configured `renderer` plugin. If this is set to something other than `en` you will have to load a locale-specific 'language pack' which creates this locale object before calling `draw()`. See [[Localization]] for more info.
`derivedAttributes` | array | [] | Assuming the confiugred `dataView` for this rendering engine supports derived attributes this array contains the string names of the functions from the '$rndrDerivedAttributes' angular service to be added as attributes to the original data set. *PivotData note:* In the case of [[PivotData]] this property of the rendering engine can be useful to make the data more pivot-friendly.
`sorters` | array | [] | Assuming the confiugred `dataView` for this rendering engine supports sorters this array contains the string names of the functions from the '$rndrSorters' angular service to be added as attributes to the original data set.

and had the following prototype methods:

* `setAggregator(aggregatorName, aggInputAttributeName)`: takes as arguements the string name of the aggregator and the array of attribute string names for input in the data aggregating function and sets the `aggregator.name`, `aggregator.aggInputAttributeName`, and the `aggregator.aggregate`aggregator-generating function.
* `draw(element, data)`: takes as arguements a jQuery referrence to the DOM element where the visaulization will be appended and the data to visualize (the accepted format of this data is dependant upon the configured data view) and returns a deferred which returns the resulting object from the configured renderer once resolved.
* `meta()`: returns the metadata for saving/initializing a rendering engine. This does NOT include the data being visualized. It is left to the users of ng-rndr to associate the data to a rendering engine.

NOTE: The `ngRndr.RenderingEngine` protoype can be extended to support additional functionality based on needs.

```javascript
RenderingEngine.prototype.newCapability = function() {
    var renderingEngine = this;
    //Do some work.
};
```

Now when using the `ngRndr.RenderingEngine` factory you will find that all "renderingEngine" objects created will have a `newCapability()` method available on their prototype.