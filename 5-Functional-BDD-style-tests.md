Work In Progress

Choice of FeatureSpec
--------------------

`FeatureSpec` is intended for writing tests that are "higher level" than unit tests, for example, integration tests, functional tests, and acceptance tests. You can use `FeatureSpec` for unit testing if you prefer, however.

Although not required, `FeatureSpec` is often used together with _GivenWhenThen_ to express acceptance requirements in more detail. 

### Acceptance BDD style test example

```scala
package com.gumtree.createaccount

import org.scalatest.{GivenWhenThen, FeatureSpec}

class CreateAccountSpec extends FeatureSpec with GivenWhenThen {
  info ("As a Gumtree seller")
  info ("I want to have own account")
  info ("So that I can post my ad")
  info ("And sell my items")

  feature("Create a seller account on Gumtree site"){
    scenario("Create an account"){
      Given("I am on Gumtree home page")
      When("I click Create account on Header")
      And("fill in all required data")
      And("confirm my details")
      Then("I see my account is created")
    }
    
    scenario("Account activation"){
      Given("I have create an account on Gumtree site")
      When("I get acccount activation mail")
      And("I click Account activation link")
      Then("I see my account is activated")
    }
  }
}
```