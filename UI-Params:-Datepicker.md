This UI Element allows the user to select dates.

## What it looks like

![datepicker](https://github.com/wri/gfw-mapbuilder/blob/custom_analysis/wiki-images/datepicker.png)

Open:

![datepicker-open](https://github.com/wri/gfw-mapbuilder/blob/custom_analysis/wiki-images/datepicker-open.png)

## How to use this UI Element
`"inputType": "datepicker"`

## Required Properties

| Syntax      | Type        |Description| Example|
| ----------- | ----------- |----------- |----------- |
| **startParamName**    |string |This is the parameter name for the 'start' slider value. MapBuilder will pass a parameter to the Vega widget with this name and the value the user selects for the startParam from the UI Param selector. |`"startParamName": "period"`|
| **combineParams**    |boolean|Set this to true if both date values should be included in one param name. For most calls to the GFW API, both the dates are included in one call to the API which is named `"period"`|`"combineParams":true`|
| **endParamName** _(optional)_  |string |This is the parameter name for the 'end' date. MapBuilder will pass a parameter to the Vega widget with this name and the value the user selects for the endParam from the UI Param selector. _(not required if `"combineParams"` is set to `true`)_|`"endParamName": "period"`|
| **valueSeparator** _(optional)_  |string |The character that should separate the slider bounds if using `"combineParams"`. Ex: `"valueSeparator": ","` would create a query param that looks like `period=2001-01-01,2008-01-01`. In this example, the startParnamName is called `"period"` and the user has selected 2001/01/01 as the start bound and 2008/12/31 as the end bound. This is not required if combineParams is set to false. |`"valueSeparator": ","`|

### `startParamName` [String]
This is the parameter name for the 'start' date.

### `endParamName` [String]
_(not required if [`combineParams`](#combineparams-bool) is set to `true`)_

This is the parameter name for the 'end' date.

### `combineParams` [Bool]
Set this to true if both date values should be included in one param name.

### `valueSeparator` [String]
_(not required if [`combineParams`](#combineparams-bool) is set to `false`)_

The character that should separate the dates if using `combineParams`.
Ex:
`valueSeparator: ','` would create a query param that looks like `dateRange=2015-01-01,2018-02-12`

### `multi` [Bool]
Set this option to `true` if you would like to include a second datepicker

## Optional Properties

### `minDate` [String]
The minimum selectable date for the calendar. This property only applies to the 'start' calendar if [`multi`](#multi-bool) is set to `true`.

_**Note:** This must be in the format `YYYY-MM-DD`_

### `maxDate` [String]
The maximum selectable date for the calendar. This property only applies to the 'end' calendar if [`multi`](#multi-bool) is set to `true`.

_**Note:** This must be in the format `YYYY-MM-DD`_

### `defaultStartDate` [String]
The default selected date. If a `minDate` is set, this date must be after the `minDate`. This property only applies to the 'start' calendar if [`multi`](#multi-bool) is set to 'true'.

_**Note:** This must be in the format `YYYY-MM-DD`_

### `defaultEndDate` [String]
_(Do not include this property if [`multi`](#multi-bool) is set to `false`)_

The default selected 'end' date. If a `maxDate` is set, this date must be before the `maxDate`. This property applies to the end calendar.

_**Note:** This must be in the format `YYYY-MM-DD`_