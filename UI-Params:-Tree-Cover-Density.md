## Tree Cover Density (TCD)

This UI Element allows the user to select the TCD value. Use this if your analysis depends on TCD values.

## What it looks like

![tcd](https://github.com/wri/gfw-mapbuilder/blob/custom_analysis/wiki-images/tcd.png)

Clicking on the yellow button opens the modal:
![tcd-modal](https://github.com/wri/gfw-mapbuilder/blob/custom_analysis/wiki-images/tcd-modal.png)

## How to use this UI Element
`inputType: 'tcd'`

## Required Properties

### `label` [Object][String]
The label object here has the same format as all of the other label properties in the app configuration.

```js
  label: {
    en: 'Select Tree Cover Density'
    ...
  }
```
At a minimum, you must configure a label for the application's active language.

### `name` [String]
This is the TCD parameter name
