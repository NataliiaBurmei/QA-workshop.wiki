[ScalaTest](http://www.scalatest.org/) is well integrated with [Selenium](http://www.seleniumhq.org/) by providing a complete DSL.

#### Selenium methods

`get()` - open browser

```selenium
driver.get("url”)
```
`close()` - close browser
```selenium
driver.close()
```
`findElement` - find element 
```selenium
driver.findElement(By.Id(“ “))
```
`sendKeys()` - enter the value
`click()` - click the button on page
```selenium
driver.findElement(By.id(" ")).click()
```
`clear()` - clears the input box
```selenium
driver.findElement(By.id("")).clear()
```
`maximize()` - maximises the window
```selenium
driver.driver.manage().window().maximize()
```
`getTitle()` - retrieves the title of the page
```selenium
driver.getTitle()
```