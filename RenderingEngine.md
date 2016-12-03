The `ngRndr.RenderingEngine` is an object factory representing the metadata model of the data visualization with the following keys: 

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`id` | string | 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx' | The UUID of this rendering engine.
`title` | string | 'Untitiled' | The title of this rendering engine.
`rendererName` | string | 'Untitiled' | The name of the renderer plugin.
`aggregator` | object | { name: 'Count', aggregate: function() {}, numInputsToProcess: [], aggInputAttributeName: [] } | The aggregator of this rendering engine.
`aggregator.name` | string | 'Count' | The name of the aggregator for this rendering engine.
`aggregator.aggregate` | function | function() {} | The name of the aggregator for this rendering engine.
`aggregator.numInputsToProcess` | array | [] | The number aggregator for this rendering engine.
`aggregator.aggInputAttributeName` | array | [] | The name of the aggregator for this rendering engine.
`dataView` | object | {} | The dataView of this rendering engine.
`localeName` | string | 'en' | The name of the locale. If this is set to something other than `en` you will have to load a locale-specific 'language pack' which creates this locale object before calling `draw()`. See [[Localization]] for more info.

and had the following prototype methods:

* `initializeAggregator(aggregatorName)`: initializes the aggregator-generating function .
* `draw(element, data, rendererName, aggregatorName, localeName)`: returns a deferred. The resolved callback will be passed an object defined by the `renderer`. Please see the documentation for [[Renderers]].

NOTE: The `ngRndr.RenderingEngine` protoype can be extended to support additional functionality based on needs.

```javascript
RenderingEngine.prototype.newCapability = function() {
    var renderingEngine = this;
    //Do some work.
};
```

Now when using the `ngRndr.RenderingEngine` factory you will find that all "renderingEngine" objects created will have a `newCapability()` method available on their prototype.