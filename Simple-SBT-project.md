<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [What is SBT?](#what-is-sbt)
    - [Its main features are:](#its-main-features-are)
- [Create SBT project](#create-sbt-project)
- [Add build.sbt file](#add-buildsbt-file)
- [Basic SBT commands to help you](#basic-sbt-commands-to-help-you)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### What is SBT?
sbt is an open source build tool for Scala and Java projects, similar to Java's Maven or Ant.

##### Its main features are:
* native support for compiling Scala code and integrating with many Scala test frameworks
* continuous compilation, testing, and deployment
* integration with the Scala interpreter for rapid iteration and debugging
* support for mixed Java/Scala projects


### Create SBT project
* open IntelliJ and navigate to File -> New -> Project
* on New Project window select Scala -> SBT, click Next
* Project name: _[your project name]_
* Project location: _[project location on your machine]_
* Project SDK: _[your java version]_
* SBT version: _[your sbt version]_
* Scala version: _[your scala version]_
* click Finish

### Add build.sbt file
This is a plain Scala file in the root of the project, called built.sbt. Here the developers specify the basic attributes such as project name and versions - scala version, dependencies required.

In the build.sbt file, include your `scalatest` dependency. This will download the `scalatest` library and place it on the test classpath automatically

```scala
name := "projectname"
version := "1.0"
scalaVersion := "2.11.7"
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