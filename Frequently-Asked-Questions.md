Some issues/questions come up more than once and I'll try to pull together some boilerplate answers here.

* [Multiple Aggregators](#multi)
* [Accessing/saving State](#accessingsaving-state)
* [Server-side integration](#server-side-integration)
* [Input Data Size](#input-data-size)
* [Pagination in built-in Table Renderer](#pagination)
* [Drilldown in built-in Table Renderer](#drilldown-in-datatable-renderer)
* [Subtotals in built-in Table Renderer](#subtotals)
* [Heatmap Color Scale](#heatmap-color-scale)
* [Exporting DataTable renderer output to Excel](#exporting-datatable-renderer-output-to-excel])
* [Exporting Google Charts renderer output to image](#exporting-gchart-renderer-output-to-image])
* [Supporting Charting library X ](#supporting-charting-library-x)
* [Pie Charts in the chart renderers](#pie-charts-in-the-chart-renderers)

### <a name="multi">Multiple Aggregators

**Question**: How can I use multiple aggregators? For example, showing a table which has sum(x) and avg(x) or sum(x) and sum(y)?

**Current answer**: `rndr` data views currently support use of only one Aggregator. I'm not sure how to gracefully support the creation of multiple Aggregators, nor am I clear on how Renderers like the Google Chart Renderers would support multiple Aggregators. If you need this feature you could implement your own custom Aggregator which displays multiple values, or your own custom Renderer using the built-in DataTable Renderer as a starting point.

### <a name="accessingsaving-state">Accessing/saving State

**Question**: How can I access the state of a visualization?

**Current answer**: The short answer is that it is possible to serialize an `rndr` visualization to a JSON string. See the documentation for [[RenderingEngine]] `meta()`. But the specific implementation for doing so is left to the users of this library.

### <a name="server-side-integration">Server-side integration

**Question**: Can I integrate `rndr` with an OLAP Server? Can some of the computation be done server-side?

**Current answer**: `rndr` is designed to be a browser-side component, and requires all the data that it is to operate on to be supplied up front in the browser: no AJAX-style interactions once loaded. In that sense, you can integrate this library with any server which is able to provide data in a compatible format, but there is no 'deep' integration beyond the original data load. That said, one could potentially use the rendering engine metadata available through [[RenderingEngine]] `meta()` to gather the necessary information to make a call to an OLAP server, update the data view, and `draw()` the visualization.

### <a name="input-data-size">Input Data Size

**Question**: How big can the input data be?

**Current answer**: The best answer so far is "try it and see", as the performance of the system will depend on the machine/browser being used, the exact nature of the aggregators etc. It's proven difficult to give rules of thumb for estimating what will work well beyond 100,000 records, but certainly up to that point results seem satisfactory for most applications.

### <a name="pagination">Pagination in the DataTable Renderer

**Question**: Can I paginate the results in the built-in DataTable renderer?

**Current answer**: This is not a supported feature of the DataTable (or any) built-in renderer. However, the excellent [Datatables](https://datatables.net/) jquery plugin provides many extensions and plugins which can eaily be applied to the output of the [[DataTable]] renderer AND it supports pagination.

### <a name="drilldown-in-datatable-renderer">Drilldown in built-in DataTable Renderers

**Question**: How can I get 'drilldown' functionality in the built-in DataTable, Heatmaps, and DataTable Barcharts renderer so that when I double-click on a cell, the relevant records are somehow made visible?

**Current answer**: Some pivot table implementations allow you to 'drill down' or 'drill through' a given table cell to get more information about the records that a cell is summarizing. This is possible with the built-in DataTable Renderer but you must implement your own listener (See [[RenderersProvider]] DataTables section for information on triggering events) to provide 'deep' integration beyond the original data load. See [Server-side integration](#server-side-integration) as well.

### <a name="subtotals">Subtotals with Expand/Collapse in built-in DataTable renderer

**Question**: How can I display subtotals in the built-in DataTable Renderer?

**Current answer**: The built-in DataTable renderer doesn't support subtotals.  However, the excellent [Datatables](https://datatables.net/) jquery plugin provides many extensions and plugins which can eaily be applied to the output of the [[DataTable]] renderer AND it supports subtotals.

### <a name="heatmap-color-scale">DataTable Heatmap renderer Color Scale

**Question**: How can I get a different color scale than the default white-to-red?

**Current answer**: You can set the `colorScaleGenerator` parameter on the options arguement when configuring the DataTable renderer to specify a custom color scale. See [[DataTables]].

### <a name="exporting-datatable-renderer-output-to-excel">Exporting DataTable renderer output to Excel

**Question**: How can I export the output of the built-in DataTable Renderer to Excel?

**Current answer**: Again, the excellent [Datatables](https://datatables.net/) jquery plugin provides many extensions and plugins which can eaily be applied to the output of the [[DataTable]] renderer AND its 'Buttons' extension can be used to download a CSV, print, or even export to PDF.

### <a name="exporting-gchart-renderer-output-to-image">Exporting Google Charts renderer output to image

**Question**: How can I export the output of the Google Charts Renderer to PNGs?

**Current answer**: While possible this use case is not currently supported. Please feel free to implement a solution and issue a PR.

### <a name="supporting-charting-library-x">Supporting Charting library X (vis.js, Plottable.js etc)

**Question**: `rndr` ships with supported DataTable(s), Google Charts, and D3/C3 renderers, but there are many other visualization libraries out there. How can I use/are there plans to support my favorite visualization library?

**Current answer**: It is not a stated goal of this project to support every visualization library, but rather to structure the input for such libraries. If you really want to use a specific visualization library, your best bet is to start with one of the existing renderers and the documentation to creating your own custom renderer. You may also want to consider creating a custom data view for interacting with the data in your new custom renderer.

### <a name="pie-charts-in-the-chart-renderers">Pie Charts in the chart renderers

**Question**: Why aren't Pie Charts included in the Google or C3 renderers?

**Current answer**: For the [[PivotData]] data view powered visualizations Pie Charts give wrong/misleading output in Google Charts if activated naively so they are not included. In order for Pie Charts to be first class citizens, we would have to be able to display multiple pie charts at once (sharing legends!), based on what configured in the 'columns' of the data view meta, but neither Google Charts nor C3 easily make it possible to do this at the moment.