<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Text fields](#text-fields)
- [Button](#button)
- [Dropdown](#dropdown)
- [List](#list)
- [Reading the value](#reading-the-value)
- [Checkbox](#checkbox)
- [Radiobutton](#radiobutton)
- [Read the currently selected value of a radiobutton](#read-the-currently-selected-value-of-a-radiobutton)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Text fields

Let' see how we can work with text fields in ScalaTest
```html
<input type="search" name="search_location" placeholder="Postcode or location" title="Location" id="header-search-location" autocomplete="off" data-type-ahead="channel:location" aria-autocomplete="list" aria-owns="header-search-location-type-ahead" value="">
```
The example below  will show you how to  populate the value into Text field
```scala
textField("header-search-location").value = "London"   //header-search-location is our id to pass to text field
```

### Button

Working with buttons is a very simple action. We just need to use `click` function and on button's `id`, `class name`, etc.

```html
<button type="submit" class="btn-primary btn-icon" name="search-gumtree" data-submit-ignore="">
<span class="hide-visually">Submit search</span>
Go
</button>
```

Following the HTML example above, you should get
```scala
click on name("search-gumtree")
```

### Dropdown

In selenium automating drop downs and lists are achieved by `Select` class instead of WebElement class.

### List
Given the following single-selection dropdown list:

```html
<select id="select1">
 <option value="option1">Option 1</option>
 <option value="option2">Option 2</option>
 <option value="option3">Option 3</option>
</select>
```

```
singleSel("select1").value = "option2"
singleSel("select1").selection = Some("option2")
```

_HTML code example:_

```html
<select name="attributes[property_number_beds]" id="property_number_beds" data-validation-group-channel="flats-houses-details-group" required="required" aria-required="true" aria-invalid="false">
            <option value="">
                Please select...
            </option>
            <option value="0">
                Studio
            </option>
            <option value="1">
                1
            </option>
            <option value="2">
                2
            </option>
            ...
</select>
```
You could select `Option` in either of two ways. Let's do it:

```
singleSel("property_number_beds").value= "Studio"
singleSel("property_number_beds").selection = Some("Studio")
```

_Note:_ we found the selector by its `id` and placed as String into the brackets

### Reading the value
You can read the currently selected value of a single-selection list.

```
singleSel("select1").value should be ("option2")
singleSel("property_number_beds").value should be ("Studio")
singleSel("property_number_beds").selection should be (Some("Studio"))
```
### Checkbox
A checkbox in one of two states: `selected` or `cleared`. 

Here's how you select a checkbox

_HTML code example:_
```html
 <input type="checkbox" id="location_visible_on_map_locked" name="visibleOnMap" checked="" class="checkbox-switch" value="true">
```

Let's write our checkbox selector now:

```
checkbox("location_visible_on_map_locked").select()
```

Note we found the checkbox selector by its `id` and placed as `String` into the brackets

You can access the current state of a checkbox with `isSelected`:

```
checkbox("location_visible_on_map_locked").isSelected should be (true)
```
### Radiobutton
Radio buttons work together in groups. For example, you could have a group of radio buttons, like this:
```html
<input type="radio" name="group1" value="Option 1"> Option 1</input>
<input type="radio" name="group1" value="Option 2"> Option 2</input>
<input type="radio" name="group1" value="Option 3"> Option 3</input>
```
You can select an option in either of two ways:

```
radioButtonGroup("group1").value = "Option 2"
radioButtonGroup("group1").selection = Some("Option 2")
```

Let's have a look at real HTML example and see how we can work with radio buttons:

```html
<input type="radio" id="seller-type-group0" name="attributes[seller_type]" value="trade" autocomplete="false" class="radio-switch" required="required" data-validation-group-channel="seller-type-group" data-broadcaster="[{channel:form.syi.submit.instant,event:change}]" aria-invalid="false">
    <label for="seller-type-group0">Yes</label>
```
Now let's work with radiobuttons based on our HTML code above:

```
radioButtonGroup("seller-type-group0").value = "Yes"
```
### Read the currently selected value of a radiobutton

```
radioButtonGroup("group1").value should be ("Option 2")
radioButtonGroup("group1").selection should be (Some("Option 2"))
```