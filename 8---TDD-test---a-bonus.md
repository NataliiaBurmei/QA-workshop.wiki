<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Step 1. Let's create a simple tests which verify that artist is added into album](#step-1-lets-create-a-simple-tests-which-verify-that-artist-is-added-into-album)
- [Step 2. Create Album.scala class under](#step-2-create-albumscala-class-under)
- [Step 3. Create Artist.scala class under](#step-3-create-artistscala-class-under)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Once you created SBT project, you should see src tree as follows:
**tree goes here**

#### Step 1. Let's create a simple tests which verify that artist is added into album
`src/test/scala/com/qaworkshop/qatest/AlbumTest.scala`

```scala
package com.qaworkshop.qatest

import org.scalatest.FunSpec
import org.scalatest.matchers.ShouldMatchers

class AlbumTest extends FunSpec with ShouldMatchers  {
   describe("An Album") {
       it ("can add an Artist object to the album") {
           val album = new Album("Thriller", 1981,
              new Artist("Michael", "Jackson"))
       }
   }
}
```
This is a small example of FunSpec is a trait (interface in Java). FunSpec allows to think about our tests as BDD tests
Why test failed? We do not have either Album nor Artist classes yet.

#### Step 2. Create Album.scala class under
`/src/main/scala/com/qaworkshop/qatest/Album.scala`

#### Step 3. Create Artist.scala class under
`/src/main/scala/com/qaworkshop/qatest/Artist.scala`

Our results now shows ‘an album can add an Artist to the album'