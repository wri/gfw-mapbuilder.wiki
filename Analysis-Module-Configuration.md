## Intro
Welcome to the analysis module config page. Here you can learn how to add custom analysis modules. The property in [`resources.js`](https://github.com/wri/gfw-mapbuilder/blob/develop/src/resources.js) that you will need to edit is `analysisModules`. It is an array of analysis module objects that describe the analysis and any UI elements that may need to accompany it.

MapBuilder analysis leverage endpoints in the GFW API for running analysis and also uses VEGA widgets stored in the API to render the analysis results. To do this, MapBuilder passes params to a VEGA widget which are then appended to the analysis url contained in the VEGA specification. For more information on how to configure VEGA widgets and for examples of existing widgets in MapBuilder please consult the [MapBuilder Vega](https://github.com/wri/mapbuilder-vega) wiki.

For more information on how to post VEGA widgets for MapBuilder to the API consult the [Resource Watch API](https://resource-watch.github.io/doc-api/index-rw.html#what-is-a-widget) documentation.  

## Module example
 

Every analysis included in the analysis module should include the following information:

| Fiele     | Description |
| ----------- | ----------- |
| analysisId   | Unqiue ID for the analysis|
| chartType   | The type of VEGA chart, available options are `"pie"`, `"badge"`, `"bar"`, and `"line"`. For more information on available chart types please consult the [Chart Types](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module:-Chart-Types) section of the wiki.|
| Label   | Object containing a label for the analysis. You may configure the analysis to support multiple languages by listing multiple label key-attribute pairs. The label will be visible in the drop-down of your analysis.
| Title   | Object containing a title for the analysis. You may configure the analysis to support multiple languages by listing multiple title key-attribute pairs. The title will be once you select an analysis from the drop down.
| Description   | Object containing a description for the analysis. You may configure the analysis to support multiple languages by listing multiple title key-attribute pairs. The Description will be once you select an analysis from the drop down.
| useGfwWidget   |Set to `"true"` to use a widget hosted in the GFW API. Since Vega is now the default for MapBuilder, all widgets should be stored in the GFW API. Thus, this property should always be set to true.|
|widgetId|The ID for your widget in the GFW API. |
|params|The params property is used to specify any static query params you want to pass along with the request to the VEGA widget. This property should be an array of objects. The objects should have two properties `name` and `value`.|
|uiParams|The uiParms property is used to specify and query params which you want to let your users control. Currently, three types of uiParams are supported `Range Slider`, `Datepicker`, and `Tree Cover Density`. You may optionally choose to allow a user to select param values before running the analysis. Note: This is not required. If you don't need/want to use this you uiParams you will need to add `"uiParams": "none"` to your configuration.|

### Sample Analysis Module

This is an example of a module that you may configure with no UI elements or parameters. 
```js
analysisModules = [
  ...,
  {
    "analysisId": "NEW_ANALYSIS_MODULE",
    "chartType": "badge",
    "label": {
      "en": "New Analysis Module"
    },
    "title" : {
      "en": "New Analysis Module"
    },
    "description" : {
      "en": "Description for New Analysis Module"
    },
    "useGfwWidget": true,
    "widgetId": "95c2c559-ca78-4b7a-b18b-7b2bca14ce83",
    "uiParams": "none"
  }
]
```

This is an example of the analysis Module used for the GFW Tree Cover Loss Analysis. The analysis includes two UI Params. One is a `"rangeSlider"` and lets the user select the time period for analysis. The other is type `"tcd"`and lets the user select a tree cover density threshold for the analysis.

The screenshot below shows an example of what the Analysis Module will look like to your users.

![Analysis Module](https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/wiki/Analysis_Module.png)

For information on how to set up your Vega Chart GFW Widget, see [GFW Widget](http://github.com/wri/gfw-mapbuilder/wiki/GFW-Widget/)

For information on the supported `chartTypes`, see [Chart Types](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module:-Chart-Types) wiki page.

If you would like to add parameters see the [Params](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module:-Params) wiki page.

If you would like one of your api endpoint parameters to be configured by the user see the [UI Params](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module:-UI-Params) wiki page. 
