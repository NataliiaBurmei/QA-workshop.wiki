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
#### Selecting testing style - Specifications
   
   ScalaTest supports many testing styles to satisfy as many testing needs as possible. As a good first step to 
   to make your tests simple we choose `FlatSpec`. However, the test names must be written in a specification       style: "X should Y," "A must B," etc.
#### Working with Matchers
Matchers is a trait that provides a domain specific language (DSL) for expressing assertions in tests using the word `should`. Just mix in Matchers, like this:

```
import org.scalatest._

class ExampleSpec extends FlatSpec with Matchers { ...
```

For example, you can write an equality assertion in that suite like this:

```
result should equal (3)
```
#### WebBrowser trait
Trait that provides a domain specific language (DSL) for writing browser-based tests using [Selenium](http://docs.seleniumhq.org/).
### Let's create a few simple test
First of all, we have to create `test class` where our test will be written. All test classes will be created in test folder - `/src/test/scala`

Follow the steps to start with: 

* stay on scala folder in your test folder and right-click on it
* select _New -> Scala Class_

  [[images/create_Scala_class.png]]
* in Create New Scala Class dialog provide Name  - e.g. _PageTitleSpec_ //all tests will end with Spec

  [[images/Name_scala_class.png]]
* Leave _Kind_ as is - _Class_
* finish class creation - click _Ok_

##### Test 1 - verify page title is correct
Expected page title: "Gumtree | Free classified ads from the #1 classifieds site in the UK"

```scala
package com.gumtree.search

import org.openqa.selenium.WebDriver
import org.openqa.selenium.chrome.ChromeDriver
import org.scalatest.selenium.WebBrowser
import org.scalatest.{Matchers, FlatSpec}

class PageTitleSpec extends FlatSpec with Matchers with WebBrowser{
  implicit val webDriver: WebDriver = new FirefoxDriver()
  go to "http://www.gumtree.com"
  "Gumtree home page" should "have correct title" in {
  pageTitle should be ("Gumtree | Free classified ads from the #1 classifieds site in the UK")

  close()
 }
}
```
##### Test 2 - Verify search query returns expected results - sofa adverts

```scala
package com.gumtree.search

import org.openqa.selenium.WebDriver
import org.openqa.selenium.chrome.ChromeDriver
import org.scalatest.selenium.WebBrowser
import org.scalatest.{Matchers, FlatSpec}

class SofaSearchSpec extends FlatSpec with Matchers with WebBrowser {

    implicit val webDriver: WebDriver = new FirefoxDriver()

    go to "http://www.gumtree.com"

    searchField("header-search-q").value = "sofa"
    click on name("search-gumtree")
    val resultTitle = find(cssSelector("h1")).get.text
    "Search results" should "have sofa adverts" in {
        resultTitle should include("ads for sofa")

        close()
    }
}
```
##### Test 3 - Log in - 
_Note:_ reCaptcha is an issue to fully automate this test.

##### Test 4 - Verify a buyer can mail to seller

##### Test 5 - Save search if user is not logged in 

### Chrome browser testing

##### Download ChromeDriver
Testing on Chrome browser requires to have ChromeDriver to be downloaded and configured locally. Please download [ChromeDriver here](https://sites.google.com/a/chromium.org/chromedriver/downloads). Choose the right platform for you - either Windows or Mac and continue. Unzip the downloaded file. Therefore, you should get chromedriver executable file.

##### Configure ChromeDriver locally in your project
* Copy unzipped chromedriver executable file and copy in locally into /src/main/resources 

  [[images/chrome_driver.png]]
* in your test above replace FirefoxDriver with ChromeDriver to run it in Chrome browser
```
implicit val webDriver: WebDriver = new ChromeDriver()
```

### Headless browser testing
#### HtmlUnit headless browser
Headless in computing means a System without having a graphical user interface. In a headless browser the interaction with the web page happens at the DOM level. That’s why it is faster

Just replace `ChromeDriver` with `HtmlDriver` as shown below:

```
implicit val webDriver: WebDriver = new HtmlUnitDriver
```