_**Summary:**_ Create a new farm with boundaries and paddocks

_**Environment:**_

QA Test environment, Existing calculator environment

_**Description:**_

Successfully search an address and define the farm boundaries and its paddocks using the available toolbar options.

_**Pre-Condition:**_

_**Steps to Complete:**_

_**Step 1:**_

Open the web mapping URL within a web browser

_**Expected Result:**_

1- On initial load the map is zoomed out to Victoria

2- Dialog displayed to create new farm or load existing

_**Step 2:**_

Select "Create new farm"

_**Expected Result:**_

1- Address search field displayed
2- No options list for "boundaries" and "paddocks" displayed

_**Step 3:**_

Using the search address field, enter the address "xxx"

_**Expected Result:**_

1- Search addressed displayed on map

2- Tool bar available with the options to:
* Pan
* Zoom
* Measure
* Add paddock
* Delete paddock

_**Step 4:**_

Define farm boundary by drawing a polygon and snapping

_**Expected Result:**_

1- Successfully drawn boundary

2- Option to apply or cancel the change appears

_**Step 5:**_

"Cancel" the drawn boundary

_**Expected Result:**_

1- Map view is reloaded with the boundary removed

