<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [What is Page Object Pattern?](#what-is-page-object-pattern)
    - [Step 1.](#step-1)
    - [Step 2.](#step-2)
    - [Step 3.](#step-3)
    - [Step 4.](#step-4)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### What is Page Object Pattern?

_Work In Progress_

In Selenium world it is the best practice to build automation and the code duplication. Simply speaking Page Object pattern represents the screens of your web app as a series of objects and encapsulates the features represented by a page.

##### Step 1. 
Create a new package and call it pages. Place it in `src/test/scala/com/airbnb/pages/HomePage.scala` and `SRPPage.scala`

##### Step 2. 
Let's try to build Page object for Home and Search result page. Page Object are functional classes. Create `HomePage.scala` class as usually.

##### Step 3. 
Add all locator you would need to use in your tests - e.g. destination field, search button, etc.

##### Step 4. 
All methods you would need to use in your tests - e.g. submit, select, etc.