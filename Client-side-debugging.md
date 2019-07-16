### Debugging Apps Script in the browser
Google's obfuscation of the client-side JavaScript is great for security, but hard for debugging.

**Reminder: Remove all `console` and `debugger` statements before publishing the web app.**

`debugger` is almost always more useful than littering the console with `console.log`, except in Apps Script.  Occasionally I the browser will show me the source code as the debugger runs, but all too often you can't follow along with your source directly.  (If anyone knows the rules for how to make the source code always appear, please let me know!)

Typically you will just have to liberally apply `console.log` debugging statements to trace a program.