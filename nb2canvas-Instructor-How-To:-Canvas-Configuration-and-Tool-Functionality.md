# Overview

nb2canvas is a custom LTI tool (https://edtech.ucsd.edu/instructional-tools/index.html) that can be added to a Canvas course which allows nbgrader assignments, submissions and grades to be uploaded from datahub.ucsd.edu to the course.  This removes the need to upload a spreadsheet of grades.

# Set Up and Configure the LTI Tool 
_(starting with Spring 2022 term)_

## Adding the LTI Tool to Your Course

Go to (or create) a module in your course and click the "+" button:

![Click + on top bar of module.](https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask/blob/master/wiki-files/Module%20Bar.png)

In the popup, select "External Tool" from the dropdown and select "nb2canvas.ucsd.edu". Make sure to check the "Load in a new tab" checkbox.

![Select "External Tool", "nb2canvas.ucsd.edu", and "Load in new tab"](https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask/blob/master/wiki-files/Setup%20LTI.png)

Keep the tool as unpublished so that only you can access it. Now the LTI tool is available as an external tool link within this module! 

Click on the link, and you should see a "Load nb2canvas.ucsd.edu in a new window" button.  Click that button, and the first time you should see an Authorization page containing the content below (the "nb2canvas" name may be slightly different):

![Sample Canvas LTI Authorization Page](https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask/blob/master/wiki-files/Canvas%20LTI%20Authorization.png)

Below this, click "Authorize".  You should now see the "Canvas - Nbgrader" user interface:

![Example Class Page](https://github.com/ucsd-ets/nbgrader-canvas-lti-oauth-flask/blob/master/wiki-files/LTI.PNG)

# Using the nb2canvas LTI tool

Please see the instructions at: https://support.ucsd.edu/services?id=kb_article_view&sysparm_article=KB0033830

If you have any questions or problems, please email canvas@ucsd.edu to create a support ticket.