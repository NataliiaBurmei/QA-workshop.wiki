<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Selenium methods widely used in ScalaTest as well](#selenium-methods-widely-used-in-scalatest-as-well)
- [Main principles of writing tests](#main-principles-of-writing-tests)
  - [Selecting testing style - Specifications](#selecting-testing-style---specifications)
  - [Working with Matchers](#working-with-matchers)
  - [WebBrowser trait](#webbrowser-trait)
- [Let's create a few simple test](#lets-create-a-few-simple-test)
    - [Test 1 - verify page title is correct](#test-1---verify-page-title-is-correct)
    - [Test 2 - Verify search query returns expected results - sofa adverts](#test-2---verify-search-query-returns-expected-results---sofa-adverts)
    - [Test 3 - I can filter by Featured Ad only](#test-3---i-can-filter-by-featured-ad-only)
    - [Test 4 - Verify I can see images and map on View Item Page](#test-4---verify-i-can-see-images-and-map-on-view-item-page)
    - [Test 5 - Save search if user is not logged in](#test-5---save-search-if-user-is-not-logged-in)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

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

##### Test 3 - I can filter by Featured Ad only

##### Test 4 - Verify I can see images and map on View Item Page

##### Test 5 - Save search if user is not logged in 