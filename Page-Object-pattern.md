### What is Page Object Pattern?
In Selenium world it is the best practice to build automation and the code duplication. Simply speaking Page Object pattern represents the screens of your web app as a series of objects and encapsulates the features represented by a page.

##### Step 1. 
Create a new packages and call it pages

##### Step 2. 
Let's try to build Page object for Home and Search result page. Page Object are functional classes. Create HomePage.scala class as usually.

##### Step 2. 
Add all locator you would need to use in your tests - e.g. destination field, search button, etc.

##### Step 3. 
All methods you would need to use in your tests - e.g. submit, select, etc.
