# Description:

Implements two [Date Pickers](http://www.material-ui.com/#/components/date-picker) and one [Raised Button](http://www.material-ui.com/#/components/raised-button).
Sets the handed [Date Objects](https://www.w3schools.com/jsref/jsref_obj_date.asp) to the selected Dates when chosen and confirmed with the 'OK' button.
To save Overhead it is only possible to press the button if at least one Date has changed.


# Needed Arguments:
 - dayTo
    - A [Date Object](https://www.w3schools.com/jsref/jsref_obj_date.asp) which will be changed depending on the selection in the [Date Picker](http://www.material-ui.com/#/components/date-picker).
 - dayFrom
    - A [Date Object](https://www.w3schools.com/jsref/jsref_obj_date.asp) which will be changed depending on the selection in the [Date Picker](http://www.material-ui.com/#/components/date-picker). 
 - handler
    - Function that has 2 [Date Objects](https://www.w3schools.com/jsref/jsref_obj_date.asp) as parameters.

# Dependencies:
 - material-ui/
    - DatePicker
    - RaisedButton