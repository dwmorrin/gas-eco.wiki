This page documents the life cycle of a new form.

## UI
New forms are initiated by clicking on `button[value="displayNewForm"]`, which is contained in the main `nav` element.

## Birth
The global button handler (`js/app/Handlers.html`) passes the value `"displayNewForm"` to `app.doCommand`.
There is a dedicated display driver function (`displayNewForm()`) to handle creating a new form.

_For consideration: let the `doCommand` case `"displayForm"` handle new forms as well as saved forms.  Use the `options` parameter. Same for eliminating the `displayNewForm()` special case rather than use the existing `displayForm()`._

### `displayNewForm()`
This function overwrites the `app.cache.savedForm` with a literal object, initialized for a blank form.
The blank form is pushed to the `app.cache.openForms` array, and the `app.cache.currentIndex` is updated accordingly.
`displayForm(app.cache.savedForm)` is called to bring the user to the single page view.

### Death
The "new form" is no longer new once it is saved or abandoned.
Saving is accomplished by clicking the "Update" button which passes the string `"updateForm"` to `app.doCommand`.
If the form gets written to the server successfully, client-side script resumes in the `app.refresh` function.