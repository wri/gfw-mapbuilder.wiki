This UI Element allows the user to select dates.

## What it looks like

![datepicker](https://github.com/wri/gfw-mapbuilder/blob/custom_analysis/wiki-images/datepicker.png)

Open:

![datepicker-open](https://github.com/wri/gfw-mapbuilder/blob/custom_analysis/wiki-images/datepicker-open.png)

## How to use this UI Element
`inputType: 'datepicker'`

## Required Properties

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

### `step` [Number]
The distance between slider values

### `minDate` [String]
The minimum selectable date for the calendar. This property only applies to the 'start' calendar if [`multi`](#multi-bool) is set to `true`.

_**Note:** This must be in the format `YYYY-MM-DD`_

### `maxDate` [String]
The maximum selectable date for the calendar. This property only applies to the 'end' calendar if [`multi`](#multi-bool) is set to `true`.

_**Note:** This must be in the format `YYYY-MM-DD`_

### `defaultStartDate` [String]
The default selected date. If a `minDate` is set, this date must be greater than the `minDate`. This property only applies to the 'start' calendar if [`multi`](#multi-bool) is set to 'true'.

_**Note:** This must be in the format `YYYY-MM-DD`_

### `defaultEndDate` [String]
_(Do not include this property if [`multi`](#multi-bool) is set to `false`)_

The default selected 'end' date. This property applies to the end calendar.

_**Note:** This must be in the format `YYYY-MM-DD`_