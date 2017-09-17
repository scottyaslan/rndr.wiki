## Google Charts

In order to use these you must first include the Google JS API in your `<head>`:
    
```html
 <script type="text/javascript" src="https://www.google.com/jsapi"></script>
```

And include this call somewhere early on in your Javascript code:

```javascript
google.load("visualization", "1", {packages:["corechart", "charteditor"]});
```

You must also include the `gcharts_renderers.js` file. This Universal Module Definition (UMD) can be loaded with NativeJS, AMD, or CJS. Once loaded the Google Charts renderer is available for use and has the following available options that can be set during configuration: 

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`heightOffset` | (optional) number | 0 | This offset is added to the height of that container during rendering.
`widthOffset` | (optional) number | 0 | This offset is add to the width of that container during rendering.
`locales` | object | {} | The dictionary of locales where the key is the locale name.
`gchart` | object | {} | The google chart options described [here](https://developers.google.com/chart/interactive/docs/customizing_charts).

And it returns an object with the following keys: 

Key  | Type | Description
---- | ---- | -----------
`html` | jQuery | The element to be appended to the DOM.