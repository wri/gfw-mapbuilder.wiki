This UI Element allows the user to select between a range of values.

## What it looks like

![range-slider](https://wri-sites.s3.amazonaws.com/gfw-mapbuilder.org/wiki/Select_Range.png)

## How to use this UI Element
"inputType": "rangeSlider"`

## Required Properties

| Syntax      | Type        |Description| Example|
| ----------- | ----------- |----------- |----------- |
| **defaultDate**    |[Array(2)]   |The slider bounds, should be an array of numbers representing the year bounds for the slider | `"defaultDate":[2001, 2016]`|
| **minDate**    |number| This is the parameter name for the 'start' slider value. MapBuilder will pass a parameter to the Vega widget with this name and the value the user selects for the startParam from the UI Param selector. |`"minDate": 2000`|
| **maxDate**  |number| This is the parameter name for the 'end' slider value. MapBuilder will pass a parameter to the Vega widget with this name and the value the user selects for the endParam from the UI Param selector. _(not required if `"combineParams"` is set to `true`)_|`"maxDate": 2021`|
| **included**    |boolean| If the value is true, it means a continuous value interval, otherwise, it is a independent value.|`"included":true`|
| **defaultMarks**  |object| Displays the tick marks in your slider |`"defaultMarks": {"2000":{"label":"2000", style:{}}`|
| **steps**  |number| The distance between slider values. If not specified the default is 1|`"step":1`|
| **inputType**  |string| Type of widget you would like to use datepicker, range-slider, or tree-cover-density |`"valueType": "date"`|
| **type**  |string| if you would like to make an exception for the layer in the timeslider component |`"valueType": "date"`|

## Example:

The example below shows a sample uiParams rangeSlider configuration. 
 

```
uiParams: {
    inputType: 'datepicker',
    defaultDate: [2030],
    defaultMarks: {
      '2030': {
        label: '2030',
        style: {}
      },
      '2050': {
        label: '2050',
        style: {}
      },
      '2080': {
        label: '2080',
        style: {}
      }
    },
    minDate: 2030,
    maxDate: 2080,
    steps: 50,
    included: false
}
```

