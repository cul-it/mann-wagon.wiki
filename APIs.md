## External Data Sources

### Hours Service

The new Mann website will use [CUL's LibCal instance](http://spaces.library.cornell.edu) for managing hours and exceptions. LibCal provides a read-only REST-ful API with two endpoints:
* [today's hours](#todays-hours)
* [weekly data](#weekly-data)

A JSON response will be requested, but additional supported formats include HTML, JavaScript, XML, and RSS. 

###### Further details
* [Admin for hours management](http://spaces.library.cornell.edu/admin_hours.php) (**requires authentication**)
* [Hours API](http://spaces.library.cornell.edu/admin_hours_widgets.php) -- labeled as *Widgets* (**requires authentication**)
* [Vendor's documentation](http://support.springshare.com/libcal/hours/widgets)

##### Today’s Hours

1. All Locations:  
https://api3.libcal.com/api_hours_today.php?iid=973&lid=0&format=json

2. Mann Library:  
https://api3.libcal.com/api_hours_today.php?iid=973&lid=1707&format=json

##### Weekly Data
We will request data for 52 weeks. _(Note: This number will be tweaked if needed based on the response time.)_

1. Mann Library weekly hours (Includes all departments):  
https://api3.libcal.com/api_hours_grid.php?iid=973&format=json&weeks=52

2. Weekly hours for a department  
Each library/department gets a unique `lid` number. We can use this as a parameter to request the weekly hours for a department. For example, the `lid` for the Lobby is `1709` (You can find this in settings).  
https://api3.libcal.com/api_hours_grid.php?iid=973&format=json&weeks=52&lid=1709