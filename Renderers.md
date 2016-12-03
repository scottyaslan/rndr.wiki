## The `ngRndr.renderers` module and `renderer` configuration

A `renderer` is a function that defines what the user will actually see. It takes as parameters a `dataView` object and an options object and returns an object. The object returned by the `renderer` is not documented as ng-rndr allows the `renderer` function to return any object required for the use case in which ng-rndr is being leveraged. It is required to provide a "finalization" function when configuring the `renderer` which should know what object will be returned from the `renderer` and how to use it to insert the visualization into the DOM.

The `renderers` singleton is an object/dictionary of such `renderer` functions. It takes as parameters the lookup name of the renderer (any string will do but please note that you can only register one `renerer` function to per name), the `renderer` plugin function, an options object, and the "finalization" function and stores them for fast lookup. It is injected into the [[RenderingEngine]] scope through IOC.

An ng-rndr `renderer` ("data visulization" function) must be configured before it can become available throughout the ng-rndr modules. You can create your own `renderer` function as a plugin and resigter it with the `ngRndr.renderers` dictionary for availaibility throughout ng-rndr. The renderer mechanism is fairly generic, so it should be possible to write some interesting renderers in a variety of frameworks (e.g. ng-rndr ships with a DataTable renderer that has some neat extensions for visualization such as Heatmaps and Table Barcharts.).

## DataTables

In order to use these, in addition to including the `datatables_renderers.js` file, you must first include Datatables in your `<head>`:

```html
<link rel="stylesheet" type="text/css" href="https://cdn.datatables.net/1.10.12/css/jquery.dataTables.min.css">
<script type="text/javascript" src="https://cdn.datatables.net/1.10.12/js/jquery.dataTables.min.js"></script>
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/c3/0.4.10/c3.min.js"></script>
```

Then register the plugin:

```javascript
// for the purpose of this example let's assume that variables `datatables_renderers` is a dictionary of `renderer` functions and is available in the current lexical scope (they could have been injected, created, or passed in).
renderers.add("DT - Table",
    datatables_renderers["Table"],
    {
        class: ['pvtTable', 'cell-border', 'compact', 'hover', 'order-column', 'row-border', 'zebra'], //defaut styling classes http://www.datatables.net/manual/styling/classes
        heightOffset: -148,
        widthOffset: 0,
        locales: {
            en: {
                localeStrings: {
                    renderError: "An error occurred rendering the results.",
                    computeError: "An error occurred computing the results.",
                    totals: "Totals"
                }
            }
        },
        dataViewName: 'PivotData'
    },
    function(element, result) {
        // remove old viz
        element.empty();
        // append the new viz
        element.append(result.html);
        // run post render function
        if (result.postRenderFunction) {
            result.postRenderFunction(result.html, result.postRenderOpts);
        }
    }
);
```

In addition to the DataTable, Heatmaps and Table Barcharts, ng-rndr ships with a few optional extra renderers that add charting support.

## C3 Charts

In order to use these, in addition to including the `c3_renderers.js` file, you must first include D3 and C3 in your `<head>`:

```html
<link rel="stylesheet" type="text/css" href="https://cdnjs.cloudflare.com/ajax/libs/c3/0.4.10/c3.min.css">
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.5/d3.min.js"></script>
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/c3/0.4.10/c3.min.js"></script>
```

## D3 Visualizations

In order to use these, in addition to including the `d3_renderers.js` file, you must first include D3 in your `<head>`:

```html
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.5/d3.min.js"></script>
```

## Google Charts

In order to use these, in addition to including the `gcharts_renderers.js` file, you must first include the Google JS API in your `<head>`:
    
```html
 <script type="text/javascript" src="https://www.google.com/jsapi"></script>
```

And include this call somewhere early on in your Javascript code:

```javascript
google.load("visualization", "1", {packages:["corechart", "charteditor"]});
```