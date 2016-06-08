<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [Before you start workshop](#before-you-start-workshop)
- [Setting up Java 8](#setting-up-java-8)
- [Setting up Scala](#setting-up-scala)
    - [Set scala into your path](#set-scala-into-your-path)
- [Setting up IDEA](#setting-up-idea)
- [Setting up SBT](#setting-up-sbt)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### Before you start workshop
To have a great time on QA workshop, you might need to do a little bit of homework. We believe it will help to jump into coding much faster. Even if you can't make all things running on your machine, do not worry, bring it to us and we will fix it.

Please bear in mind, you should do your set up described on this page only. Do not go further, it is not required.

### Setting up Java 8
You will need Java 8 - jdk 1.8 to be installed to be able to run Scalatest. Why do we need Java. Scala runs on the JVM. Java and Scala classes can be freely mixed. They can even mutually refer to each other. The Scala compiler contains a subset of a Java compiler to make sense of such recursive dependencies.
[Download Java 8 here](https://java.com/en/download/). Install Java 8 afterwards.

If you are **Mac OS X 10.5 or later** user

Set JAVA_HOME in yout environments variable. If you are on **Mac OS X 10.5 or later** to set the `$JAVA_HOME variable to /usr/libexec/java_home`, just export `$JAVA_HOME` in file `~/. bash_profile` or `~/.profile`

If you are **Windows** user please follow this advice - [Setting the JAVA_HOME variable in Windows](https://confluence.atlassian.com/doc/setting-the-java_home-variable-in-windows-8895.html)

### Setting up Scala
For **Mac users**:

It is very useful to have [Homebrew](http://brew.sh/) package manager to install necessary things you still do not have. 

To install Scala simply just run the following command in your terminal:

```
brew install scala
```

For **Windows users**:

You can [download Scala 2.11.8 here](http://www.scala-lang.org/download/)

##### Set scala into your path

For **Mac** users:

* If you used the previous command to install scala, you should be good to go.

For **Windows** user:

* To begin, open the Control Panel from the Start Menu ->Control Panel ->System Advanced tab ->click on the "Environment Variables" button. In the lower part of the window that appears, search for "PATH", and click on the "Edit" button that is below the list. This will only work if you have an administrator account.

* Just insert at the beginning of the "Variable value" line the full path to your Scala installation, followed by a semicolon. 

 *For instance:*

 ```
 %HOMEDRIVE%%HOMEPATH%\scala-2.7.1.final\bin;[previous line content]
 ```

 ```
 C:\Documents and Settings\[username]\scala-2.7.1.final\bin;[old path]
 ```
* Apply changes by clicking Ok in each window. 

For **both Mac and Windows users** now open command prompt(windows) or Terminal(mac) to verify scala is correctly set up. Type `scala` in it. You should see:

``` 
Welcome to Scala version...
scala>
```

Let's print first scala Hello world.

Open Terminal or command prompt and type:

```
scala
```

Then type:

```
println("Hello world")
```

Congratulations! You printed your first Scala program Hello World. You are good to go on.

### Setting up IDEA
We will be working with IntelliJ IDE to put your code together and run test as well.
You can [download IntellJ IDEA Community edition here](https://www.jetbrains.com/idea/download/#)

You can [download Eclipse IDEA for Java developers here](http://www.eclipse.org/downloads/)

### Setting up SBT
[Download SBT here](http://www.scala-sbt.org/)

**Mac users**
use [Homebrew](http://brew.sh/) to run the following command to install it:

`$ brew install sbt`

**Windows users** follow link below:
[Installing sbt on Windows](http://www.scala-sbt.org/0.13/docs/Installing-sbt-on-Windows.html)