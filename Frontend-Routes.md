The components render in this order:

Root

App

NavBar

Main Component

Footer

These routes are contained within App:

* /login

  * SessionForm

* /signup

  * SessionForm

* PassageIndex

  * PassageIndexItem

* /passages/:passageId

  * PassageComponent

    * AnnotationComponent

    * CommentComponent

* /users/:userId

  * AnnotationComponent

  * CommentComponent