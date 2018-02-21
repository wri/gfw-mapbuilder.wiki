## Intro
Welcome to the analysis module config page. Here you can learn about how to add your own analysis modules. The property in [`resources.js`](https://github.com/wri/gfw-mapbuilder/blob/develop/src/resources.js) that you will need to edit is `analysisModules`. It is an array of analysis module objects that describe the analysis and any UI elements that may need to accompany it.

## Module example

```js
analysisModules = [
  ...,
  {
    analysisId: 'NEW_ANALYSIS_MODULE',
    label: {
      en: 'New Analysis Module'
    },
    analysisUrl: 'https://production-api.globalforestwatch.org/v1/umd-loss-gain',
    valueAttribute: 'data.attributes.loss',
    chartType: 'badge',
    badgeLabel: {
      en: 'Total Loss'
    },
    chartBounds: [2001, 2016],
    uiParams: 'none'
  }
]
```

This is an example of a module that you may configure with no ui elements or parameters.

For information on the supported `chartTypes` and required properties for each type, see the [Chart Types](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module:-Chart-Types) wiki page.

If you would like to add parameters see the [Params](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module:-Params) wiki page.

If you would like one of your api endpoint parameters to be configured by the user see the [UI Params](https://github.com/wri/gfw-mapbuilder/wiki/Analysis-Module:-UI-Params) wiki page. 
