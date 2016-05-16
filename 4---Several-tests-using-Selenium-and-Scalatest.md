<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

  - [Selenium methods](#selenium-methods)
    - [Test 1 - verify page title is correct](#test-1---verify-page-title-is-correct)
    - [Test 2 - Verify search query returns expected results - sofa adverts](#test-2---verify-search-query-returns-expected-results---sofa-adverts)
    - [Test 3 - Log in.](#test-3---log-in)
    - [Test 4 - Look for entire flat on SRP. Verify that listing is for 'entire flat' attribute](#test-4---look-for-entire-flat-on-srp-verify-that-listing-is-for-entire-flat-attribute)
    - [Test 5 - Add bedroom and bathrooms into search criteria. Use filters.](#test-5---add-bedroom-and-bathrooms-into-search-criteria-use-filters)
    - [Test 6 - Go on VIP and verify that property is having same title, price and](#test-6---go-on-vip-and-verify-that-property-is-having-same-title-price-and)
- [Headless browser testing](#headless-browser-testing)
  - [HtmlUnit headless browser](#htmlunit-headless-browser)
  - [PhantomJS headless browser](#phantomjs-headless-browser)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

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
Expected page title: "Gumtree | Free classified ads from the #1 classifieds site in the UK"
```scala
package com.gumtree.search

import org.openqa.selenium.WebDriver
import org.openqa.selenium.chrome.ChromeDriver
import org.scalatest.selenium.WebBrowser
import org.scalatest.{Matchers, FlatSpec}

class getTitleSpec extends FlatSpec with Matchers with WebBrowser{
  implicit val webDriver: WebDriver = new ChromeDriver()
  go to "http://www.gumtree.com"
  pageTitle should be ("Gumtree | Free classified ads from the #1 classifieds site in the UK")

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
Let's try to login into application and see how to code this test

##### Test 4 - Look for entire flat on SRP. Verify that listing is for 'entire flat' attribute

##### Test 5 - Add bedroom and bathrooms into search criteria. Use filters.

##### Test 6 - Go on VIP and verify that property is having same title, price and 

### Headless browser testing
#### HtmlUnit headless browser
Headless in computing means a System without having a graphical user interface. In a headless browser the interaction with the web page happens at the DOM level. That’s why it is faster

Just replace ChromeDriver with HtmlDriver as shown below:

`implicit val webDriver: WebDriver = new HtmlUnitDriver`

#### PhantomJS headless browser