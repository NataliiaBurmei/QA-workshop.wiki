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
package com.airbnb.search

import org.openqa.selenium.WebDriver
import org.openqa.selenium.htmlunit.HtmlUnitDriver
import org.scalatest.selenium.WebBrowser
import org.scalatest.{Matchers, FlatSpec}

class getTitleSpec extends FlatSpec with Matchers with WebBrowser{
  implicit val webDriver: WebDriver = new HtmlUnitDriver
  go to "http://www.airbnb.co.uk"
  pageTitle should be ("Holiday Rentals, Homes, Apartments & Accommodation - Airbnb")

  println(pageTitle)
}
```
#### PhantomJS headless browser

##### Test 2 - Verify search query returns results
Let's extend the previous test
```scala
package com.airbnb.search

import org.openqa.selenium.WebDriver
import org.openqa.selenium.chrome.ChromeDriver
import org.scalatest.selenium.WebBrowser
import org.scalatest.{Matchers, FlatSpec}

class searchSpec extends FlatSpec with Matchers with WebBrowser {

    implicit val webDriver: WebDriver = new ChromeDriver()
    go to "http://www.airbnb.co.uk"
    textField("location").value = "London"
    click on id("submit_location")
    val searchResults = find(cssSelector("div.listings-container")).get
    searchResults.isDisplayed shouldEqual true
    close()
}
```
##### Test 3 - Look for entire flat on SRP. Verify that listing is for 'entire flat' attribute

##### Test 4 - Add bedroom and bathrooms into search criteria. Use filters.

##### Test 5 - Go on VIP and verify that property is having same title, price and 

##### Test 6 - Log in.
