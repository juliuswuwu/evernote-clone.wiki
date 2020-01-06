### users
* POST /api/signup : **SignUp**
### session
* POST /api/login : **Login**
* DELETE /api/logout : **logout**
### notes
* GET /api/notes : **Retrieves all notes that belong to the current user**
* GET /api/notes/:id : **Retrieves a note**
* POST /api/notes/ : **Creates a note**
* PATCH /api/notes/:id : **Edit a note**
* DELETE /api/notes/:id : **Delete a note**
### notebooks
* GET /api/notebooks : **Retrieves all notebooks that belong to the current user**
* GET /api/notebooks/:id : **Retrieves all notes belongs to the notebook**
* POST /api/notebooks/ : **Creates a notebook**
* PATCH /api/notebooks/:id : **Edit a notebook**
* DELETE /api/notebooks/:id : **Delete a notebook**
### tags
* GET /api/tags : **Retrieves all tags that belong to the current user**
* GET /api/tags/:id : **Retrieves all notes belongs to the tag**
* POST /api/tags/ : **Creates a tag**
* PATCH /api/tags/:id : **Edit a tag**
* DELETE /api/tags/:id : **Delete a tag**
## tag notes
* POST /api/tag_notes : **Adds a tag to a note**
* DELETE /api/tag_notes : **Removes a tag from a note**