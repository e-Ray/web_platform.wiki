# Description:

Returns a [Dialog](http://www.material-ui.com/#/components/dialog) with two [Text Fields](http://www.material-ui.com/#/components/text-field) to Login with. As well as a [RaisedButton](http://www.material-ui.com/#/components/raised-button) with which the input can be confirmed.
The input can also be confirmed with the "enter" button. Depending on the input there can be error messages below the corresponding [Text Fields](http://www.material-ui.com/#/components/text-field).


# Needed Arguments:

 - none

# Dependencies:
 - material-ui/
    - [Text Field](http://www.material-ui.com/#/components/text-field)
    - [RaisedButton](http://www.material-ui.com/#/components/raised-button)
    - [Dialog](http://www.material-ui.com/#/components/dialog)
 - [[auth]]

# Functions:
## onNameChangeHandler
### Description
Sets state corresponding to input
## onPasswordChangeHandler
### Description
Sets state corresponding to input
## handleSubmit
### Description
Calls login function of [[auth]].
If errors occur [handleError](##handleError) will be called with the errorcode as parameter.
## handleError
### Description
Sets the state corresponding to the errorcode.
The [Text Fields](http://www.material-ui.com/#/components/text-field) show the error.
### Arguments
 - errorcodes
