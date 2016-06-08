<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [What is SBT?](#what-is-sbt)
    - [Its main features are:](#its-main-features-are)
- [Create SBT project](#create-sbt-project)
- [Add scalatest dependancies into build.sbt file](#add-scalatest-dependancies-into-buildsbt-file)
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
* open IntelliJ and navigate to _File -> New -> Project_


[[images/create_new_project.png]]
* on New Project window select _Scala -> SBT_, click _Next_


[[images/create_sbt_project.png]]
* Provide the project name and directory. SDK, Scala and SBT version should be already populated in your project window 


[[images/allocate_sbt_project.png]]
* click _Finish_
* In Directory Does Not Exist window click 'Ok'


[[images/create_project_directory.png]]
* In New Project window select 'New  Window' or 'This Window' (it's up to you)


[[images/open_sbt_project.png]]
* At the left bottom corner see how SBT download resources. Give a minute to finish


[[images/sbt_downloading_depen.png]]
* then you should see your project is being index


[[images/sbt_indexing.png]]
* once it finished, you should see the same project tree as shown on screenshot below


[[images/sbt_project_is_here.png]]

### Add scalatest dependancies into build.sbt file
This is a plain Scala file in the root of the project, called built.sbt. Here the developers specify the basic attributes such as project name and versions - scala version, dependencies required.

When you open build.sbt file, you should see the following dependancies already in the file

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

* Start sbt first

  [[images/run_sbt.png]]

* clean - removes target folder containing all compiled and filtered configuration files

  [[images/run_clean.png]]
* test:compile - compiles test classes

  [[images/run_test_compile.png]]
* test - runs all tests
* test-only - runs a list of specified tests
* reload - compiles build file with the latest settings
* update - downloads any dependencies required for the project

  [[images/run_update.png]]