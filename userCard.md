# userCard
## Description
A [Card](http://www.material-ui.com/#/components/card) that shows the owned erays 
of given User. With a click on an eray-listitem [[erayCardChart]] is called for this eray.
A [Card](http://www.material-ui.com/#/components/card) also contains a [Flat Button](http://www.material-ui.com/#/components/flat-button) with label "delete", where with a click the eray will be revoked from the user.

Contains a [Dialog](http://www.material-ui.com/#/components/dialog) that contains a 
list of erays that are not owned by the given User. With a click on an eray-listitem, within the
dialog, the eray is then owned by the user.

## Arguments
- user (object created in [[adminDashboard]])
- clearArrays() (function provided in [[adminDashboard]])

## Functions
### elementOf(arr, obj)
#### Description
Checks if the given Object is in the given Array.
### setErayToNotOwned(eray)
#### Description
Clears all eray arrays since they get filled automatically by map function in the constructor if something changes in the database. Then deletes the given eray from the list of owned erays of that user and deletes the owner info of that given eray.
### setErayToOwned(eray)
#### Description
Clears all eray arrays since they get filled automatically by map function in the constructor
if something changes in the database. Then adds for given user the given eray to the list of owned erays.
