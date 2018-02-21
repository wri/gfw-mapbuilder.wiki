## UI Params

## Required Properties

### `label` [Object][String]
The label object here has the same format as all of the other label properties in the app configuration.

```js
  label: {
    en: 'Select a range for analysis'
    ...
  }
```
At a minimum, you must configure a label for the application's active language.

### `inputType` [String]

These are the currently supported UI Param input types:
* [Range Slider](http://github.com/wri/gfw-mapbuilder/wiki/UI-Params:-Range-Slider/)
* [Datepicker](http://github.com/wri/gfw-mapbuilder/wiki/UI-Params:-Datepicker/)
* [Tree Cover Density](http://github.com/wri/gfw-mapbuilder/wiki/UI-Params:-Tree-Cover-Density/)

They each have their own requirements, so click the links above to learn more.