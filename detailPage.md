# Description:
Implements a detail page.
Calls [[sensor]] which gives back the associated data.



# Needed Arguments:
 - sensor
    - A string indicating which sensor should be fetched.

# Dependencies:
 - [[sensor]]
 - [[dropoutButton]]
 - [[datePicker]]
 - mobx-react/observer

# Functions:

## rangePicker
### Description
Returns the [[datePicker]] while "Custom" is choosen in [[dropoutButton]].
### Needed Arguments:
 - dayTo
    - A [Date Object](https://www.w3schools.com/jsref/jsref_obj_date.asp) which will be changed depending on the selection in the [Date Picker](http://www.material-ui.com/#/components/date-picker).
 - dayFrom
    - A [Date Object](https://www.w3schools.com/jsref/jsref_obj_date.asp) which will be changed depending on the selection in the [Date Picker](http://www.material-ui.com/#/components/date-picker). 
 - custom
    - A string indicating if "Custom" is chosen.
 - handler
    - Function that has 2 [Date Objects](https://www.w3schools.com/jsref/jsref_obj_date.asp) as parameters.
Sets state according to selection in [[datePicker]]


