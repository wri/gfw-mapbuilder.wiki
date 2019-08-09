## Intro
Welcome to the analysis module config page. Here you can learn how to add custom analysis modules. The property in [`resources.js`](https://github.com/wri/gfw-mapbuilder/blob/develop/src/resources.js) that you will need to edit is `analysisModules`. It is an array of analysis module objects that describe the analysis and any UI elements that may need to accompany it.

## Module example

```js
analysisModules = [
  ...,
  {
    analysisId: 'NEW_ANALYSIS_MODULE',
    chartType: 'badge',
    label: {
      en: 'New Analysis Module'
    },
    title : {
      en: 'New Analysis Module'
    },
    description : {
      en: 'Description for New Analysis Module'
    },
    useGfwWidget: true,
    widgetId: '95c2c559-ca78-4b7a-b18b-7b2bca14ce83',
    uiParams: 'none'
  }
]
```

This is an example of a module that you may configure with no UI elements or parameters.

For information on how to set up your Vega Chart GFW Widget, see [GFW Widget](http://github.com/wri/gfw-mapbuilder/wiki/GFW-Widget/)

For information on the supported `chartTypes`, see [Chart Types](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module:-Chart-Types) wiki page.

If you would like to add parameters see the [Params](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module:-Params) wiki page.

If you would like one of your api endpoint parameters to be configured by the user see the [UI Params](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module:-UI-Params) wiki page. 
