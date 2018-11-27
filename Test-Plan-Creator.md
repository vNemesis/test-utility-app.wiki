The Test Plan Creator is used to create a test plan for Jira.

## Toolbar
The toolbar contains the main functions of the Creator.

![toolbar1.png](https://github.com/HarmanU/test-utility-app/blob/master/docs/toolbar1.PNG)

### Generate
Pretty self explanatory really

![toolbar2.png](https://github.com/HarmanU/test-utility-app/blob/master/docs/toolbar2.PNG)

### Import / Export
Use this to save Test plans outside the application. For example you can send someone a test plan and they can import it into there app.

It saves the plan in JSON so any JSON editor can be used to make changes if you wish (Not recommended however).

The CSV option is used to export the Test Plan into a format that Jira can bulk import.

![toolbar3.png](https://github.com/HarmanU/test-utility-app/blob/master/docs/toolbar3.PNG)

### Save / Load

This is used to save / load the plan within the application itself, You may use this for quick saving and loading.

**It is recommended that when you are done with a test plan that you export as JSON and save it like you would a word document.**

## Plan Values

These are values for the whole plan

![plan values](https://github.com/HarmanU/test-utility-app/blob/master/docs/test_plan_test_values.png)

* Applications is the app the test will be ran in
* Assignee is the assignee of the sub-tasks
* Jira Task ID is the ID of the task the sub-tasks will be attached to
* Plan descriptions is for the internal save / load

## Options

The options collapse contains operations for the whole table of test items,

![toolbar options](https://github.com/HarmanU/test-utility-app/blob/master/docs/test_plan_optionbar.png)

* Ordering options enabled the re-ordering of test items
* Autosave will save the plan automatically every time a change it made. (Saves to applications internal storage)
* Bulk Add allows you to add multiple records with predefined data
* Bulk operations lets you manipulate multiple test items at once

## Test Item

A Test Item is a core step in your test plan.

![test item](https://github.com/HarmanU/test-utility-app/blob/master/docs/Test%20Item.PNG)

Each part is self explanatory, some notes however:
* The Gherkin code box will auto add the code formatting for the Jira Ticket, you do **not** need to add that in
* Test Purpose has a built-in Editor for applying some common formatting
* Click the red bin to remove an item
* Click the green plus to add an item

### Test Purpose Editor

![editor](https://github.com/HarmanU/test-utility-app/blob/master/docs/editor.PNG)

This editor allows you to apply some formatting shortcuts compatible with Jira Issues.
* H - Headings
* **B** - Bold
* _I_ - Italic
* ... - More formatting
* List and Ordered List
* X - Close Editor


