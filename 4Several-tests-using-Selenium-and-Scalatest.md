[ScalaTest](http://www.scalatest.org/) is well integrated with [Selenium](http://www.seleniumhq.org/) by providing a complete DSL.

### Selenium methods widely used in ScalaTest as well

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

### Main principles of writing tests

Before we start, we should understand how ScalaTest writing style work and how to start with.
##### Selecting testing style - Specifications
   
   ScalaTest supports many testing styles to satisfy as many testing needs as possible. As a good first step to 
   to make your tests simple we choose FlatSpec. However, the test names must be written in a specification       style: "X should Y," "A must B," etc.

### Let's see a few simple examples
#### Test 1 - verify page title is correct
Expected page title: "Gumtree | Free classified ads from the #1 classifieds site in the UK"

//TODO: rewrite the test
```scala
package com.gumtree.search

import org.openqa.selenium.WebDriver
import org.openqa.selenium.chrome.ChromeDriver
import org.scalatest.selenium.WebBrowser
import org.scalatest.{Matchers, FlatSpec}

class getTitleSpec extends FlatSpec with Matchers with WebBrowser{
  implicit val webDriver: WebDriver = new ChromeDriver()
  go to "http://www.gumtree.com"
  "Gumtree home page" should "have correct title" in {
  pageTitle should be ("Gumtree | Free classified ads from the #1 classifieds site in the UK")
 }
}
```
##### Test 2 - Verify search query returns expected results - sofa adverts
Let's extend the previous test
```scala
package com.gumtree.search

import org.openqa.selenium.WebDriver
import org.openqa.selenium.chrome.ChromeDriver
import org.scalatest.selenium.WebBrowser
import org.scalatest.{Matchers, FlatSpec}

class searchSpec extends FlatSpec with Matchers with WebBrowser {

    implicit val webDriver: WebDriver = new ChromeDriver()

    go to "http://www.gumtree.com"

    searchField("header-search-q").value = "sofa"
    click on name("search-gumtree")
    val resultTitle = find(cssSelector("h1")).get.text
    println(resultTitle)
    resultTitle should include ("ads for sofa")

    close()

}
```
##### Test 3 - Log in.


##### Test 4 - 

##### Test 5 - 
##### Test 6 -  

### Headless browser testing
#### HtmlUnit headless browser
Headless in computing means a System without having a graphical user interface. In a headless browser the interaction with the web page happens at the DOM level. That’s why it is faster

Just replace `ChromeDriver` with `HtmlDriver` as shown below:

```
implicit val webDriver: WebDriver = new HtmlUnitDriver
```