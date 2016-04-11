Once you created SBT project, you should see src tree as follows:
**tree goes here**

#### Let's create a simple tests which verify that artist is added into album.
_src/test/scala/com/qaworkshop/qatest/AlbumTest.scala _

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

#### The second step is to create Album.scala class under
`/src/main/scala/com/qaworkshop/qatest/Album.scala`

#### The third step is to create Artist.scala class under
`/src/main/scala/com/qaworkshop/qatest/Artist.scala`

Our results now shows ‘an album can add an Artist to the album'