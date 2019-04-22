_This page is meant for end users of the app._

## The big picture
This Google Apps Script project provides a user interface to multiple Google Sheets being used as the database.

The database models an inventory and tracks people as they borrow inventory.  At a minimum we need an `inventory` sheet, a `people` sheet (named `student` sheet here as the primary users in our application are students),  and a `forms` sheet which models the paper tracking system this app aims to replace.

As an end user, you do not need to be concerned with how these Google Sheets are implemented, but **you should be aware that you need permission to edit these sheets**.  If you are a new member to the organization, ask your administrator to update permissions so you can use the app.

Once you have access to the Sheets, the app's landing page will show you a list of active and upcoming forms.  Clicking on a form will show a detailed view that you can edit.  You can create a new form with the "New Form" button at the top of the page.  Forms require a person's name, a location, and start/end times before you can save them.  The "Update" button will be enabled and colored red when you have changes to save.