The organizational tree is:

* Root
  * App
    * NavBar
    * Main Component
    * Footer

These routes are contained within App:

* /
  * Front Page
* /login
  * SessionForm
* /signup
  * SessionForm
* /index
  * PassageIndex
    * PassageIndexItem
* /passage/:passageId
  * PassageComponent
  * CommentComponent
*  /annotation/:annotationId
  * AnnotationComponent
  * LikeComponent