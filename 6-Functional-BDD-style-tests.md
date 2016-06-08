<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Choice of FeatureSpec](#choice-of-featurespec)
  - [Acceptance BDD style test example](#acceptance-bdd-style-test-example)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Choice of FeatureSpec
--------------------

`FeatureSpec` is intended for writing tests that are "higher level" than unit tests, for example, integration tests, functional tests, and acceptance tests. You can use `FeatureSpec` for unit testing if you prefer, however.

Although not required, `FeatureSpec` is often used together with _GivenWhenThen_ to express acceptance requirements in more detail. 

### Acceptance BDD style test example

```scala
package com.gumtree.search

import org.openqa.selenium.WebDriver
import org.openqa.selenium.firefox.FirefoxDriver
import org.scalatest.selenium.WebBrowser
import org.scalatest.{FeatureSpec, GivenWhenThen, Matchers, FlatSpec}

class SofaSearchSpec extends FeatureSpec with Matchers with WebBrowser with GivenWhenThen {

    feature("Search sofa ad") {
        scenario("Verify I can find sofa ad") {
            implicit val webDriver: WebDriver = new FirefoxDriver()

            Given("I am on Home page on Gumtree")
            go to "http://www.gumtree.com"

            When("I look for sofa ad")
            searchField("header-search-q").value = "sofa"
            click on name("search-gumtree")

            Then("I see sofa ads on SRP")
            val resultTitle = find(cssSelector("h1")).get.text
            resultTitle should include("ads for sofa")

            close()
        }

        scenario("Verify I can filter urgent sofa ads") {
            implicit val webDriver: WebDriver = new FirefoxDriver()

            Given("I am on SRP page")
            go to "https://www.gumtree.com/search?search_category=for-sale&q=sofa"

            When("I filter by Urgent ads")
            val urgentAd = find(cssSelector("label[for='urgent_filter']")).get
            val update = find(cssSelector("button[name=\"refine\"]")).get
            click on urgentAd
            click on update

            Then("I see only them")
            val urgentLabel = find(cssSelector("strong.label-urgent")).get
            urgentLabel.isDisplayed shouldEqual true

            close()
        }
    }
}
```