Once you created SBT project, you should see src tree as follows:
tree goes here

Let's create a simple tests which verify that artist is added into album.
_src/test/scala/com/qaworkshop/qatest/AlbumTest.scala _

`package com.qaworkshop.qatest`

`import org.scalatest.FunSpec`
`import org.scalatest.matchers.ShouldMatchers`

`class AlbumTest extends FunSpec with ShouldMatchers  {`
   `describe("An Album") {`
       `it ("can add an Artist object to the album") {`
           `val album = new Album("Thriller", 1981,`
              `new Artist("Michael", "Jackson"))`
       `}`
   `}`
`}`

 