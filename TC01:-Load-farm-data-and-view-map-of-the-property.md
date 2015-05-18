**Summary:** 
Upload Susan's farm data and view property

**Environment:** 
QA Test environment, Existing calculator environment

**Description:** 
Successfully upload the farm data and view map based on "Susan's Farm"

**Pre-Condition:** 
JSON file exists containing Susan's Farm data

**Steps to Complete:**

_**Step 1:**_ 
Open the web mapping URL within a web browser

_**Expected Result:**_

1- On initial load the map is zoomed out to Victoria

2- Dialog displayed to create new farm or load existing

_**Step 2:**_ 

Select "Load Farm Data". Upload JSON file

_**Expected Result:**_

1- Susan's farm data block loaded into the map display 

2- Farm is centred and view is zoomed to the farm's boundary, displaying paddocks.
 
3- Edit options available within drop down- farm boundaries and paddocks or none options

_**Step 3:**_

Attempt to upload an invalid file

_**Expected Result:**_

1- Validation message displayed