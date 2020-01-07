component organization:
* `Root`
  * `App`
     * `NavBar`
     * Main Component

The following routes, defined in `App`, will render components:
* `/`
   * `Homepage`
* `/signup`
   * `SessionForm`
* `/login`
   * `SessionForm`
The following routs, defined in `App`, will render components in the `NavBar`
* `/notes`
   * `NoteIndex`
   * `NoteShow`
* `/notes/:noteId`
   * `NoteIndex`
   * `NoteShow`
* `/notebooks/:notebookTitle`
   * `NoteIndex`
   * `NoteShow`
* `/tags`
   * `TagIndex`
* `/tags/:tagTitle`
   * `NoteIndex`
   * `NoteShow`