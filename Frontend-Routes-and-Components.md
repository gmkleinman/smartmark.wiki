The components are organized as follows:

Root
App
NavBar
Main Component
Footer
The following routes, defined in App, will render components between NavBar and Footer.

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