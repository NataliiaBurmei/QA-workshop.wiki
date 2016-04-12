[ScalaTest](http://www.scalatest.org/) is well integrated with [Selenium](http://www.seleniumhq.org/) by providing a complete DSL.

#### Selenium methods

| method        | used for      | example|
| ------------- |:-------------:| :-----|
|`get()`       | opens browser | driver.get("url”)|
| `close()`    | closes browser|driver.close() |
| `findElement`| finds element |driver.findElement(By.Id(“ “)) |
|`sendKeys()`  | enter the value | sendKeys("”)|
| `click()`    | click the button on page |driver.findElement(By.id(" ")).click() |
| `clear()` | clears the input box |driver.findElement(By.id("")).clear() |
|`maximize()`  | maximises the window |driver.driver.manage().window().maximize()|
|`getTitle()`  | retrieves the title of the page |driver.getTitle()|

##### Test 1 - verify page title is correct
Expected page title is: "Holiday Rentals, Homes, Apartments & Accommodation - Airbnb"

##### Test 2 - Verify search query returns results

##### Test 3 - Log in successfully