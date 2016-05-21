### What is SBT?
sbt is an open source build tool for Scala and Java projects, similar to Java's Maven or Ant.

##### Its main features are:
* native support for compiling Scala code and integrating with many Scala test frameworks
* continuous compilation, testing, and deployment
* integration with the Scala interpreter for rapid iteration and debugging
* support for mixed Java/Scala projects


### Create SBT project
// TODO: add screenshots to each step
* open IntelliJ and navigate to _File -> New -> Project_
[[images/create_new_project.png]]
* on New Project window select _Scala -> SBT_, click _Next_
[[images/create_sbt_project.png]]
* Project name: _[your project name]_
* Project location: _[project location on your machine]_
* Project SDK: _[your java version]_
* SBT version: _[your sbt version]_
* Scala version: _[your scala version]_
* click Finish
* In Directory Does Not Exist window click 'Ok'
* In New Project window select 'New  Window' or 'This Window' (it's up to you)
* give a few minutes while SBT download resources and index your project
* once it finished, you should see the same project tree as shown on screenshot below

### Add build.sbt file
This is a plain Scala file in the root of the project, called built.sbt. Here the developers specify the basic attributes such as project name and versions - scala version, dependencies required.

When you open build.sbt file, you should see the following dependancies already in the file:

```scala
name := "projectname"
version := "1.0"
scalaVersion := "2.11.7"
```
Please bear in mind, the versions are not definite, you could have slightly different ones and it is still good.

In the build.sbt file, include your `scalatest` dependency. This will download the `scalatest` library and place it on the test classpath automatically

```
libraryDependencies += "org.scalatest" % "scalatest_2.11" % "2.2.4" % "test"
```
Now run sbt and reload the project to download all dependancies specified in set file.

### Basic SBT commands to help you

* clean - removes target folder containing all compiled and filtered configuration files
* test:compile - compiles test classes
* test - runs all tests
* test-only - runs a list of specified tests
* reload - compiles build file with the latest settings
* update - downloads any dependencies required for the project