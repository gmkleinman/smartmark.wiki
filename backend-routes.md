# Backend Routes

## HTML
* `GET / StaticPageController#root`

## API Endpoints (Backend)
### `passages`
* `GET /api/passages` - returns a list of all passages
* `GET /api/passages/:id` - returns a single passage
* `POST /api/passages` - creates a passage
* `PATCH /api/passages/:id` - edits a passage
* `DELETE /api/passages/:id` - deletes a passage

### `annotations`
* `GET /api/annotations/:id` - returns a single annotation
* `POST /api/annotations' - creates an annotation
* `PATCH /api/annotations/:id` - edits an annotation
* `DELETE /api/annotations/:id` - deletes an annotation

### `comments`
* `GET /api/comments/:id` - returns a single comment
* `POST /api/comments' - creates a comment
* `PATCH /api/comments/:id` - edits a comment
* `DELETE /api/comments/:id` - deletes a comment

### `likes`
* `POST /api/likes/:id` - creates a like
* `DELETE /api/likes/:id` - deletes a like