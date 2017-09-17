## DataTables

In order to use these you must first include the `datatables_renderers.js` file. This Universal Module Definition (UMD) can be loaded with NativeJS, AMD, or CJS. Once loaded the DataTables renderer is available for use and has the following available options that may be set during configuration: 

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`clazz` | (optional) array | [] | The array of style names to apply to the table.
`heightOffset` | (optional) number | 0 | This offset is added to the height of that container during rendering.
`widthOffset` | (optional) number | 0 | This offset is add to the width of that container during rendering.
`locales` | object | (optional) {} | The dictionary of locales where the key is the locale name.
`colorScaleGenerator` | (optional) function |  | The color scale generating generator function for the DataTables Heatmap renderer. It takes in `values` as an arguement and returns a function that will compare the cell value to the range defined by the `values` and return an rgb value.

And it returns an object with the following keys: 

Key  | Type | Description
---- | ---- | -----------
`html` | jQuery | The element to be appended to the DOM.

*DataTable Renderers note:* When a column label cell, row label cell, or pivot value cell is double-clicked the DataTable renderer will tirgger a colLabelDrillDownEvent, rowLabelDrillDownEvent, or pvtValueDrillDownEvent respectively on the window object and will pass as aregurements the event object of the double-clicked cell as well as the rendering engine id. This allows for filtering and drill-down capabilities but the implementation is left to the users of ng-rndr and their specific use case.