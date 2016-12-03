The [[RenderingEngine]] `dataView` object defines how the `renderer` will actually interact with the data. It takes as parameters a `data` object (the accepted format of this object is dependant upon the `DataView`, see [[PivotData]] as an example) and an `options` object and instantiates a `dataView` that will be passed to the `render()` function of the configured `renderer` plugin as well as the configured `renderer` options.

## The `ngRndr.dataViews` module

The `ngRndr.dataViews` singleton is a dictionary of such `DataView` object factories. It stores them for fast lookup throughout ng-rndr and has the following methods: 

* `add(name, DataView, meta)`: It takes as parameters the lookup `name` of the `DataView` object factory (any string will do but please note that you can only register one `DataView` object factory per name), the `DataView` object factory, and a `meta` object used to initialize the `DataView` when constructing a [[RenderingEngine]]'s `dataView` object.
* `list()`,  Lists the available `DataView` object factories.

ng-rndr data interaction object factories must be configured before they can become available throughout the ng-rndr modules. You can also create you own `DataView` object factory as a plugin and resigter it with the `ngRndr.dataViews` singleton for availaibility. The data view mechanism is fairly generic, so it should be possible to write some interesting data views in a variety of frameworks. ng-rndr ships with the [[PivotData]] data view and would be a good place to start when beginning to develop a `dataView`. To register a `DataView` object factory:

```javascript
// for the purpose of this example let's assume that variabled `DataView` is an object factory and is available in the current lexical scope (it could have been injected, created, or passed in).
dataViews.add('Data view name', DataView, function() {
    return {/*Data view meta*/}
});
```