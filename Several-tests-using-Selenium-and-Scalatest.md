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

### Headless browser testing
#### HtmlUnit headless browser
Headless in computing means a System without having a graphical user interface. In a headless browser the interaction with the web page happens at the DOM level. That’s why it is faster

##### Test 1 - verify page title is correct
Expected page title is: "Holiday Rentals, Homes, Apartments & Accommodation - Airbnb"
```scala
class getTitle extends FlatSpec {

  val driver = new HtmlUnitDriver

  driver.get("http://www.airbnb.co.uk")
  "Airbnb" should "have the proper title" in {
    assert(driver.getTitle() === "Holiday Rentals, Homes, Apartments & Accommodation - Airbnb")
  }
}
```
```scala
 //you can print out your results as follows
    System.out.println(driver.getTitle() === "Holiday Rentals, Homes, Apartments & Accommodation - Airbnb")
```
#### PhantomJS headless browser

##### Test 2 - Verify search query returns results


##### Test 3 - Log in successfully