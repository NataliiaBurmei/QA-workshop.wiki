<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Dropdown](#dropdown)
- [List](#list)
- [Checkbox](#checkbox)
- [Radiobutton](#radiobutton)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Dropdown

In selenium automating drop downs and lists are achieved by `Select` class instead of WebElement class. `Select` class in [javadoc](https://selenium.googlecode.com/git/docs/api/java/org/openqa/selenium/support/ui/Select.html) for your reference.

The select class takes an WebElement in its constructor. So to work with the Select class, we need to pass WebElement as parameter while creating the object.

### List
Given the following single-selection dropdown list:

```html
<select id="select1">
 <option value="option1">Option 1</option>
 <option value="option2">Option 2</option>
 <option value="option3">Option 3</option>
</select>
```
You could select Option 2 in either of two ways:

`singleSel("select1").value = "option2"`

`singleSel("select1").selection = Some("option2")`

You can read the currently selected value of a single-selection list in the same manner as radio buttons:

`singleSel("select1").value should be ("option2")`

`singleSel("select1").selection should be (Some("option2"))`
### Checkbox
A checkbox in one of two states: selected or cleared. Here's how you select a checkbox:

`checkbox("cbx1").select()`

You can access the current state of a checkbox with isSelected:

`checkbox("cbx1").isSelected should be (true)`
### Radiobutton
Radio buttons work together in groups. For example, you could have a group of radio buttons, like this:
```html
<input type="radio" name="group1" value="Option 1"> Option 1</input>
<input type="radio" name="group1" value="Option 2"> Option 2</input>
<input type="radio" name="group1" value="Option 3"> Option 3</input>
```
You can select an option in either of two ways:

`radioButtonGroup("group1").value = "Option 2"`

`radioButtonGroup("group1").selection = Some("Option 2")`

Likewise, you can read the currently selected value of a group of radio buttons in two ways:

`radioButtonGroup("group1").value should be ("Option 2")`

`radioButtonGroup("group1").selection should be (Some("Option 2"))`