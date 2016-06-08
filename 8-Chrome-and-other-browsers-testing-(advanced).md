<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Chrome and other browsers testing](#chrome-and-other-browsers-testing)
    - [Chrome browser testing](#chrome-browser-testing)
        - [Download ChromeDriver](#download-chromedriver)
        - [Configure ChromeDriver locally in your project](#configure-chromedriver-locally-in-your-project)
    - [Headless browser testing](#headless-browser-testing)
      - [HtmlUnit headless browser](#htmlunit-headless-browser)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Chrome and other browsers testing
======================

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