# Setup 

## Class Setup
In order for the LTI to see assignments they must be put into a group titled 'Assignments'. Assignments in any other group will be ignored.

## Launching the LTI
1. Add LTI to class as a module
2. Go to modules and click edit on the LTI
3. Set LTI to open in a new tab

# Using the LTI

## Canvas Assignment Dropdown

* The default selection `Create Canvas Assignment` will create a new assignment in Canvas with the name of the Nbgrader assignment.
    * The max grade will be transferred from Nbgrader to the new assignment in Canvas.
* You can choose to upload an Nbgrader assignment to another Canvas assignment in the dropdown.
    * The Canvas assignment's max score will not be changed by the upload.
* If there is already a canvas assignment in the class that shares their name with an Nbgrader assignment, it will automatically be pre-selected. You can still choose to upload to a different assignment.

## Late Penalty

* Default value is no point reduction for late submissions.
* You can select from a predetermined set of penalties which will reduce the given percentage from every assignment submitted past the due date.
    * If there is already a penalty applied in Nbgrader before transferring to Canvas then leave this at 0 or the student will be penalized twice.

## Upload Grades
* Once you have made your selections for the Canvas Assignment and Late Penalty dropdowns, click the upload grades button to begin the upload.
    * Once uploaded you will be able to reselect the late penalty and reupload if needed.
* For large classes(200+) the upload process will take a few minutes.
    * Uploading multiple assignments at once will generally be faster overall, however the progress bar will likely get stuck for some time near the end.

## Cancelling Upload
* The cancel button will unlock the Nbgrader assignment to be re-assigned to another Canvas assignment.
* This does not erase the grades in the Canvas.
* There is currently no way to cancel an upload in progress


# Guidelines

* Stay away from having multiple Canvas assignments with the same name. Both will be listed and there is no built in way to differentiate them. 
    * If you have to do this, then you can inspect element and check the course ID listed in the selector and compare that number with the course ID of the canvas assignment.