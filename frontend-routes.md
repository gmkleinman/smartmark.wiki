# Frontend Routes and Components
The organizational tree is:

* `Root`
  * `App`
    * `NavBar`
    * Main Component
    * `Footer`

These routes are contained within App:
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/index`
  * `PassageIndex`
    * `PassageIndexItem`
* `/passages/:passageId/create`
  * `PassageForm`
* `/passages/:passageId`
  * `PassageShow`
  * `CommentShow`
* `/passages/:passageId/edit`
  * `PassageForm`
* `/annotations/:annotationId/create`
  * `AnnotationForm`
* `/annotations/:annotationId`
  * `AnnotationShow`
  * `LikeShow`
* `/annotations/:annotationId/edit`
  * `AnnotateForm`