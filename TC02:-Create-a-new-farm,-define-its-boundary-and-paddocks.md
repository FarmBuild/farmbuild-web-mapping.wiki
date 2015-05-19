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

Using the search address field, enter the address "145 Inverness Road, Katandra West, Victoria"

_**Expected Result:**_

1- Search addressed displayed on map

2- Ability to enter a name for the farm

3- Tool bar available with the options to:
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

_**Step 6:**_

Define farm boundary by drawing a polygon and snapping

_**Expected Result:**_

1- Successfully drawn boundary

2- Option to apply or cancel the change appears

_**Step 7:**_

Define paddocks within the farm boundary

_**Expected Result:**_

1- Paddocks successfully displayed

2- Paddocks displayed with different colour compared to boundary 

3- Option to apply or cancel the change appears

_**Step 8:**_

"Cancel" the drawn paddocks

_**Expected Result:**_

1- Map view is reloaded with the paddocks removed


_**Step 9:**_

Define paddocks within the farm boundary

_**Expected Result:**_

1- Paddocks successfully displayed

2- Paddocks displayed with different colour compared to boundary 

3- Option to apply or cancel the change appears


_**Step 10:**_

"Apply" the drawn paddocks

_**Expected Result:**_

1- Paddocks displayed within the farm boundary


_**Step 11:**_

Leave the "Farm Name" field blank and "Apply"

_**Expected Result:**_

1- Validation message displayed


_**Step 12:**_

Enter farm name - "Test" and "Apply"

_**Expected Result:**_

1- Name successfully saved and displayed 

