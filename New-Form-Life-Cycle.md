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
Forms can be killed with the revert button.  If the form was a new form, then the stack will pop the new form to kill it.  If the form was an active form, then the stack method `replaceCurrent` can be used to overwrite the location in the stack to kill the form.  When a form is updated, the a new stack comes in from the server and kills all the forms and overwrites them.  Similarly, the silent checking for conflicts will kill a form with the `replaceCurrent` method if there is a collision.