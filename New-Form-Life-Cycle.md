This page documents the life cycle of a new form.

## UI
New forms are initiated by clicking on `button[value="displayNewForm"]`, which is contained in the main `nav` element.

## Birth
The global button handler (`js/app/Handlers.html`) passes the value `"displayNewForm"` to `app.doCommand`.

`doCommand` creates a creates a new, blank Form with `new Form({})`, pushes this form onto `app.pages.openForms.stack` and calls `displayForm`.

New forms are only allowed in the `openForms` stack, so we assign `app.pages.form.currentStack = app.pages.openForms.stack`.  (As opposed to the closed form stack.)

## Cloning
`displayForm` clones the form passed into it with `new Form(form)` and assigns `app.pages.form.savedForm` to the cloned form.

## Death
