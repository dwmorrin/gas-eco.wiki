The location `<select>` allows for an "other" option that summons the modal to get a custom location input from the user.

The location `<select>` element has a change event handler in js/app/pages/Form.html (handleChangeLocation) that is registered in js/Init.html.

If "Other" is selected, app.modal.getLocation is called.  The OK button's value is set to "setLocationOther".  If OK is selected, control will go to DoCommand.

DoCommand will change the "Other" `<option>` value and text content to the user's input. The `<select>` value will also be updated.  The form's change handler is called.

_Note: when we change context, we have to revert these changes._