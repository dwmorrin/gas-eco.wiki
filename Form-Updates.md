`app.doCommand("updateForm")` starts things off by wrapping up the form (`utility.makeForm()`) and sending it off to the server-side function `doPost`.

`doPost` processes the form through some business logic and tests if there is collision between users.
_(TODO: document the logic here!)_

If all is well, then `doPost` transfers control over to `postForm_` which applies additional logic (`isValidForm_`, TODO verify we need this double logic 🤔 ) and then (finally) transfers control to the database handler `writeFormToSheetGAS_` contained in `gs/Sheets.js`.

If the form is to be closed/archived, then the write function returns undefined, otherwise it returns a new copy of the form with the new digest (see documentation on avoiding collisions, TODO: write documentation on avoiding collisions 🤔 ).